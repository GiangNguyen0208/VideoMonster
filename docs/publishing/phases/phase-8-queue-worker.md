# Phase 8: Queue, scheduler and worker

**Goal.** Reliable background publishing that survives restarts, never double-posts, runs on a schedule, and pauses (not loses) posts when an account's login dies.

## Scope

1. **Process**: the worker is a background thread (`backlot/publish_worker.py`) started **only from the FastAPI lifespan** (never from `create_app()` or at import), like the project watcher in `server.py`, and **joined in the lifespan `finally`** next to the watcher cancel. `STUDIO_WORKER_ENABLED=0` turns it off; the test conftest sets it (several tests build the real app). Optional headless mode: `python -m backlot publish-worker` (new subcommand in `backlot/__main__.py`) for running without the UI.
2. **Single owner**: the worker takes the one-row `worker_lease` table (`holder`, `expires_at`), renewing every 10 s; lease lasts 30 s. A second server process, a uvicorn reload or the headless command sees a live lease and idles. Claiming is also transactional, so a split-brain would still not double-post.
3. **Loop** (uses only `studio_store` + adapters):
   - Promote due rows: `scheduled` -> `queued` (YouTube) or `awaiting_confirm` (TikTok) when `scheduled_at <= now`.
   - Claim one `queued` row with the `BEGIN IMMEDIATE ... UPDATE ... RETURNING` statement in [architecture.md](../architecture.md); set `locked_by`, `locked_until = now + 5 min`.
   - Run the adapter **as the publication's owner**: decrypt only that owner's channel tokens (audit `key_use`); never cache plaintext;
   - Run the adapter; heartbeat extends `locked_until` before every network call and per chunk; write `publication_events` for claimed, progress milestones, retry, published, failed.
   - Poll `processing` rows for completion (platform status).
   - Sleep `STUDIO_WORKER_POLL_SECONDS` (default 15); an in-process event wakes it early when the API creates or confirms a post.
4. **Retry policy**: transient errors back off 30 s, 2 m, 10 m, 30 m, 2 h (+/-20% jitter), max 5 attempts, then `failed` with the last error code. Quota and rate-limit reschedules do not consume attempts.
5. **Dead login handling**: when token refresh fails with `invalid_grant` (or the platform says the grant was revoked), the account becomes `needs_reauth` and **all its non-terminal posts become `needs_login`** (kept, not failed). After Re-login (Phase 5), `POST /publish/channels/{id}/resume` (or the "Resume N posts" button) returns them to `queued`; overdue scheduled ones run immediately with `late_by` recorded.
6. **Idempotency**: `idempotency_key` UNIQUE; the worker never starts a new upload when `upload_session` exists, it resumes. After a crash between "platform accepted" and "row updated", it asks the platform first (YouTube: `videos.list` by id; TikTok: `status/fetch` by `publish_id`) before re-uploading.
7. **Time**: store UTC; the UI converts to and from the browser timezone and always shows the zone name. A schedule missed because Studio was closed runs when it comes back, event `late_by`. The schedule picker states: "Studio must be running at that time."
8. **Cancellation**: honored before `uploading`; during upload it is refused (`already_uploading`) in v1.
9. **Graceful shutdown**: on stop, finish the current chunk, release the lease (`expires_at = now`) and the row lease, exit.
10. **Live updates**: `GET /publish/stream` (SSE) compares `MAX(updated_at)` every 2 s and pushes changes; no database notification feature is needed.

## Deliverables

`backlot/publish_worker.py`, lifespan hook, optional CLI subcommand, queue/history/resume routes (`studio_publish.py`, `studio_channels.py`), tests.

## Acceptance

- Two worker instances against one DB file with 20 due rows publish each exactly once (fake adapter counts calls).
- Hard-kill the process mid-upload; on restart the worker resumes from `upload_session` and the fake platform receives one video.
- A past `scheduled_at` runs once at startup with `late_by` recorded.
- Retry timing follows the table with an injected clock; attempts exhausted -> `failed`; `retry` requeues.
- Quota reschedule does not increment `attempts`.
- `invalid_grant` during a run: account `needs_reauth`, its posts `needs_login`; after a mocked Re-login + resume they publish.
- Stopping the server leaves no stuck lease (lease expires or is released).

## Tests

`tests/backlot/test_publish_worker.py` with a fake adapter and a `tmp_path` SQLite file, clock injected; a slow subprocess kill test.

## Risks

Large uploads outlive the row lease: renewed before every network call. A very long Studio shutdown mid-chunk: lease expiry (5 min) before another holder retries; acceptable for a single-user tool.
