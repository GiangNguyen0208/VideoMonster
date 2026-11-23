# Phase 6: YouTube publisher

**Goal.** Upload a warehouse video to a connected YouTube channel with correct metadata, resumably, honoring quota and disclosure rules.

## Scope

1. **`validate(metadata, video, channel)`**: title 1-100 chars, no `<` `>`; description <= 5000 bytes, no `<` `>`; tags total <= 500 chars; `privacy` in `private|unlisted|public` (default `private`); `publish_at` only with `private`, must be in the future (UTC); `made_for_kids` required (explicit bool); `contains_synthetic_media` bool; thumbnail <= 50 MB image. Warnings: not vertical or > 3 min (will not be a Short), file extension/codec unusual.
2. **`publish()`** (`backlot/publishers/youtube.py`):
   - Start session: POST metadata (`snippet`, `status` incl. `privacyStatus`, `publishAt`, `selfDeclaredMadeForKids`, `containsSyntheticMedia`) with `X-Upload-Content-Length/Type`; store the `Location` URI in `publications.upload_session` immediately.
   - Send in chunks (multiple of 256 KB, default 8 MB) with `Content-Range`; update `bytes_sent` and heartbeat after each chunk.
   - Resume: empty PUT `Content-Range: bytes */TOTAL`; 308 `Range` header gives the offset; 404 means session expired, start over; 5xx and connection errors use exponential backoff with jitter.
   - Success 201 -> `external_id`, `external_url = https://youtu.be/<id>`; set `processing` until `videos.list?part=status` reports `uploaded|processed` (poll, bounded).
   - Thumbnail: `thumbnails.set` after processing (cost 50 units); failure is a warning, not a failed post.
3. **Quota**: map `quotaExceeded` to `quota_exceeded` and reschedule to the next reset (midnight Pacific) without consuming an attempt. Keep a local counter of uploads per app per Pacific day; expose "uploads left (estimate)" on the channel. Resolve **Q2** and set the default limit from the first live run.
4. **Errors**: `forbidden`/`uploadLimitExceeded`/`invalidMetadata` etc. mapped to stable codes with plain messages; auth errors go through the Phase 5 refresh; if the grant is dead the post becomes `needs_login` (kept) and the account `needs_reauth`, so the user Re-logins from the UI.
5. **AI label**: `contains_synthetic_media` defaults from `videos.ai_generated`; changing it away from the default writes a `label_changed` event.

## Deliverables

`backlot/publishers/youtube.py` (full), `studio_publish.validate` for YouTube, tests, `platform-notes.md` updates for resolved questions.

## Acceptance

- Mocked server tests: normal upload; drop at 40% then resume from the reported offset; 404 session restart; 503 backoff then success; `quotaExceeded` reschedule; invalid metadata surfaced as `validation_failed` before any network call.
- Metadata validator table-tested on every limit (boundary +/- 1).
- Schedule: `publishAt` sent only with `private`; past time rejected `schedule_in_past`.
- Manual: user posts one `private` video to a test channel, then one scheduled, then confirms thumbnail and AI label in YouTube Studio.

## Tests

`tests/lib/test_youtube_publisher.py` (local fake upload server), `tests/backlot/test_studio_publish_validate.py`.

## Risks

Quota unknown (Q2): conservative default (assume 100/day) and clear messaging. API behaviour changes (recent 2026-11-02 privacy change): default `private` explicitly in the request, never rely on the platform default.
