# Phase 4: Warehouse (per-user video store)

**Goal.** Every product a user makes appears in **their** warehouse automatically, and they can add videos from their own computer. The warehouse is the source for posting.

## Design: DB index, disk stays the truth

Code review facts that shape this: renders come from spec mode, the CLI, Studio jobs and agent-driven pipelines. Only the first three go through Studio, **none** fire a registration hook, and agent output names vary (`final.mp4`, `output.mp4`, `video.mp4`, timestamped HyperFrames files, plus intermediates like `body.mp4`). So the `videos` table is an **index that is reconciled from disk**, never authoritative, rebuildable at any time.

```mermaid
flowchart LR
    R[Renders on disk\nprojects/ID/renders/*] -->|startup scan, watcher event, render-complete hook, Refresh| X[reconcile]
    U[Upload from computer\n.backlot/warehouse/sha256] --> X
    X --> V[(videos table\nowner_id, project_id, sha256, snapshot)]
    V --> L[Library: Videos tab]
    V --> P[Post composer]
```

## Scope

1. **Deliverable rule** (`reconcile_project`): prefer entries in `artifacts/render_report.json` `outputs[]`; else the newest of `renders/*.{mp4,webm,mov}` excluding known intermediates (`body`, `assembled`, `reframed`, `end_tag*`, `*_overlay`); never the `demos` pseudo-project. Reuse `state._scan_media` and `studio_results.list_results` (they already join `render_report` facts and cached `ffprobe`).
2. **Reconcile triggers**: server startup; the existing `_watch_projects` change event (debounced per project); `on_success` of the spec render job (`studio_spec.start_render`, which today passes none); manual **Refresh**. Missing file marks the row `missing`, never deletes it while publications reference it.
3. **`videos` row**: `owner_id` (from `projects.owner_id`), `project_id` FK, `rel_path`, `source` (`project` | `upload`), title (from `project.json`/intake), duration/size/resolution (probe), `sha256` (computed lazily, on first queue or on request), `deliverable`, `stale`, `ai_generated` (true when the project has a `production_spec` or a generation pipeline), `mtime`.
4. **Snapshot at queue time**: when a post is created, `publications` copies `snap_path, snap_size, snap_mtime, snap_sha256`. The worker refuses to upload when the file no longer matches (`source_changed`), because spec mode overwrites `final.mp4` on re-render. For uploads (content-addressed) this cannot happen.
5. **Upload from computer**: `POST /warehouse/videos` streams to a temp blob while hashing, validates with `ffprobe` (video stream, duration > 0), moves to `.backlot/warehouse/<sha256>.<ext>`, inserts the row for the signed-in user. Same file twice by the same user returns the same row (`deduped`); two users uploading the same bytes share one blob with separate rows (blob deleted when the last row goes). Cap `STUDIO_MAX_UPLOAD_MB`.
6. **Prefill** for posting: `studio_results.publish_text()` (title, description, hashtags from the agent's `publish_log`) with fallback to `intake.brief` (topic as description draft, `platform`, `aspect`, `language`). Spec-mode projects have no publish stage, so the fallback matters.
7. **Media serving**: `GET .../media` (Range) and `.../thumb` authorize by owner; project renders resolve through `ProjectFiles.local_file`, uploads through `machine_store.iter_blob`.
8. **UI**: **Library gets two tabs**, *Projects* (unchanged) and *Videos* (grid/list of the user's videos: thumbnail, title, source, duration, size, aspect, "posted to" icons, `Stale`/`Missing` badges), filters (text, source, aspect, platform fit), **Upload video** button, **Post** on each card. Result panel gets **Post this video**. Admin sees an "Unassigned" filter for videos of unassigned projects.
9. **Naming**: nav and copy say *Videos* (the user's warehouse); no separate "Warehouse" menu item. i18n `warehouse.*` keys in en + vi.

## Deliverables

`backlot/migrations/0003_videos.sql`, `backlot/studio_warehouse.py`, `machine_store` blob helpers, watcher/job hooks, `studio/src/features/library/VideosTab.tsx` and friends, tests.

## Acceptance

- A render produced by the CLI or an agent (not by Studio) appears in the owner's Videos within one reconcile; intermediates and `demos` do not.
- User B never sees A's videos (404 on media/thumb; absent in lists).
- Overwriting `final.mp4` after a post was queued makes that post fail with `source_changed`, not upload new content.
- Upload dedupe per user; shared blob survives deleting one of two rows; delete blocked while a non-terminal publication references the row.
- Rebuild test: drop the `videos` table, run reconcile, state equals before (except uploads, which are re-indexed from blob sidecar JSON written next to each blob).
- Prefill returns agent text when a `publish_log` exists and `intake.brief` fallback otherwise.

## Risks

Reconcile cost grows with project count: scan is incremental by `(mtime, size)` and debounced. Two sources of ownership truth (folder vs row) are avoided by making `projects.owner_id` the only owner field; videos inherit it.
