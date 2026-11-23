# Phase 5: Platform accounts (channels), OAuth and Re-login

**Goal.** A signed-in Studio user (phases 1-3) brings their own OAuth apps, logs in to any number of accounts on YouTube and TikTok through the platforms' own consent pages, and can **Re-login** from the UI whenever a login dies. Studio never handles a password.

## Scope

0. **Ownership**: every `platform_apps`, `channels` and `publications` row carries the real `owner_id` of the signed-in user; users never see each other's channels. Secrets are encrypted with the owner's data key (phase 0/2).
1. **Platform apps**: CRUD in `studio_channels.py` over `platform_apps`. Client secret write-only; API returns `secret_hint`. Computed `redirect_uri = $PUBLISH_OAUTH_REDIRECT_BASE/api/v1/publish/oauth/callback` (default `http://127.0.0.1:4750`).
2. **Adapter base**: `backlot/publishers/base.py` protocol (see [api.md](../api.md)); `youtube.py` and `tiktok.py` implement only `authorize_url`, `exchange_code`, `refresh`, `describe_channel`, `revoke` in this phase.
3. **Connect flow**: `POST /publish/channels/connect` creates `oauth_states` (random state, PKCE verifier encrypted, 10 min TTL), returns `authorize_url`. The callback is a plain GET (passes the CSRF guard and `TrustedHostMiddleware`); its URL (`code`, `state`) is excluded from logging. It validates and consumes the state in one statement (`DELETE ... RETURNING`), exchanges the code, calls `describe_channel`, inserts/updates `channels` (same `external_id` updates the token, never duplicates).
   - YouTube: loopback + PKCE S256, `access_type=offline`, `prompt=consent` so a refresh token is always returned; scopes `youtube.upload` plus the read scope needed for `channels.list` (**Q3**).
   - `oauth_states` also stores `return_to`: the validated origin of the tab that started the flow (hostname must be in `ALLOWED_HOSTS`). The callback finishes on the registered redirect host and then **redirects back to `return_to`**, so a user working on `localhost:4750` or the Vite dev origin (`127.0.0.1:5173`) is not stranded on another origin; the original tab learns of completion through SSE/`BroadcastChannel`.
   - The redirect base defaults from `BACKLOT_PORT`, but inside Docker `BACKLOT_PORT` is forced to 4750 while the host port may differ: use `PUBLISH_OAUTH_REDIRECT_BASE` or the origin the UI reports. The Add-app dialog shows both the `127.0.0.1` and `localhost` redirect URIs to register. In the dev overlay the provider redirects to the registered port directly, not through Vite.
   - TikTok: authorize URL `https://www.tiktok.com/v2/auth/authorize/`, PKCE S256, scopes `user.info.basic,video.publish`; stores `audited=false` until the user marks the app audited in the app settings.
4. **Token refresh**: `studio_store.get_access_token(channel)` refreshes when expiry is within 5 minutes, inside `BEGIN IMMEDIATE`, so concurrent refreshes serialize. TikTok's rotated refresh token is persisted in the same transaction. `invalid_grant` sets the account `needs_reauth` (with `status_reason`) and moves its pending posts to `needs_login` (Phase 8).
5. **Health**: `refresh-info` re-reads name/avatar. An account is `connected`, `needs_reauth` or `revoked`.
5b. **Re-login** (`POST /publish/channels/{id}/relogin`): same OAuth flow bound to the account (`oauth_states.channel_id`). The callback must return the same `external_id`, otherwise 409 `wrong_account` and nothing is written. On success the same row gets fresh tokens, `status='connected'`, `last_login_at` updated, and the response lists the account's `needs_login` posts so the UI can offer **Resume N posts** (`POST /publish/channels/{id}/resume`).
5c. **Edit app**: change label or client secret (write-only). If the new credentials invalidate existing grants, affected accounts flip to `needs_reauth` on their next refresh.
6. **Disconnect**: provider revoke (best effort) then delete; 409 while non-terminal publications exist.
7. **UI**: Accounts page (add-app dialog with per-platform checklist and the redirect URI to copy, Connect, account cards with badges `Connected` / `Login expired` / `Private only`, **Re-login** button on expired cards, last login date, defaults, Disconnect), a top-of-page banner when any account needs Re-login, i18n.
8. **Setup page**: optional "Publishing" card reporting store and secret-key health.

## Deliverables

`backlot/studio_channels.py`, `backlot/publishers/{base,youtube,tiktok}.py` (auth parts; plain modules, **not** `BaseTool` subclasses, so nothing is added to the agent's tool registry, Setup "Works now" or the `get_by_capability("publish")[0]` test), `studio/src/features/channels/*`, tests.

## Acceptance

- With mocked token/userinfo endpoints: connect two YouTube channels from one app and one TikTok channel; three rows, no secrets in any API response or log line.
- Replayed or expired `state` returns 400 `oauth_state_invalid`; denial returns `oauth_denied` and creates nothing.
- Concurrent refresh calls produce one refresh request and no lost rotated token (test with two threads).
- Re-login with the right account updates the existing row (no duplicate); with a different account returns `wrong_account` and leaves the old tokens untouched.
- After Re-login, `resume` returns the account's `needs_login` posts to `queued`.
- `invalid_grant` on refresh flips the account to `needs_reauth` and its posts to `needs_login`.
- Manual: one real YouTube channel connected by the user; resolves **Q1, Q3, Q4**.

## Tests

`tests/backlot/test_studio_channels.py`, `tests/lib/test_publishers_auth.py` (HTTP mocked, e.g. `responses`/`httpx` mock), redaction test (token strings never in captured logs), Vitest for the dialog and badges.

## Risks

Google Testing-mode token expiry (Q1): UI warning and the Re-login path above. Brand account behaviour (Q4): one connect per channel, documented.
