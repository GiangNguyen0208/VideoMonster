# Phase 0: Foundations

**Goal.** Everything later phases stand on: one SQLite store, migrations, the master key, the single store module and a per-app feature flag. No user-visible behaviour change.

## Scope

1. **`backlot/studio_store.py`** (renamed from `publish_store`): opens `.backlot/studio.db` (`STUDIO_DB_PATH` override) with WAL, `foreign_keys=ON`, `busy_timeout=5000`, `synchronous=NORMAL`; file mode 0600; short-lived connections or a small thread-local pool; `migrate()`, `health()`, `backup(dest)`. The **only** backlot module importing `sqlite3`.
2. **Migrations**: `backlot/migrations/NNNN_name.sql`, each in one transaction, `sha256` recorded, changed applied file refused. `0001_init.sql` creates `schema_migrations`, `users`, `sessions`, `user_keys`, `user_secrets`, `projects`, `audit_log` (see [data-model.md](../data-model.md)); later phases add their tables in new files.
3. **Crypto helpers** (inside `studio_store`): lazy `cryptography` import; `wrap_dek / unwrap_dek`, `encrypt(user_id, purpose, bytes)` / `decrypt(...)` (AES-256-GCM, AAD = `user_id|purpose`), `rekey(old, new)`.
4. **Master key** resolution order: `STUDIO_MASTER_KEY` env, else `.backlot/master.key` (0600) via new `machine_store` helpers, else generate into `.backlot/master.key`. **Never `.env`.** Startup message tells the user to back the key up separately from the DB.
5. **`machine_store` additions** (the seam forbids v1 modules doing these): `db_path()`, `key_file_read/write(mode=0600)`, `warehouse_dir()`, blob `add/iter/stat/delete`, thumbnail path (reuse `.backlot/thumbs`). Note `add_music` wraps `project_store.stream_into`; content-addressed blobs need a hashing writer, not a straight reuse.
6. **Dependencies**: add pinned `cryptography` to `requirements.txt` **and `setup.py`**. Never import it at the top level of anything under `tools/` (`tool_registry.discover()` imports every module). Startup asserts SQLite >= 3.35 (needed for `RETURNING`; Docker is Python 3.11 on Debian bookworm with 3.40) and prints a clear message otherwise.
7. **Feature flags**: `FEATURES` stays the base constant; the live dict is built **per app** (`app.state.features`) and returned by `/session` together with `feature_reasons` (why something is off). Never mutate the module global (tests build many apps).
8. **Error class**: `StoreError`/`PublishError(status, code, detail)`; extend the `_coded_error` union in `studio_api.py`.
9. **Test hygiene**: a conftest autouse fixture sets `STUDIO_DB_PATH=tmp_path/...` and `STUDIO_WORKER_ENABLED=0`, so the many tests that call `create_app()` never touch the real DB or start a worker.
10. **Contract tests**: add `studio_accounts`, `studio_vault`, `studio_warehouse`, `studio_channels`, `studio_publish` to `V1_MODULES`; new test "only `studio_store` imports `sqlite3`". `studio_store` is **not** added to `V1_MODULES` or `STORE_MODULES`.
11. **Docker/ops**: DB and key live in `/app/.backlot`. Rename or document the named volume (`backlot-cache` suggests disposable): `docker compose down -v` deletes the DB **and** a `master.key` stored there. Recommend `STUDIO_MASTER_KEY` via `env_file` for durability. Note: WAL on a Docker Desktop bind mount can break locking; use the named volume. Add `stop_grace_period` for the worker.
12. **Docs/env**: `.env.example` gets blank `STUDIO_MASTER_KEY`, `STUDIO_DB_PATH`, `STUDIO_WORKER_ENABLED`.

## Deliverables

`backlot/studio_store.py`, `backlot/migrations/0001_init.sql`, `machine_store` helpers, `requirements.txt`, `setup.py`, conftest fixture, `tests/backlot/test_studio_store.py`, contract test updates.

## Acceptance

- `migrate()` on an empty file creates all tables; rerun is a no-op; a modified applied migration is refused.
- Secret round trip per user; ciphertext differs per call; wrong key or wrong `user_id` AAD raises a typed error; moving a ciphertext to another user fails.
- `rekey()` re-wraps all DEKs in one transaction; an interrupted run leaves the old key valid.
- Master key resolution order covered (env beats file; file generated 0600; unwritable dir produces a clear error).
- `backup()` consistent while another connection writes. Two threads claiming one queued row (`BEGIN IMMEDIATE`) yield one winner.
- DB and key files are 0600 on POSIX.
- `/session` reports `features` per app and `feature_reasons`; module global untouched.
- Whole existing suite still green with the conftest fixture.

## Risks

Lost master key = unreadable secrets (recoverable by re-entering). Network filesystems break SQLite locking: keep `.backlot` local.
