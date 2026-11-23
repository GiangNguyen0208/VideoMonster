# Architecture

## Principles

1. **Sign in first.** No keys, projects or renders without a Studio account. Everything a user owns (keys, projects, videos, channels, posts) is scoped to that account.
2. **The user logs in to platforms, we never do.** YouTube/TikTok access is the user's own OAuth grant. Studio never sees a platform password. A dead grant is fixed by **Re-login** in the UI; posts wait, they are not lost.
3. **Disk stays the source of truth for projects.** The agent, the CLI and Studio all write `projects/`. The database holds ownership and a rebuildable index, never the only copy.
4. **Studio-side only.** The Claude Code agent is unchanged: it does not know about accounts, the vault, the warehouse or posting; its `publish` stage stays "prepare and export" (see [Relation to the agent pipeline](#relation-to-the-agent-pipeline)).
5. **One local SQLite file**, one store module, portable SQL.

## Components

```mermaid
flowchart TB
    UI["Studio UI: Sign-in, Setup keys, Library (Projects, Videos), Posting"] -->|cookie + X-Studio-Token| API["studio_api.py + legacy server.py routes"]
    API --> A[studio_accounts.py\nsign-in, sessions]
    API --> VT[studio_vault.py\nper-user keys]
    API --> W[studio_warehouse.py\nvideos index]
    API --> C[studio_channels.py\nOAuth apps, accounts]
    API --> P[studio_publish.py\ncompose, queue, confirm]
    A & VT & W & C & P --> S[studio_store.py\nONLY module that opens SQLite]
    W --> MS[machine_store.py\nblobs, keys files, ffprobe]
    W --> PRS[project_store.py\nlist/scan project renders]
    S --> DB[(.backlot/studio.db\nSQLite, WAL)]
    KEY[(master key\nenv or .backlot/master.key)] --> S
    WK[publish_worker.py\nthread in server] --> S
    WK --> AD[backlot/publishers/youtube.py, tiktok.py]
    AD --> EXT[(YouTube / TikTok APIs)]
    API -->|spawn with owner's key in env| R[python -m backlot render ID\nGemini + ffmpeg]
    R --> DISK[(projects/ID/renders)]
    DISK -. scan / watcher .-> W
```

| Component | Responsibility | Reuses |
|---|---|---|
| `backlot/studio_store.py` | All SQL, migrations, envelope encryption, claim queries | stdlib `sqlite3`; `cryptography` (lazy import) |
| `backlot/studio_accounts.py` | Users, scrypt, sessions, throttling, recovery | `current_user` seam (`studio_api.py:72`) |
| `backlot/studio_vault.py` | Per-user AI keys, validation, use audit | `studio_setup.allowed_env_keys` as the provider allow-list |
| `backlot/studio_warehouse.py` | Reconcile project renders, uploads, deleting | `state._scan_media`, `studio_results.list_results`, `machine_store.probe_cached`, `ProjectStore.list_ids` |
| `backlot/studio_channels.py` | Platform apps, OAuth start/callback, Re-login | write-only secret pattern from `features/setup/KeyForm.tsx` |
| `backlot/studio_publish.py` | Compose, validate, schedule, cancel, confirm | adapters' `validate()` |
| `backlot/publish_worker.py` | Promote due posts, upload, poll, retry | adapters |
| `backlot/publishers/*.py` | Platform specifics. **Plain modules, not `BaseTool` subclasses** | none |
| `backlot/migrations/*.sql` | Schema versions | none |

**Why adapters are outside `tools/`:** `tool_registry.discover()` imports every module under `tools/` and registers every concrete `BaseTool`. A YouTube/TikTok `BaseTool` would show up in the agent's preflight menu, in Setup "Works now", and could be chosen by an agent, bypassing TikTok's consent screen. It would also risk `tests/tools/test_export_bundle.py:151`, which assumes `get_by_capability("publish")[0]` is `export_bundle`.

## Store-seam rules (must stay true)

`tests/contracts/test_studio_store_contract.py` AST-scans every module in `V1_MODULES` and forbids direct file calls.

1. New modules `studio_accounts`, `studio_vault`, `studio_warehouse`, `studio_channels`, `studio_publish` join `V1_MODULES`: **no** `open`, `Path`/`os`/`shutil`/`tempfile`/`zipfile`/`glob` calls, `sqlite3`, `from os import ...`, and no `.exists()/.stat()/.unlink()/.rename()/.open()/.touch()` on anything that is not a `ProjectFiles`/`ProjectStore`-annotated parameter or `machine_store`. They call `studio_store` and `machine_store`.
2. `studio_store` is **not** in `V1_MODULES` nor in `STORE_MODULES` (it must do I/O). A new test asserts it is the only backlot module importing `sqlite3`.
3. Every `/api/v1` route depends on `current_user`; every route with `{project_id}` uses `project_access`. A "Post this video from a project" route must therefore live under `/projects/{project_id}/...`. Warehouse/posting routes are user-scoped.
4. `machine_store` gains: `db_path()`, key-file read/write (0600), `warehouse_dir()`, blob add/iter/stat/delete (a hashing writer, not `stream_into`), thumbnail path (reuse `.backlot/thumbs`).
5. SQL stays portable and only in `studio_store`, so a Postgres swap touches one module.

## Process model

```mermaid
flowchart LR
    subgraph one[openmontage container or local process]
      A[uvicorn: API + SPA + legacy routes]
      W[publish worker thread\nstarted only in lifespan]
      J[render subprocess per job\nowner's key in env]
    end
    A --> D[(.backlot/studio.db)]
    W --> D
    A -->|spawn| J
    A --- V[(.backlot volume: db, master.key, warehouse blobs)]
    A --- P[(projects volume)]
    J --- P
```

- **One process plus per-render subprocesses.** No database server, no extra compose service. DB and blobs live in `.backlot`, already a Docker volume.
- **Worker**: a thread started in the FastAPI lifespan (the hook the project watcher uses in `server.py`). Never started from `create_app()` or at import; joined in the lifespan `finally`; disabled by `STUDIO_WORKER_ENABLED=0` (set by the test conftest, because several tests build the real app).
- **Single owner**: a one-row `worker_lease` (`holder`, `expires_at`, renewed every 10 s, 30 s lifetime). A second server, a uvicorn reload or `python -m backlot publish-worker` (optional headless mode) sees a live lease and idles.
- **Reloads**: `reload_dirs` includes `backlot/`, so editing code restarts the server and kills a mid-upload worker; leases and `upload_session` make it resume. Add `stop_grace_period` in compose so SIGTERM can finish a chunk.
- **Claiming** is transactional, so even two workers never double-post:
  ```sql
  BEGIN IMMEDIATE;
  UPDATE publications SET locked_by=:w, locked_until=:until, state='uploading', updated_at=:now
   WHERE id = (SELECT id FROM publications
               WHERE state='queued'
                 AND (next_attempt_at IS NULL OR next_attempt_at <= :now)
                 AND (locked_until IS NULL OR locked_until < :now)
               ORDER BY COALESCE(scheduled_at, created_at) LIMIT 1)
  RETURNING *;
  COMMIT;
  ```
  `RETURNING` needs SQLite >= 3.35 (Docker: Debian bookworm 3.40; macOS dev machines fine); a startup check fails with a clear message otherwise.
- **Scheduled posts need Studio (or the headless worker) running.** A missed time runs late with a `late_by` event; the schedule picker says so.
- **Live updates**: SSE compares `MAX(updated_at)` every 2 s using the existing hub/heartbeat pattern (`server.py` SSE) with the SQLite read in `asyncio.to_thread`. No LISTEN/NOTIFY.

## Sign-in and request flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as SPA
    participant API as studio_api
    participant DB as SQLite
    U->>UI: open /studio
    UI->>API: GET /api/v1/session (no cookie)
    API-->>UI: signed_in false, needs_bootstrap?
    alt no users yet
      U->>UI: create first account
      UI->>API: POST /auth/signup
      API->>DB: users (scrypt hash), user_keys (wrapped DEK), recovery codes
    else normal
      U->>UI: username + password
      UI->>API: POST /auth/signin
      API->>DB: throttle check, verify scrypt, create session (hash only)
    end
    API-->>UI: Set-Cookie (HttpOnly, SameSite=Lax) + CSRF token
    UI->>API: every call: cookie + X-Studio-Token
    API->>DB: session -> user -> authorize(project)
```

## Per-user key flow (render)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API as studio_api
    participant V as studio_vault
    participant DB as SQLite
    participant R as render subprocess
    U->>API: PUT /vault/secrets GEMINI_API_KEY (signed in)
    API->>V: encrypt with the user's data key
    V->>DB: user_secrets (ciphertext, hint)
    U->>API: POST /projects/ID/render
    API->>API: authorize(owner), key present? else 409 key_required
    API->>V: decrypt owner's key (audit key_use)
    API->>R: spawn "python -m backlot render ID"\nenv: GEMINI_API_KEY=...  OPENMONTAGE_NO_DOTENV=1
    R-->>API: JSON-lines progress on stdout
    R->>R: Gemini jobs, verify, ffmpeg assemble
    R-->>API: exit code + render_report on disk
    API->>API: reconcile warehouse (render complete)
```

The key travels in the **child's environment only** (never argv, never the server's `os.environ`). `OPENMONTAGE_NO_DOTENV=1` makes the three `.env` loaders skip the global `.env`, so another person's key cannot silently refill a missing variable.

## Publication state machine

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> scheduled: schedule
    draft --> queued: publish now (YouTube)
    draft --> awaiting_confirm: publish now (TikTok)
    scheduled --> queued: due (YouTube)
    scheduled --> awaiting_confirm: due (TikTok)
    awaiting_confirm --> queued: user confirms
    awaiting_confirm --> canceled: user cancels / expires
    queued --> uploading: worker claims
    uploading --> processing: bytes sent
    processing --> published: platform confirms
    uploading --> queued: transient error (backoff)
    uploading --> failed: permanent error / attempts exhausted
    uploading --> needs_login: token dead
    processing --> failed: platform rejects
    needs_login --> queued: user re-logins, then resumes
    draft --> canceled
    scheduled --> canceled
    queued --> canceled
    failed --> queued: user retries
```

TikTok items **never** leave `awaiting_confirm` without the user's click. `needs_login` keeps the post when the account's grant is dead.

## Accounts and Re-login (platform channels)

| Situation | What Studio does | What the user does |
|---|---|---|
| Access token expired | Silent refresh | nothing |
| Refresh token expired/revoked (`invalid_grant`; Google Testing-mode 7 days (?); TikTok 180 days; user removed access) | Account `needs_reauth`, its posts `needs_login`, banner + badge | Click **Re-login**, approve on the platform page |
| Re-login completes | Same account row (matched by `external_id`) gets new tokens; pending posts offered for resume | **Resume N posts** |
| Wrong account chosen | `wrong_account`, nothing changes | Pick the right one |
| App credentials changed | **Edit app** updates the secret; grants that stop working flip to `needs_reauth` | Re-login |

## Warehouse

See [phase 4](phases/phase-4-warehouse.md). A `videos` table indexes each user's deliverables, reconciled from disk (startup, watcher, render-complete hook, Refresh) plus uploads stored content-addressed in `.backlot/warehouse/`. A queued post stores a **snapshot** (`path,size,mtime,sha256`) because spec mode overwrites `final.mp4` on re-render.

## Security summary

Full policy, envelope encryption, sessions, throttling, honest limits and the hosted comparison are in [security.md](security.md). Key points: passwords hashed (scrypt), secrets encrypted per user under a server master key kept **outside** the DB, secrets write-only and never logged or in argv, cross-user access returns the same 404 as an unknown project, isolation is **web/API only** (CLI and agent act as the OS user).

## Failure handling

| Failure | Behaviour |
|---|---|
| Network error / 5xx | Backoff 30 s, 2 m, 10 m, 30 m, 2 h; max 5 attempts, then `failed` |
| YouTube `quotaExceeded` | Reschedule to next quota reset (midnight Pacific), event `quota_exceeded`, no attempt used |
| Dead platform grant | Account `needs_reauth`, post `needs_login` (kept), UI prompts Re-login |
| TikTok rate limit / `spam_risk_too_many_posts` | Backoff, event `rate_limited` |
| TikTok unaudited app | `SELF_ONLY` only (`unaudited_private_only`); UI preselects it |
| App stopped mid-upload | Lease expires; worker resumes from `upload_session` |
| Duplicate request | `idempotency_key` UNIQUE |
| Video file changed after queueing | Permanent `source_changed` (snapshot mismatch); user re-picks |
| User has no AI key | Project create/render return 409 `key_required` |
| DB locked/unwritable | `busy_timeout` 5 s; `store_unavailable`, `features` reports why |

## Relation to the agent pipeline

- The 7-stage pipelines and spec mode are unchanged. Every pipeline's `publish` stage keeps `human_approval_default: true`, `checkpoint_required: true` and writes `publish_log` via `export_bundle`: that is "prepare and export", not posting.
- Posting is a separate **human action in Studio after the project finishes**. The agent never calls the worker, never sees platform credentials or the vault, and `.agents/skills/spec-worker` does not mention it (its rule 1 forbids reading `backlot/`).
- `publish_text()` (title/description/hashtags from the agent's `publish_log`) pre-fills the composer. If Studio later writes results back to `publish_log`, use the mapping table in [data-model.md](data-model.md#mapping-to-the-agents-publish_log-for-any-future-write-back); the schema is closed (`additionalProperties: false`).
- When write-back ships, add one line to each `skills/pipelines/*/publish-director.md` saying Studio may already have posted the video.
- The agent (Claude Code) authenticates with the **machine's** Claude login and reads the global `.env`; Studio's vault does not change that, and Setup says so.

## Extending to a third platform

One `backlot/publishers/<platform>.py` adapter, one `platform` value, one setup-help block in the UI. Platform options live in `publications.metadata`, validated by the adapter. No schema change.
