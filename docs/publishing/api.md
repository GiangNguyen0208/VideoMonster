# Studio API

Base `/api/v1`. Every route depends on `current_user` (401 `signed_out` without a session) **except** `GET /session` and `/auth/*`. Every non-GET needs the session-bound `X-Studio-Token`. Project-scoped routes use `project_access` (forbidden = the same 404 as unknown). Errors are `{detail, code}` (`PublishError`-style classes added to the `_coded_error` union). Secrets are never returned, only hints.

## Session and accounts (Phase 1)

| Method | Path | Notes |
|---|---|---|
| GET | `/session` | Works signed-out. `{signed_in, needs_bootstrap, user?{id,username,display_name,role}, token, version, features, feature_reasons}` (`features` built per app, not a module global) |
| POST | `/auth/signup` | Only when `needs_bootstrap` (first admin) or an admin creating a user. `{username, display_name, password}`; response includes 8 one-time recovery codes (shown once) |
| POST | `/auth/signin` | `{username, password}`; throttled; same error for unknown user and wrong password; sets the session cookie |
| POST | `/auth/signout` | Revokes this session |
| POST | `/auth/signout-all` | Revokes all of the user's sessions |
| POST | `/auth/password` | `{current, new}`; revokes other sessions |
| POST | `/auth/recovery` | `{username, recovery_code, new_password}` |
| GET | `/auth/sessions` | Own sessions (created, last seen, ip/ua) |
| GET/POST/PATCH | `/admin/users` | Admin: list, create, disable, role, reset password |
| GET | `/admin/unassigned-projects` | Admin: projects with no owner |
| POST | `/admin/projects/{id}/assign` | `{user_id}` |

## Key vault (Phase 2)

| Method | Path | Notes |
|---|---|---|
| GET | `/vault/secrets` | `[{provider, hint, last_check, last_used_at}]` (own only) |
| PUT | `/vault/secrets/{provider}` | `{value}` write-only; `provider` must be in the allow-list derived from the tool probe |
| DELETE | `/vault/secrets/{provider}` | |
| POST | `/vault/secrets/{provider}/check` | Cheap validation call; stores `last_check` |
| POST | `/vault/import-env` | First admin only, once: import known keys from the global `.env` |

`POST /projects` and `POST /projects/{id}/render` return **409 `key_required`** (with `provider`) when the user has no working key. `GET /setup` keeps the global capability probe but reports per-user key presence.

## Projects and ownership (Phase 3)

| Method | Path | Notes |
|---|---|---|
| POST | `/projects` | Creates folder + `projects` row atomically; owner = caller; `project_id_unavailable` on a clash (does not reveal who owns it) |
| GET | `/projects` | The user's projects (replaces the unauthenticated `GET /api/projects`) |
| GET | `/projects/{id}/state`, `/events` (SSE), `/media/{path}`, `/thumb/{path}` | Legacy `/api/project/{id}/...`, `/media/{id}/...`, `/thumb/{id}/...` kept as aliases that run the same `project_access` check |
| GET | `/events` (SSE) | Replaces `/api/library/events`; per-user filtered |
| GET | `/jobs/{job_id}` | 404 unless the caller owns the job |
| GET | `/cost/summary` | Sums only the caller's projects |

## Warehouse (Phase 4)

| Method | Path | Notes |
|---|---|---|
| GET | `/videos?source&q&aspect&cursor` | The caller's videos: `[{id, source, project_id, title, duration_s, width, height, size_bytes, ai_generated, stale, missing, posted_to:[channel ids]}]` |
| POST | `/videos/refresh` | Reconcile now |
| POST | `/videos` | multipart upload; streams to a blob while hashing; 415 `not_a_video`, 413 `too_large`; `deduped` flag |
| GET | `/videos/{id}/media`, `/thumb` | Range-capable; owner check |
| GET | `/videos/{id}/publish-defaults` | Prefill from `publish_text()` + `intake.brief` |
| DELETE | `/videos/{id}` | 409 `video_has_pending` |
| POST | `/projects/{project_id}/post` | "Post this video" from the Result panel: returns the video id and opens the composer (must be under `/projects/{project_id}` so it uses `project_access`) |

## Platform apps and accounts (Phase 5)

| Method | Path | Notes |
|---|---|---|
| GET/POST | `/posting/apps` | `{platform, label, client_id, client_secret}`; returns `redirect_uri`s to register (`127.0.0.1` and `localhost`) |
| PATCH/DELETE | `/posting/apps/{id}` | `app_has_channels` (409) |
| GET | `/posting/accounts` | `[{id, platform, display_name, avatar_url, status, audited, last_login_at, quota?, default_metadata}]` |
| POST | `/posting/accounts/connect` | `{app_id}` -> `{authorize_url}` (stores `return_to`) |
| GET | `/posting/oauth/callback?code&state` | Safe GET; completes the grant, then redirects to the stored `return_to` (`?connected=<id>` or `?error=<code>`); URL never logged |
| POST | `/posting/accounts/{id}/relogin` | Bound to this account; `wrong_account` (409) if a different one comes back |
| POST | `/posting/accounts/{id}/resume` | `needs_login` posts -> `queued` |
| POST | `/posting/accounts/{id}/refresh-info` | |
| PATCH/DELETE | `/posting/accounts/{id}` | defaults / disconnect (revokes at the provider; `account_has_pending`) |

## Posts and queue (Phases 6 to 9)

| Method | Path | Notes |
|---|---|---|
| POST | `/posting/posts/validate` | `{items:[{video_id, account_id, metadata}]}` -> per-item `{ok, issues:[{field, code, message}], warnings}`; TikTok also returns fresh creator options |
| POST | `/posting/posts` | `{items, when:"now"\|"schedule", scheduled_at?, client_nonce}`; validates again; stores the **video snapshot**; idempotent per `video:account:client_nonce` |
| GET | `/posting/queue?state&account&cursor`, `/posting/history?cursor` | Own posts |
| GET | `/posting/posts/{id}` | Row + `events[]` |
| POST | `/posting/posts/{id}/confirm` | TikTok: `{privacy_level, disable_*, brand_*, is_aigc, music_declaration_accepted:true, title}`; server re-queries creator info |
| POST | `/posting/posts/{id}/cancel`, `/retry` | |
| PATCH | `/posting/posts/{id}` | Edit while `draft/scheduled/awaiting_confirm` |
| GET | `/posting/stream` | SSE; compares `MAX(updated_at)` every 2 s |

## Error codes (stable, translated en + vi)

Auth: `signed_out`, `invalid_credentials`, `account_locked`, `password_too_weak`, `bootstrap_closed`, `forbidden_role`.
Vault: `key_required`, `key_invalid`, `provider_not_allowed`, `secret_key_missing`, `store_unavailable`.
Ownership: `project_id_unavailable`, `unknown project` (404 text unchanged).
Warehouse: `not_a_video`, `too_large`, `video_has_pending`, `source_missing`, `source_changed`.
Posting: `app_not_found`, `app_has_channels`, `oauth_state_invalid`, `oauth_denied`, `oauth_exchange_failed`, `wrong_account`, `account_needs_reauth`, `account_has_pending`, `resume_not_allowed`, `validation_failed`, `privacy_not_allowed`, `schedule_in_past`, `schedule_requires_private`, `confirm_required`, `already_uploading`, `quota_exceeded`, `rate_limited`, `platform_rejected`, `unaudited_private_only`, `publish_disabled`.

## Adapter protocol (`backlot/publishers/base.py`)

```python
class Publisher(Protocol):
    platform: str
    scopes: list[str]
    def authorize_url(app, redirect_uri, state, challenge) -> str
    def exchange_code(app, code, redirect_uri, verifier) -> Token
    def refresh(app, token) -> Token                     # TikTok returns a rotated refresh token
    def describe_channel(token) -> ChannelInfo
    def validate(metadata, video, channel) -> list[Issue]
    def publish(pub, video, channel, token, on_progress, session) -> PublishResult  # resumable
    def status(pub, token) -> PublishStatus
    def revoke(token) -> None
```
