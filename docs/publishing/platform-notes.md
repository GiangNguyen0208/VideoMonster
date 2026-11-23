# Platform notes (official docs, fetched 2026-11-23)

`(?)` marks a fact not confirmed on the primary page. Re-verify each `(?)` in the phase named in [STATUS.md](STATUS.md) before relying on it.

## YouTube Data API v3

| Topic | Fact | Source |
|---|---|---|
| Upload | `POST https://www.googleapis.com/upload/youtube/v3/videos`, `part` required, file up to 256 GB, MIME `video/*` or `application/octet-stream` | https://developers.google.com/youtube/v3/docs/videos/insert |
| Resumable flow | POST metadata with `X-Upload-Content-Length/Type` -> `Location` session URI -> PUT bytes. Resume: empty PUT with `Content-Range: bytes */TOTAL`, 308 returns `Range`. 404 = session expired, restart. 5xx: exponential backoff | https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol |
| Chunks | Multiples of 256 KB | https://developers.google.com/youtube/v3/guides/uploading_a_video |
| OAuth (installed app) | Loopback `http://127.0.0.1:port` + PKCE S256; `access_type=offline` for a refresh token | https://developers.google.com/identity/protocols/oauth2/native-app |
| Scopes for insert | `youtube.upload`, `youtube`, `youtube.force-ssl`, `youtubepartner`. Scope for `channels.list` (?) | videos.insert page |
| Refresh token life | "Testing" consent screen: 7 days (?). Production: until revoked or about 6 months unused. Unverified production app with sensitive scopes: warning screen, 100-user cap | https://support.google.com/cloud/answer/15549945 |
| Token limit | Older refresh tokens are invalidated beyond a per-client/user limit | native-app doc |
| Quota | Default: 100 `videos.insert`/day, 10,000 units/day others (?). `videos.insert` has its own bucket since 2026-06-01 (?). `thumbnails.set` 50 units, `videos.update` 50, `channels.list` 1 | https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits, https://developers.google.com/youtube/v3/determine_quota_cost, https://developers.google.com/youtube/v3/revision_history |
| Private lock | The 2020 "unverified project uploads are forced private" rule was reversed 2026-11-02; default privacy is public when unset. Compliance audit still needed for more quota | revision history |
| Schedule | `status.publishAt` (ISO 8601) only with `privacyStatus=private` | https://developers.google.com/youtube/v3/docs/videos |
| Thumbnails | 50 MB limit since 2025-09-14; works for Shorts after processing | revision history |
| Shorts | Vertical, up to 3 min; no API flag, YouTube classifies by shape and length (?) | https://support.google.com/youtube/answer/10059070 |
| Metadata limits | title <= 100 chars, description <= 5000 bytes, tags <= 500 chars total, no `<` `>`; `categoryId` required when updating snippet | videos resource page |
| Disclosure | `status.containsSyntheticMedia` (since 2024-10-30), `selfDeclaredMadeForKids` | revision history |
| Channels | `channels.list?mine=true` (1 unit). Brand accounts: one grant per channel (?) | https://developers.google.com/youtube/v3/docs/channels/list |
| AI policy | Creators must disclose realistic altered/synthetic content; repeated non-disclosure risks removal or Partner Program suspension | https://support.google.com/youtube/answer/14328491 |

### Product consequences (YouTube)

- Default new posts to `private` or scheduled; the user opts into `public`.
- Connect screen warns: publish the consent screen to Production or tokens die in 7 days (?).
- Show "uploads left today" estimate from local counts; map `quotaExceeded` to reschedule.
- AI label toggle defaults ON for generated videos.

## TikTok Content Posting API

| Topic | Fact | Source |
|---|---|---|
| Direct Post | `POST https://open.tiktokapis.com/v2/post/publish/video/init/`, scope `video.publish` | https://developers.tiktok.com/doc/content-posting-api-reference-direct-post |
| Inbox upload | `POST /v2/post/publish/inbox/video/init/`, scope `video.upload`; user finishes in the TikTok app | https://developers.tiktok.com/doc/content-posting-api-reference-upload-video |
| Creator info | `POST /v2/post/publish/creator_info/query/`: `privacy_level_options`, `comment_disabled`, `duet_disabled`, `stitch_disabled`, `max_video_post_duration_sec` | https://developers.tiktok.com/doc/content-posting-api-reference-query-creator-info |
| Status | `POST /v2/post/publish/status/fetch/` `{publish_id}`: `PROCESSING_UPLOAD`, `PROCESSING_DOWNLOAD`, `SEND_TO_USER_INBOX`, `PUBLISH_COMPLETE`, `FAILED`; `publicaly_available_post_id` (sic) after moderation | https://developers.tiktok.com/doc/content-posting-api-reference-get-video-status |
| Rate limits | 6 init requests/min per access token; inbox: 5 pending shares/24 h; per-creator daily Direct Post cap unknown (`spam_risk_too_many_posts`) (?) | upload-video page |
| Audit | Unaudited clients post `SELF_ONLY` only (`unaudited_client_can_only_post_to_private_accounts`). Reported: up to 5 users/24 h, account must be private, internal tools unlikely to pass (?) | https://developers.tiktok.com/doc/content-posting-api-get-started |
| Sandbox | Up to 5 sandboxes / 10 target users, no public Content Posting (?) | https://developers.tiktok.com/doc/add-a-sandbox |
| UX rules | Privacy chosen by the user from a dropdown with no default, only options from creator_info; comment/duet/stitch off by default and greyed when creator disabled them; commercial-content toggle off by default (`brand_organic_toggle`, `brand_content_toggle`; branded content cannot be private); show Music Usage Confirmation / Branded Content Policy; preview before posting, editable title/hashtags, explicit consent; no promotional watermark; show processing progress | https://developers.tiktok.com/doc/content-sharing-guidelines |
| Fields | `privacy_level` (`PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR`, `SELF_ONLY`), `title` <= 2200 UTF-16 runes, `disable_duet/stitch/comment`, `video_cover_timestamp_ms`, `brand_*`, `is_aigc` | direct-post reference |
| Upload | `FILE_UPLOAD`: chunk 5-64 MB (last up to 128 MB), sequential, 1-1000 chunks, max 4 GB, MP4/WebM/MOV, `upload_url` valid 1 h; replies 206 (more), 201 (complete), 403 (expired). `PULL_FROM_URL` needs a verified domain, **not used** | https://developers.tiktok.com/doc/content-posting-api-media-transfer-guide |
| Video limits | Duration/resolution/fps: use `max_video_post_duration_sec`; failure reasons `duration_check_failed`, `frame_rate_check_failed` (?) | |
| OAuth | Authorize `https://www.tiktok.com/v2/auth/authorize/`; desktop flow requires PKCE S256; token `POST https://open.tiktokapis.com/v2/oauth/token/` (form-encoded) | https://developers.tiktok.com/doc/login-kit-desktop, /doc/oauth-get-a-user-access-token |
| Token life | Access 2 h; refresh 180 days; refresh tokens **rotate**, store the new one each time | https://developers.tiktok.com/doc/oauth-user-access-token-management |
| Redirect | Desktop: up to 10 URIs, <512 chars, static, no fragment/params; `http` only for `localhost`/`127.0.0.1` with a port. Web: `https` | login-kit-desktop, login-kit-web |

### Product consequences (TikTok)

- Scheduling only **prepares** a post. At the due time it becomes `awaiting_confirm` and the user confirms in Studio. Fully unattended TikTok posting is not offered.
- Unaudited app: UI preselects and locks `SELF_ONLY`, with a banner explaining audit.
- Always call `creator_info/query` right before showing the confirm screen (options change).
- `is_aigc` defaults ON for generated videos.

## Platform policy checklist (used by Phase 10)

- [ ] Use only the official APIs listed above.
- [ ] YouTube: AI/synthetic label available and defaulted for generated video; `selfDeclaredMadeForKids` always explicit.
- [ ] TikTok: confirm screen shows creator info options, toggles off by default, commercial-content and music declarations, preview, consent.
- [ ] No watermark added by us on TikTok.
- [ ] Respect quotas and 429s; back off, never retry in a tight loop.
- [ ] Tokens revocable: Disconnect revokes at the provider when the API supports it, then deletes local tokens.

## Open questions

| # | Question | Where to verify | Phase |
|---|---|---|---|
| Q1 | 7-day refresh-token expiry in Testing mode, current wording | https://support.google.com/cloud/answer/15549945 | 5 |
| Q2 | Default `videos.insert` quota after split bucket | revision history 2026-06-01 entry, Cloud Console quota page | 6 |
| Q3 | Scope needed for `channels.list?mine=true` | https://developers.google.com/youtube/v3/docs/channels/list | 5 |
| Q4 | Brand-account consent behaviour | live test with a brand channel | 5 |
| Q5 | TikTok per-creator daily post cap; video duration/resolution limits | TikTok FAQ, creator_info `max_video_post_duration_sec` | 7 |
| Q6 | TikTok audit criteria for BYO tools; sandbox limits | https://developers.tiktok.com/doc/getting-started-faq | 7 |
| Q7 | TikTok AI-content labelling policy page | TikTok developer policy and Community Guidelines | 7 |
