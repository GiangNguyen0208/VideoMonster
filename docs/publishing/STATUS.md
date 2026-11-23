# Status

Updated 2026-11-23. Read and update this file before and after any work on this feature.

| Phase | Name | Status | Doc |
|---|---|---|---|
| 0 | Foundations | planned | [phase-0](phases/phase-0-foundations.md) |
| 1 | Accounts and sessions | planned | [phase-1](phases/phase-1-accounts-sessions.md) |
| 2 | Key vault and per-user render | planned | [phase-2](phases/phase-2-key-vault-render.md) |
| 3 | Ownership, route lockdown, migration | planned | [phase-3](phases/phase-3-ownership-lockdown.md) |
| 4 | Warehouse | planned | [phase-4](phases/phase-4-warehouse.md) |
| 5 | Platform accounts + OAuth + Re-login | planned | [phase-5](phases/phase-5-channels-oauth.md) |
| 6 | YouTube publisher | planned | [phase-6](phases/phase-6-youtube.md) |
| 7 | TikTok publisher | planned | [phase-7](phases/phase-7-tiktok.md) |
| 8 | Queue + worker | planned | [phase-8](phases/phase-8-queue-worker.md) |
| 9 | Posting UI | planned | [phase-9](phases/phase-9-posting-ui.md) |
| 10 | Hardening | planned | [phase-10](phases/phase-10-hardening.md) |

Order matters: phases 0-3 are the security base (accounts, vault, ownership); 4 needs 3; 5-9 need 4.

## Decisions log

| Date | Decision |
|---|---|
| 2026-11-23 | Postgres first chosen, then **replaced by SQLite** (automation needs the user's own login; no DB server needed) |
| 2026-11-23 | TikTok Direct Post with a per-post confirm screen; bring-your-own OAuth apps |
| 2026-11-23 | Platform logins are re-done from the UI (Re-login); posts wait in `needs_login` |
| 2026-11-23 | **Studio user accounts required**: sign in before entering AI keys, creating projects or rendering (user requirement) |
| 2026-11-23 | Per-user encrypted key vault; envelope encryption, master key outside the DB |
| 2026-11-23 | One DB file `.backlot/studio.db` (renamed from `publish.db`); module `studio_store` |
| 2026-11-23 | Warehouse = DB index reconciled from disk (user asked for a DB; code review: agent/CLI renders have no hook, so disk stays the truth) |
| 2026-11-23 | Project ownership by a `projects` table; folder layout unchanged; unowned folders are "unassigned" |
| 2026-11-23 | Per-user render key via subprocess + env, with a loader opt-out `OPENMONTAGE_NO_DOTENV` |
| 2026-11-23 | Publishing adapters live in `backlot/publishers/`, not in the agent's tool registry |
| 2026-11-23 | Warehouse UI is a **Videos tab in Library** (assumption, easy to switch to its own page); nav item **Posting** |

## Open questions

| # | Question | Phase |
|---|---|---|
| Q1 | Does a "Testing" consent screen expire refresh tokens after 7 days today? | 5 |
| Q2 | Default `videos.insert` quota after the 2026-06-01 split bucket? | 6 |
| Q3 | Scope needed for `channels.list?mine=true`? | 5 |
| Q4 | Brand accounts: one grant per channel? | 5 |
| Q5 | TikTok per-creator daily cap, duration and resolution limits | 7 |
| Q6 | TikTok audit criteria for a BYO tool; sandbox limits | 7 |
| Q7 | TikTok AI-content label policy beyond `is_aigc` | 7 |
| Q8 | Minimum password policy (draft: 12 chars + deny list) and whether to require a second admin | 1 |
| Q9 | Admin recovery flow if the only admin loses password and recovery codes (draft: CLI `reset-password`, machine owner only) | 1 |
| Q10 | Per-user budgets (today `config.yaml` budgets are global) | 3 |
| Q11 | Should the old global `PUT /setup/env` be removed or kept for admins only after import? | 2 |

## Environment variables introduced

| Variable | Meaning |
|---|---|
| `STUDIO_DB_PATH` | SQLite file (default `.backlot/studio.db`) |
| `STUDIO_MASTER_KEY` | Master key (base64, 32 bytes). Else `.backlot/master.key` (0600), generated on first run. **Never in `.env` inside Docker** |
| `STUDIO_WORKER_ENABLED` | `0` disables the posting worker thread (default `1`; tests set `0`) |
| `STUDIO_WORKER_POLL_SECONDS` | Worker poll interval (default 15) |
| `STUDIO_OAUTH_REDIRECT_BASE` | Base URL for OAuth callbacks (default derived from the request origin / `BACKLOT_PORT`) |
| `OPENMONTAGE_NO_DOTENV` | Set to `1` in render subprocesses: loaders skip the global `.env` |
