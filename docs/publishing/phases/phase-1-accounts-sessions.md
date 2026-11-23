# Phase 1: Studio accounts and sessions

**Goal.** Nobody can enter keys, create projects or render without signing in. Replaces the always-`local` user with real accounts.

## Scope

1. **`backlot/studio_accounts.py`** (v1 module, no fs/DB calls; uses `studio_store`): create first account, sign-up (admin-created for later users), sign-in, sign-out, change password, recovery-code use, admin reset, list/disable users, revoke sessions.
2. **Password hashing**: stdlib `hashlib.scrypt` (N=2^15, r=8, p=1), parameters embedded in the stored string, constant-time compare, rehash on login if parameters are older. Policy: >= 12 chars, small deny list, not equal to the username. Details in [security.md](../security.md).
3. **Sessions**: random 256-bit id in the cookie, SHA-256 stored; 14-day sliding and 90-day absolute expiry; rotation at sign-in; revoke on sign-out/password change; "sign out everywhere".
4. **Throttling**: per username and per IP exponential delay after 5 failures; identical error for unknown user and wrong password; `locked_until`.
5. **`current_user`** (`studio_api.py:72`) reads the session cookie and returns `User(id, username, role)`; raises 401 `signed_out`. `authorize` stays permissive until phase 3 (ownership) but is now called with a real user.
6. **`GET /api/v1/session`** becomes reachable signed-out and returns `{signed_in, needs_bootstrap, user?, token, features, feature_reasons}`. CSRF token = `HMAC(server_key, session_id)`; `studio_csrf_guard` resolves the session first. Middleware ordering and the 401-vs-403 behaviour are specified and tested.
7. **First run**: empty `users` means only "create the first account" works; it becomes admin and receives the 8 one-time recovery codes (shown once, stored hashed).
8. **SPA**: sign-in and first-run screens, route guard (everything except the sign-in page needs a session), account menu (change password, recovery codes regenerate, sign out, sign out everywhere), `services/http.ts` session promise refreshed on sign-in/out, 401 handler returns to sign-in, i18n `accounts.*` in en + vi.
9. **Audit**: sign-in/out, failures, password changes, role changes into `audit_log`.

## Deliverables

`backlot/studio_accounts.py`, routes under `/api/v1/auth/*` (`signup`, `signin`, `signout`, `password`, `recovery`, `sessions`), `studio_api.py` changes, `studio/src/features/accounts/*`, `routes/signin.tsx`, tests.

## Acceptance

- Empty DB: only bootstrap works; after one account exists, bootstrap returns 409.
- Wrong password and unknown user give the same status/text/timing class; 6th rapid failure is delayed/locked; success resets the counter.
- Cookie flags (`HttpOnly`, `SameSite=Lax`, `Secure` when HTTPS); session id in DB is only a hash; rotation on sign-in; old cookie dies after sign-out and after password change.
- Non-GET without a valid session-bound token: 401/403 as specified; the previous global-token behaviour is gone.
- Every `/api/v1` route except `/session` and `/auth/*` returns 401 signed-out (contract test iterates the route table).
- Recovery code works once; admin reset revokes target's sessions.
- Vitest (Vietnamese): sign-in form, first-run flow, redirect on 401, i18n parity.

## Risks

Locking yourself out: recovery codes and a documented CLI escape hatch `python -m backlot reset-password <user>` (machine-owner only, writes an audit row). Cookie `Secure` needs HTTPS; plain `http://127.0.0.1` uses the non-prefixed cookie name. The hosted design specifies OIDC; this local password mode must keep `current_user` as the only seam so OIDC can replace it.
