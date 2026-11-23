# Phase 3: Ownership, route lockdown and migration

**Goal.** Each user sees only their own projects and videos, on **every** route, including the legacy ones that are unauthenticated today.

## Scope

1. **`projects` table** (`id` = folder name, `owner_id` NULL = unassigned, `title`, `pipeline_type`, `created_at`, `trashed_at`, `last_scan_at`). Folder names stay globally unique; a clash on create returns a generic `project_id_unavailable` that does not reveal another user's project.
2. **`authorize(user, project_id, access)`** (`studio_api.py:81`) becomes real: owner, or admin for unassigned projects. `project_access` keeps the same 404 for unknown and forbidden.
3. **Create atomically**: `POST /projects` creates the folder and the `projects` row in one step (rollback the folder on DB failure); owner = caller. `studio_catalog.new_project_id` gets the store and checks the DB too.
4. **Reconcile** (shared with the warehouse): startup scan, watcher event and manual Refresh insert rows for folders with no row as **unassigned** (agent/CLI-created projects), mark missing folders `trashed_at`. `_`-prefixed dirs stay ignored (future soft delete).
5. **Legacy route lockdown** (`backlot/server.py`): add `Depends(current_user)` and ownership checks to
   - `GET /api/projects` (filter the cached summaries by owner; make `_summary_cache` per owner or filter after caching),
   - `GET /api/project/{id}/state` and `/events` (check at subscribe),
   - `GET /api/library/events` (per-user filtered queue; today `hub.subscribe()` broadcasts every project id to everyone),
   - `GET /thumb/{id}/{path}` and `GET /media/{id}/{path}` (authorize **before** serving or hitting the thumb cache),
   - `/api/health` and the static SPA stay public. `/demos*` is read-only and public to signed-in users.
   Prefer moving these under `/api/v1` and keeping thin aliases for the old paths during the migration.
6. **Scope the shared state**: `jobs` table gets `owner_id` and `GET /jobs/{id}` checks it; `GET /cost/summary` (`studio_cost.spent_since`) sums only the user's projects; `music_library` becomes per-user (`music/<user>/...`) with a shared read-only default set; `/settings` stays global admin-only for budgets in v1.
7. **Migration**: first admin created in phase 1 gets **all existing projects assigned** (prompt: "assign N existing projects to <you>?"). Remaining folders stay unassigned and visible to admins with **Assign to...**. `.env` keys are imported per phase 2.
8. **Admin view**: "Unassigned projects" list (assign, ignore).
9. **Contract tests** (`tests/contracts/test_studio_store_contract.py`, `test_backlot_contract.py`) updated: every route requires `current_user`, project routes go through `project_access`, plus a **table-driven cross-user test** hitting every route group with user B on user A's project id and expecting 404.
10. **Honest limit** printed in docs and Setup: this is **web/API isolation only**. The CLI, the Claude Code agent and `watchfiles` act as the OS user on `projects/` and bypass it; `await-decision` / `consume-decision` / `spec` / `render` CLIs do no ownership checks; decisions are unsigned files.

## Deliverables

`backlot/migrations/0002_projects.sql`, `studio_store` accessors, `studio_api.py` and `server.py` changes, `studio_catalog` create changes, reconcile function, admin UI, tests.

## Acceptance

- User B gets 404 (identical body to an unknown project) from every project route, `/media`, `/thumb`, `/state`, `/events`; B's library SSE never carries A's project ids.
- Project creation fails cleanly (no orphan folder, no orphan row) when the DB write fails.
- Agent-created folder appears as unassigned within one scan; admin can assign; the owner then sees it.
- Jobs and cost are scoped (A's render job id returns 404 for B; B's cost total excludes A).
- Migration: a repo with 5 existing projects and one `.env` key lands in the first admin's account with nothing lost.
- All previously passing Studio tests pass, updated for authentication via a test helper that signs in.

## Risks

Large blast radius (touches the legacy routes and many tests): land it behind the sign-in from phase 1 and do the route sweep with the route-table test as the guard. Disk ids are global slugs (the hosted doc assumed per-tenant ids): documented difference.
