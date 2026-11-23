# Security and secret policy

Scope: Studio user accounts, per-user API keys, platform tokens, sessions, ownership. Written for a **local multi-user** Studio (one machine, several people). Hosted differences are in [Hosted alignment](#hosted-alignment).

## What is protected, and how

| Asset | Where it lives | Protection |
|---|---|---|
| Passwords | `users.password_hash` | **Hashed, never encrypted.** `hashlib.scrypt` (N=2^15, r=8, p=1, 16-byte salt, 32-byte key), parameters stored inside the hash string so they can be raised later; constant-time compare; rehash on login when parameters are old |
| Agent / AI keys (Gemini...) | `user_secrets.ciphertext` | Envelope encryption (below). Write-only API, hint only (`••••1234`) |
| Platform tokens and client secrets (YouTube, TikTok) | `channels.token_enc`, `platform_apps.client_secret_enc` | Same envelope encryption |
| Upload sessions (resumable URI, publish_id) | `publications.upload_session` | Encrypted, they grant access |
| Session cookie | browser; `sessions.id_hash` | Random 256-bit id, only its SHA-256 stored |
| Master key | env `STUDIO_MASTER_KEY` or `.backlot/master.key` (0600) | Never in `.env` in Docker, never in the DB, never logged |

"Encrypt the login info" is met like this: the **password is hashed** (one-way, the correct primitive), and **everything a user pastes into Studio that must be reused later is encrypted**. A username is not secret and is stored in clear.

## Envelope encryption

```mermaid
flowchart LR
    MK[Master key\nenv or master.key 0600] -->|wraps| DEK[Per-user data key]
    DEK -->|encrypts| S1[Gemini key]
    DEK -->|encrypts| S2[OAuth client secret]
    DEK -->|encrypts| S3[Channel tokens]
    W[(user_keys.wrapped_dek)] --- DEK
```

- Each user gets a random data key (DEK, 256-bit) at account creation. It is stored **wrapped** by the master key (`user_keys.wrapped_dek`).
- Secrets are encrypted with the user's DEK (AES-256-GCM via `cryptography`, authenticated data = `user_id|provider`, so a ciphertext cannot be moved to another user).
- **Why not derive the key from the user's password:** renders and scheduled posts must decrypt while nobody is signed in. A password-derived key would make background work impossible. Consequence, stated plainly: **anyone who has the DB file and the master key can read every user's keys.** The master key therefore lives outside the DB and the DB file is 0600.
- Rotation: `rekey` re-wraps every DEK under a new master key in one transaction. Deleting a user deletes their wrapped DEK, which makes their ciphertexts unrecoverable by design.
- Lost master key: data is intact but unreadable. Users re-enter keys and re-login channels; nothing else is lost.
- The library: `cryptography` (pinned, declared in `requirements.txt` and `setup.py`), imported **lazily inside `studio_store`**. A top-level import under `tools/` would break registry discovery on machines without it.

## Sessions and CSRF

- Cookie `__Host-studio_session` when served over HTTPS, otherwise `studio_session`. Flags: `HttpOnly`, `SameSite=Lax`, `Secure` when HTTPS, `Path=/`.
- Lifetime: 14 days sliding, 90 days absolute; rotated at sign-in, revoked at sign-out and on password change; "sign out everywhere" button.
- CSRF token = `HMAC(server_key, session_id)`, returned by `GET /api/v1/session`; non-GET requests under `/api/v1` still need `X-Studio-Token` and a same-site `Origin` (existing `studio_csrf_guard`, which must now resolve the session before comparing). `GET /api/v1/session` works signed-out (returns `signed_in: false`, a bootstrap flag and the CSRF seed for login/signup).
- Server-sent events authenticate with the cookie (GET).
- A missing session on a protected route is **401 `signed_out`**; a project the user may not see is the **same 404** as an unknown project (existing `project_access` policy).

## Login hardening

| Control | Rule |
|---|---|
| Password policy | >= 12 chars, not in a small deny list (common passwords, equal to username); no composition rules |
| Throttling | Per username and per IP: 5 failures -> exponential delay (1 s, 2 s, ... 5 min), recorded in `users.failed_logins` / `locked_until`; error text identical for unknown user and wrong password |
| First run | If `users` is empty, the only allowed action is creating the first account (admin). Not reachable once an account exists |
| Recovery | At signup the user gets 8 one-time recovery codes (shown once, stored hashed). An admin can reset another user's password (revokes their sessions). No email in v1 |
| Audit | `audit_log`: sign-in/out, failures, password change, key add/rotate/delete, key *use* (which job), channel connect/disconnect, role change |

## Secret handling rules (checklist, enforced by tests)

1. Secrets are **write-only** through the API; responses carry hints only.
2. Secrets never appear in logs, error messages, SSE payloads, `publication_events`, command lines (`argv`) or URLs. The OAuth callback URL (`code`, `state`) is excluded from logging (uvicorn access log is already off).
3. Decryption happens **only inside the process that needs it, only for that owner, only for the job**: render subprocess env, publish worker call. Plaintext is never cached in module globals.
4. A render subprocess receives the owner's key **in its environment**, never in argv, and runs with `OPENMONTAGE_NO_DOTENV=1` so the three `.env` loaders (`tools/base_tool.py`, `tools/tool_registry.py`, `lib/env_loader.py`) do not re-inject the global `.env` (which could silently spend another person's key).
5. A canary-string test pushes fake secrets through every code path and asserts they are absent from logs, responses, events and error text.
6. DB file, master key file and `.env` are 0600; startup warns otherwise.
7. Keys the server owner already keeps in `.env` are **imported once** into the first admin's vault on first run (opt-in prompt), after which the `.env` copy can be removed from the UI.

## Authorization model

- Roles: `admin` (manage users, see unassigned projects, reset passwords) and `member`.
- Every project row has `owner_id`. `authorize(user, project_id, access)` = owner, or admin for unassigned projects. No sharing in v1 (`viewer` role from the hosted design is reserved).
- Every `/api/v1` route depends on `current_user`; every `/projects/{project_id}/...` route on `project_access`. The **legacy board routes** (`/api/projects`, `/api/project/{id}/state|events`, `/thumb`, `/media`, `/api/library/events`) are brought under the same dependencies (phase 3). The SPA shell (`/studio/*` static files) stays public so the sign-in screen can load.
- Cross-user checks return 404, never 403, so project ids are not confirmable.

## Honest limits (must stay in the user-facing docs)

- **Isolation is at the web/API layer only.** The CLI (`python -m backlot ...`), the Claude Code agent and `watchfiles` read and write `projects/` as the machine's OS user. Anyone with a shell on the machine can read every project and, with the master key, every secret. Studio accounts separate *people using the web UI*, not *OS users*.
- Decision files (`studio/decisions/*.json`) are unsigned locally; another local user could forge one on disk. The hosted design signs them (HMAC); local mode accepts the risk (as in `docs/ui-plan/hosted/threat-model.md` section 4).
- The agent runs with the **machine's** Claude login, not a Studio user's. The agent's own key (Claude) is outside Studio's vault by design. The vault holds the worker/render keys (Gemini) and posting credentials.
- Scheduled posts and renders need Studio (or the headless worker) running.

## Hosted alignment

| Topic | `docs/ui-plan/hosted/` says | This design |
|---|---|---|
| Seams | `current_user`, `authorize`, `project_access`, 404 policy | **Kept**, now implemented locally |
| Sign-in | OIDC + PKCE, no passwords | Local mode adds username + password; OIDC later plugs into `current_user` |
| Sessions / CSRF | server-side sessions, `HMAC(server_key, session_id)`, `__Host-` cookie | **Kept** |
| Keys | never stored by the service; connector pushes status only | **Differs (local mode only):** encrypted per-user vault in SQLite. Not to be reused as-is for a hosted deployment |
| Jobs | server runs no jobs; `render` is `409 not_on_hosted` | **Differs (local mode only):** server runs renders (subprocess) and the publish worker |
| Storage | object store + metadata DB, per-tenant ids | Disk store (`DiskProjectStore`) + SQLite index; project ids stay globally unique |
| Media | signed URLs | Authenticated routes (cookie) in local mode |
| Roles | owner / viewer | admin / member now, viewer reserved |

## Policy checklist (Phase 10 gate)

- [ ] No secret in logs, responses, events, argv (canary test green).
- [ ] Master key outside the DB; file/dir permissions verified at startup.
- [ ] Cross-user 404 on every route group (table-driven test).
- [ ] Login throttling and lockout verified; identical error text.
- [ ] Sessions rotate on login, revoke on logout/password change.
- [ ] `OPENMONTAGE_NO_DOTENV` verified: a render subprocess cannot see the global `.env` keys.
- [ ] Recovery flow tested (code use, admin reset).
- [ ] Honest-limits text shown in Setup and in the user guide.
