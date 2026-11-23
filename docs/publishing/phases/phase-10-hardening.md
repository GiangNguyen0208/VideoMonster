# Phase 10: Hardening and docs

**Goal.** Make it safe to leave running: auditable, rate-limit friendly, resilient to revoked tokens and policy drift, and documented for users.

## Scope

0. **Security gate**: run the policy checklist in [security.md](../security.md) (canary secrets, cross-user 404 table, throttling, session rotation, `OPENMONTAGE_NO_DOTENV`, recovery). Master-key rotation (`rekey` re-wraps every user data key in one transaction) and a session/audit viewer for admins.
1. **Audit trail**: every state change, label change, confirmation and cancellation is a `publication_events` row with actor (`local` user or `worker:<id>`) and redacted detail. History page exports CSV.
2. **Rate and quota budgets**: per platform app daily counters (YouTube uploads per Pacific day, TikTok init per minute and per day) enforced before claiming; surfaced on channel cards. Resolve remaining open questions (Q2, Q5) from live data and update `platform-notes.md`.
3. **Revoked/expired tokens**: a daily health check (while Studio runs) calls `describe_channel` for each account; failures set `needs_reauth`, move pending posts to `needs_login` and raise the Re-login banner; an account never silently stays `connected` with a dead token. Accounts whose refresh token expires within 7 days show a pre-warning (TikTok 180 days, Google Testing mode 7 days). Optional OS/browser notification hook reuses the existing "notify me" setting.
4. **Redaction**: central log filter removes access/refresh tokens, `code`, `client_secret`, `upload_url`, `Authorization`; test with canary strings through every code path.
5. **Secret hygiene**: `rekey` CLI (`python -m backlot rekey`), documented backup/restore (`python -m backlot backup` copy; the master key is a separate artifact when stored outside the DB), warning when `.env` permissions are not 0600.
6. **Policy checklist run**: re-verify every item in [platform-notes.md](../platform-notes.md) against current official docs; update dates and `(?)` marks.
7. **Failure drills** (documented and scripted): kill the app mid-upload, DB file locked/read-only, revoked token, expired TikTok `upload_url`, quota exhaustion, platform 5xx for 10 minutes. Each has an expected outcome in the test suite.
8. **Docs**: finish user guide (`docs/ui-guide/posting.md`), troubleshooting table by error code, `STATUS.md` closed out, README "honest limits" re-checked.
9. **Optional follow-up (not committed to)**: spec-mode "publish" stage that hands the final render to the warehouse and pre-fills metadata from `publish_log`; a read-only `publish_log` writer so project pages show where a video was posted.

## Acceptance

- Canary-secret test finds no secret in logs, API responses, events or error messages.
- Dead-token account flips to `needs_reauth` within one health-check cycle and its pending posts wait in `needs_login`, not silently failed.
- Every drill in item 7 passes.
- A fresh clone can follow the docs to: set the key, connect one account, publish one private video, then Re-login after revoking access.

## Risks

Policy and API drift is permanent; the checklist and dated notes make drift visible rather than preventing it.
