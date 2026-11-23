# Phase 7: TikTok publisher

**Goal.** Post to TikTok with Direct Post, in line with TikTok's content-sharing guidelines: live creator options, explicit user choices, consent per post.

## Scope

1. **Creator info**: `GET`-style helper calling `POST /v2/post/publish/creator_info/query/` (needs a valid access token). Returns `privacy_level_options`, `comment_disabled`, `duet_disabled`, `stitch_disabled`, `max_video_post_duration_sec`. Exposed to the UI via `POST /publish/posts/validate` and the confirm dialog (never cached longer than 5 minutes).
2. **`validate()`**: title <= 2200 UTF-16 runes; `privacy_level` must be one of the live options, with **no default**; disabled toggles must stay disabled; branded content cannot be `SELF_ONLY`; duration <= `max_video_post_duration_sec`; container MP4/WebM/MOV, size <= 4 GB. Unaudited app: only `SELF_ONLY` accepted (`unaudited_private_only`).
3. **Confirm contract**: a TikTok publication can reach `queued` only through `POST /publish/posts/{id}/confirm` with `music_declaration_accepted: true` and an explicit `privacy_level`. The server re-queries creator info and rejects a stale option (`privacy_not_allowed`). `confirmed_at` is stored in metadata and in an event.
4. **`publish()`**: `POST /v2/post/publish/video/init/` with `post_info` (title, privacy, toggles, `brand_*`, `is_aigc`, `video_cover_timestamp_ms`) and `source_info` (`FILE_UPLOAD`, `video_size`, `chunk_size`, `total_chunk_count`). Chunking: 5-64 MB chunks, last up to 128 MB, sequential PUTs with `Content-Range` to `upload_url` (valid 1 h; on 403 re-init); handle 206 and 201. Persist `publish_id` in `upload_session`.
5. **Status polling**: `POST /v2/post/publish/status/fetch/` every 5-10 s with backoff: `PROCESSING_UPLOAD` / `PROCESSING_DOWNLOAD` -> `processing`; `PUBLISH_COMPLETE` -> `published` (store `publicaly_available_post_id` when present); `FAILED` -> `failed` with `fail_reason` mapped to codes.
6. **Rate limits**: 6 init requests/min per token (client-side limiter); `spam_risk_too_many_posts` and 429 -> `rate_limited` with backoff.
7. **Audit awareness**: channel `audited` flag (set by the user in app settings after TikTok approves). Unaudited -> `SELF_ONLY` locked in the UI with a banner explaining the audit.
8. **Inbox mode**: out of scope for v1 (user chose Direct Post); the adapter leaves a clearly marked extension point.
9. **No watermark**, no promotional overlay; the video is sent unchanged.

## Deliverables

`backlot/publishers/tiktok.py` (full), confirm route and state transitions, validator, tests; update `platform-notes.md` and resolve **Q5, Q6, Q7**.

## Acceptance

- Mocked TikTok: init -> chunk PUTs (206 then 201) -> status `PROCESSING_UPLOAD` -> `PUBLISH_COMPLETE`.
- Expired `upload_url` (403) re-inits once; `unaudited_client_can_only_post_to_private_accounts` surfaces as `unaudited_private_only` and never retries.
- Unit: a `queued` TikTok row cannot exist without `confirmed_at`; a request with `PUBLIC_TO_EVERYONE` when options exclude it is rejected.
- Refresh-token rotation persisted after each refresh (reused from Phase 5).
- Manual: user posts one `SELF_ONLY` video from a sandbox/target account and checks it in the TikTok app.

## Tests

`tests/lib/test_tiktok_publisher.py` (fake server), `tests/backlot/test_publish_confirm.py`, Vitest for the confirm dialog (no default selection, toggles off, checkbox required).

## Risks

Public posting requires the user's own audit approval and may be refused for a private tool; documented, not fixable in code. Policy drift (Q7): the policy checklist in [platform-notes.md](../platform-notes.md) is re-run in Phase 10.
