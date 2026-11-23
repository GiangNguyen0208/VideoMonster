# Studio accounts, per-user video warehouse and multi-channel posting

Planning docs. Status and checklist: [STATUS.md](STATUS.md). No feature code exists yet.

What this adds to Studio:

1. **Sign-in.** Every user has a Studio account. Nothing (keys, projects, rendering, posting) works signed-out.
2. **Per-user key vault.** The AI keys used to make videos (Gemini...) are entered **after login**, encrypted per user, and used only for that user's jobs.
3. **Per-user warehouse.** Every project and video a user makes is stored under their account; they can also add videos from their computer.
4. **Multi-channel posting.** Post warehouse videos to many YouTube and TikTok channels through the **official APIs**, now or scheduled, with the user's own OAuth login.

## Goals

- Real isolation between people using the web UI: keys, projects, videos, channels and posts are owner-scoped on every route.
- Keys and tokens are encrypted at rest, write-only through the API, never logged, never on a command line.
- Posting that follows each platform's rules: official APIs only, per-post consent where TikTok requires it, AI/synthetic-media labels.
- Fits the current project: disk folders stay the truth, the agent workflow is unchanged, existing projects migrate to the first account.

## Non-goals

- No unofficial APIs, cookies, headless-browser posting.
- No hosted multi-tenant service in v1 (seams and a comparison table keep that door open, see [security.md](security.md#hosted-alignment)).
- No file-level isolation: the CLI and the Claude Code agent still read `projects/` as the OS user (honest limit below).
- No comment/DM automation or analytics; no Instagram/Facebook/X in v1.
- No email: password recovery uses one-time recovery codes and an admin reset.

## Decisions

| Topic | Decision | Why |
|---|---|---|
| Database | **One SQLite file** `.backlot/studio.db` | Local app, a few users, no DB server; SQL lives only in `studio_store` so Postgres later = one module |
| Accounts | Local username + password, scrypt hash, server-side sessions | No new auth dependency; keeps the `current_user`/`authorize` seams; hosted OIDC can replace it later |
| Secrets | Envelope encryption: per-user data key wrapped by a master key outside the DB | Background renders/posts must decrypt while the user is signed out |
| Warehouse | DB index + ownership **reconciled from disk** | The agent and CLI create renders with no hook; the index can always be rebuilt |
| Per-user render key | Render runs as a subprocess with the owner's key in its env | Tools read `os.environ`; in-process per-user keys would race and leak |
| Library UI | **Videos tab inside Library** (+ Post button) | Library already means "my projects"; no second near-duplicate menu |
| Posting nav | One item **Posting** (Accounts / Queue / History) | "Publish" already names the agent's export stage |
| TikTok | Direct Post with a per-post confirm screen | TikTok's content-sharing guidelines require user choices and consent per post |
| OAuth apps | Bring your own (user pastes client id/secret) | No relay server; fits a local app |
| Platform login | The user logs in via OAuth; **Re-login** in the UI when a grant dies, posts wait in `needs_login` | Studio never handles platform passwords |

## How it fits the current system

```mermaid
flowchart LR
    subgraph Existing
      SP[Spec mode / agent pipelines]
      R[projects/ID/renders]
      LIB[Library page]
      SET[Setup page]
    end
    subgraph New
      AUTH[Accounts + sessions]
      VAULT[Key vault per user]
      OWN[projects ownership table]
      WH[Videos index]
      POST[Posting: accounts, queue, worker]
    end
    AUTH --> VAULT
    AUTH --> OWN
    SET -. keys now per user .-> VAULT
    VAULT -->|owner's key in env| SP
    SP --> R
    R -. reconcile .-> WH
    LIB -. Videos tab .-> WH
    WH --> POST
    OWN --> WH
```

## Document map

| File | Content |
|---|---|
| [architecture.md](architecture.md) | Components, process model, flows, state machine, relation to the agent pipeline |
| [security.md](security.md) | Accounts, secret policy, sessions, authorization, honest limits, hosted comparison |
| [data-model.md](data-model.md) | SQLite DDL for users, vault, ownership, videos, posting |
| [platform-notes.md](platform-notes.md) | YouTube and TikTok API facts with doc URLs and open questions |
| [api.md](api.md) | Studio HTTP routes and error codes |
| [ui-flows.md](ui-flows.md) | Screens, buttons, flowcharts, sequence diagrams, use cases |
| [phases/](phases/) | Phases 0 to 10: scope, deliverables, acceptance, tests |

## Phases at a glance

| # | Phase | Outcome |
|---|---|---|
| 0 | Foundations | SQLite store, migrations, master key, per-app flags, test hygiene |
| 1 | Accounts and sessions | Sign-in, first-run admin, throttling, session-bound CSRF |
| 2 | Key vault and per-user render | Keys entered after login, encrypted; render subprocess with owner's key; create/render locked until a key exists |
| 3 | Ownership, route lockdown, migration | `projects` table, legacy routes secured, existing projects move to the first account |
| 4 | Warehouse | Per-user Videos tab, reconcile from disk, upload from computer, queue-time snapshot |
| 5 | Platform accounts + OAuth | Bring-your-own apps, many channels, token refresh, Re-login |
| 6 | YouTube publisher | Resumable upload, schedule, thumbnail, AI label |
| 7 | TikTok publisher | creator_info, chunked upload, confirm-before-post |
| 8 | Queue + worker | Scheduler, retries, idempotency, restart recovery |
| 9 | Posting UI | Composer, queue/history, Result-panel Post button |
| 10 | Hardening | Audit, quotas, rotation, redaction, drills, user guide |

Each phase ships behind sign-in and leaves the repo green (`pytest tests/lib tests/contracts tests/backlot`, `npx vitest run`, `tsc`, `eslint`, `prettier`).

## Honest limits (read before promising anything)

- **Isolation is web/API only.** The CLI, the Claude Code agent and the file watcher act as the machine's OS user on `projects/`. Anyone with a shell can read every project; with the master key, every secret. Studio accounts separate people using the web UI, not OS users.
- **Per-user secrets are decryptable by the server** (needed for background jobs). They are not protected from someone holding both the DB file and the master key.
- **The agent's own login (Claude) is the machine's**, outside the vault. The vault holds the worker/render keys and posting credentials.
- **TikTok public posting depends on the user's app passing TikTok's audit.** Until then posts are `SELF_ONLY`; TikTok signals a private-use tool may not pass.
- **Google "Testing" consent screens may expire refresh tokens in 7 days** (to verify, see platform-notes). YouTube's default upload quota is small (about 100/day, to verify).
- **Scheduled posts need Studio running** (or the headless worker); a missed time runs late.
- **Local-only features that differ from the hosted design**: passwords, stored keys, server-run renders and posting. Do not copy them into a hosted deployment.
