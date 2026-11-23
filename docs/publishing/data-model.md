# Data model (SQLite)

One file: `.backlot/studio.db` (override `STUDIO_DB_PATH`). Python stdlib `sqlite3` only, no ORM. **One pinned new dependency overall, `cryptography`**, used for envelope encryption (lazy import inside `studio_store`). Opened by `studio_store` with:

```
PRAGMA journal_mode = WAL;      -- readers (API) do not block the worker
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
PRAGMA synchronous = NORMAL;
```
File mode 0600. Schema changes are plain SQL files `backlot/migrations/NNNN_name.sql`, one transaction each, recorded in `schema_migrations` with a file hash; a changed applied file is refused. Requires SQLite >= 3.35 (`RETURNING`), checked at startup (Docker image: Python 3.11 on Debian bookworm, SQLite 3.40).

| Concept | Stored as |
|---|---|
| id | `TEXT` uuid4 hex, generated in Python (projects use the folder name) |
| time | `TEXT` ISO-8601 UTC with `Z`; sorts and compares as text |
| JSON | `TEXT`, validated in Python |
| secret | `BLOB` (AES-GCM ciphertext, see [security.md](security.md)) |
| bool | `INTEGER` 0/1 with `CHECK` |

```mermaid
erDiagram
    users ||--|| user_keys : "has data key"
    users ||--o{ sessions : "signed in"
    users ||--o{ user_secrets : "AI keys"
    users ||--o{ projects : "owns"
    projects ||--o{ videos : "deliverables"
    users ||--o{ platform_apps : "OAuth apps"
    platform_apps ||--o{ channels : "authorizes"
    channels ||--o{ publications : "target"
    videos ||--o{ publications : "source"
    publications ||--o{ publication_events : "timeline"
```

## DDL

```sql
-- 0001_init.sql  (phase 0/1/2)
CREATE TABLE schema_migrations (
  version INTEGER PRIMARY KEY, name TEXT NOT NULL, sha256 TEXT NOT NULL, applied_at TEXT NOT NULL
);

CREATE TABLE users (
  id             TEXT PRIMARY KEY,
  username       TEXT NOT NULL UNIQUE COLLATE NOCASE,
  display_name   TEXT NOT NULL,
  password_hash  TEXT NOT NULL,              -- "scrypt$N$r$p$salt$hash", one-way
  role           TEXT NOT NULL DEFAULT 'member' CHECK (role IN ('admin','member')),
  status         TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','disabled')),
  failed_logins  INTEGER NOT NULL DEFAULT 0,
  locked_until   TEXT,
  created_at     TEXT NOT NULL,
  last_login_at  TEXT
);

CREATE TABLE recovery_codes (
  user_id    TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  code_hash  TEXT NOT NULL,
  used_at    TEXT,
  PRIMARY KEY (user_id, code_hash)
);

CREATE TABLE sessions (
  id_hash     TEXT PRIMARY KEY,              -- sha256 of the cookie value
  user_id     TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at  TEXT NOT NULL,
  expires_at  TEXT NOT NULL,                 -- sliding
  absolute_expires_at TEXT NOT NULL,
  last_seen   TEXT NOT NULL,
  ip          TEXT,
  user_agent  TEXT
);
CREATE INDEX sessions_user_idx ON sessions (user_id);

CREATE TABLE login_attempts (                -- throttling by username and by ip
  key         TEXT NOT NULL,                 -- "u:<username>" or "ip:<addr>"
  at          TEXT NOT NULL
);
CREATE INDEX login_attempts_key_idx ON login_attempts (key, at);

CREATE TABLE user_keys (                     -- envelope encryption
  user_id      TEXT PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  wrapped_dek  BLOB NOT NULL,                -- data key wrapped by the master key
  master_key_id TEXT NOT NULL                -- which master key wrapped it (rotation)
);

CREATE TABLE user_secrets (                  -- the key vault (AI/agent keys)
  id            TEXT PRIMARY KEY,
  user_id       TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider      TEXT NOT NULL,               -- e.g. GEMINI_API_KEY
  ciphertext    BLOB NOT NULL,               -- AAD = user_id|provider
  hint          TEXT NOT NULL,               -- last 4 chars
  last_check    TEXT,                        -- ok | invalid | quota
  last_check_at TEXT,
  last_used_at  TEXT,
  created_at    TEXT NOT NULL,
  UNIQUE (user_id, provider)
);

CREATE TABLE audit_log (
  id       INTEGER PRIMARY KEY AUTOINCREMENT,
  at       TEXT NOT NULL,
  user_id  TEXT,
  action   TEXT NOT NULL,                    -- sign_in, sign_out, sign_in_failed, password_change, key_add, key_use, channel_connect, ...
  detail   TEXT NOT NULL DEFAULT '{}'        -- JSON, redacted
);
CREATE INDEX audit_log_user_idx ON audit_log (user_id, at);

-- 0002_projects.sql  (phase 3)
CREATE TABLE projects (                      -- ownership + index; disk folder is the truth
  id            TEXT PRIMARY KEY,            -- folder name, globally unique
  owner_id      TEXT REFERENCES users(id) ON DELETE SET NULL,   -- NULL = unassigned
  title         TEXT NOT NULL,
  pipeline_type TEXT,
  created_at    TEXT NOT NULL,
  trashed_at    TEXT,
  last_scan_at  TEXT
);
CREATE INDEX projects_owner_idx ON projects (owner_id);

-- 0003_videos.sql  (phase 4)
CREATE TABLE videos (                        -- warehouse index, rebuildable from disk
  id            TEXT PRIMARY KEY,
  owner_id      TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  source        TEXT NOT NULL CHECK (source IN ('project','upload')),
  project_id    TEXT REFERENCES projects(id) ON DELETE CASCADE,  -- source = project
  rel_path      TEXT,                        -- e.g. renders/final.mp4
  blob_sha256   TEXT,                        -- source = upload
  title         TEXT NOT NULL,
  duration_s    REAL,
  width         INTEGER,
  height        INTEGER,
  size_bytes    INTEGER NOT NULL,
  mtime         TEXT,
  sha256        TEXT,                        -- computed lazily for project renders
  probe_json    TEXT NOT NULL DEFAULT '{}',
  deliverable   INTEGER NOT NULL DEFAULT 1 CHECK (deliverable IN (0,1)),
  stale         INTEGER NOT NULL DEFAULT 0 CHECK (stale IN (0,1)),
  missing       INTEGER NOT NULL DEFAULT 0 CHECK (missing IN (0,1)),
  ai_generated  INTEGER NOT NULL DEFAULT 0 CHECK (ai_generated IN (0,1)),
  created_at    TEXT NOT NULL,
  CHECK ((source = 'project' AND project_id IS NOT NULL AND rel_path IS NOT NULL)
      OR (source = 'upload'  AND blob_sha256 IS NOT NULL)),
  UNIQUE (project_id, rel_path),
  UNIQUE (owner_id, blob_sha256)
);
CREATE INDEX videos_owner_idx ON videos (owner_id, created_at);

-- 0004_publishing.sql  (phases 5, 8)
CREATE TABLE worker_lease (id INTEGER PRIMARY KEY CHECK (id = 1), holder TEXT NOT NULL, expires_at TEXT NOT NULL);

CREATE TABLE platform_apps (
  id TEXT PRIMARY KEY,
  owner_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform TEXT NOT NULL CHECK (platform IN ('youtube','tiktok')),
  label TEXT NOT NULL, client_id TEXT NOT NULL,
  client_secret_enc BLOB NOT NULL,           -- owner's DEK
  redirect_uri TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','disabled')),
  created_at TEXT NOT NULL,
  UNIQUE (owner_id, platform, client_id)
);

CREATE TABLE channels (                      -- shown as "accounts" under Posting
  id TEXT PRIMARY KEY,
  owner_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform_app_id TEXT NOT NULL REFERENCES platform_apps(id) ON DELETE RESTRICT,
  platform TEXT NOT NULL CHECK (platform IN ('youtube','tiktok')),
  external_id TEXT NOT NULL, display_name TEXT NOT NULL, avatar_url TEXT,
  scopes TEXT NOT NULL DEFAULT '[]',
  token_enc BLOB NOT NULL,                   -- JSON{access_token, refresh_token,...} under the DEK
  token_expires_at TEXT, refresh_expires_at TEXT,
  status TEXT NOT NULL DEFAULT 'connected' CHECK (status IN ('connected','needs_reauth','revoked')),
  status_reason TEXT,
  audited INTEGER NOT NULL DEFAULT 0 CHECK (audited IN (0,1)),
  default_metadata TEXT NOT NULL DEFAULT '{}',
  connected_at TEXT NOT NULL, last_login_at TEXT NOT NULL, last_ok_at TEXT,
  UNIQUE (owner_id, platform, external_id)
);

CREATE TABLE publications (
  id TEXT PRIMARY KEY,
  owner_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  video_id TEXT NOT NULL REFERENCES videos(id) ON DELETE RESTRICT,
  channel_id TEXT NOT NULL REFERENCES channels(id) ON DELETE RESTRICT,
  state TEXT NOT NULL DEFAULT 'draft' CHECK (state IN
    ('draft','scheduled','awaiting_confirm','queued','uploading','processing',
     'needs_login','published','failed','canceled')),
  scheduled_at TEXT,
  metadata TEXT NOT NULL,                    -- JSON, adapter-validated
  snap_path TEXT, snap_size INTEGER, snap_mtime TEXT, snap_sha256 TEXT,  -- video as queued
  idempotency_key TEXT NOT NULL UNIQUE,
  upload_session BLOB,                       -- encrypted (grants access)
  bytes_sent INTEGER NOT NULL DEFAULT 0,
  external_id TEXT, external_url TEXT,
  attempts INTEGER NOT NULL DEFAULT 0, next_attempt_at TEXT,
  last_error_code TEXT, last_error TEXT,
  locked_by TEXT, locked_until TEXT,
  created_at TEXT NOT NULL, updated_at TEXT NOT NULL, published_at TEXT
);
CREATE INDEX publications_due_idx     ON publications (scheduled_at) WHERE state IN ('scheduled','queued');
CREATE INDEX publications_owner_idx   ON publications (owner_id, state);
CREATE INDEX publications_channel_idx ON publications (channel_id, state);
CREATE INDEX publications_updated_idx ON publications (updated_at);

CREATE TABLE publication_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  publication_id TEXT NOT NULL REFERENCES publications(id) ON DELETE CASCADE,
  at TEXT NOT NULL, kind TEXT NOT NULL, detail TEXT NOT NULL DEFAULT '{}'
);
CREATE INDEX publication_events_pub_idx ON publication_events (publication_id, at);

CREATE TABLE oauth_states (
  state TEXT PRIMARY KEY,
  owner_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform_app_id TEXT NOT NULL REFERENCES platform_apps(id) ON DELETE CASCADE,
  channel_id TEXT REFERENCES channels(id) ON DELETE CASCADE,   -- Re-login: must return this account
  return_to TEXT NOT NULL,                   -- validated origin of the initiating tab
  verifier_enc BLOB NOT NULL,
  expires_at TEXT NOT NULL
);
```

## `publications.metadata` shape

Validated by the platform adapter's `validate()` before any row leaves `draft`.

```jsonc
// YouTube
{ "title": "<=100 chars", "description": "<=5000 bytes", "tags": ["..."],      // <=500 chars total
  "category_id": "22", "privacy": "private|unlisted|public",
  "publish_at": null,                       // RFC3339, requires privacy=private
  "made_for_kids": false, "contains_synthetic_media": true,
  "notify_subscribers": false, "thumbnail_blob_sha256": null }

// TikTok
{ "title": "<=2200 chars", "privacy_level": "SELF_ONLY|...",   // from creator_info options, no default
  "disable_comment": true, "disable_duet": true, "disable_stitch": true,
  "brand_organic_toggle": false, "brand_content_toggle": false,
  "is_aigc": true, "cover_timestamp_ms": 1000,
  "music_declaration_accepted": true,       // set only on confirm
  "confirmed_at": null }
```

## Mapping to the agent's `publish_log` (for any future write-back)

`schemas/artifacts/publish_log.schema.json` has `additionalProperties: false` and a fixed `status` enum.

| `publications.state` | `publish_log.entries[].status` |
|---|---|
| `published` | `published` (+ `url`, `video_id`, `visibility`, `timestamp`) |
| `failed` | `failed` (+ `error`) |
| `awaiting_confirm` | `pending_review` |
| `draft`, `canceled` | `draft` |
| `scheduled`, `queued`, `uploading`, `processing`, `needs_login` | not written until terminal |

## Retention and rules

- `audit_log` kept 400 days; `publication_events` 180 days; `published` publications indefinitely; `sessions` purged at expiry; `login_attempts` older than 1 day purged.
- Deleting a user cascades their keys, secrets, apps, channels, videos index rows; their project **folders stay on disk** and become unassigned (the CLI/agent still see them).
- Deleting a channel is blocked while it has non-terminal publications; a platform app while it has channels; a video while a non-terminal publication references it.
- Blobs in `.backlot/warehouse/` are deleted only when no `videos` row references them.
- TikTok refresh tokens **rotate**: `studio_store.save_token()` runs `BEGIN IMMEDIATE`, reads, refreshes and writes the new pair before `COMMIT`.

## Backup and recovery

- `python -m backlot backup <dest>` uses the SQLite backup API (a plain copy of a live WAL database can be inconsistent).
- The master key is a **separate artifact** (env `STUDIO_MASTER_KEY` or `.backlot/master.key`). Back both up. In the default Docker layout `docker compose down -v` removes DB and a file-based key together.
- Lost master key: rows are intact but secrets unreadable; users re-enter AI keys and re-login channels.

## Why SQLite is enough

| Need | Answer |
|---|---|
| A few people on one machine, tens of posts a day | Far inside its comfort zone |
| Worker + API concurrency | WAL, `BEGIN IMMEDIATE` for claims and token rotation |
| Deployment | One file in the `.backlot` volume; no service, no credentials |
| Hosted later | Out of scope. SQL lives only in `studio_store`, so a Postgres swap is one module; hosted auth/keys follow `docs/ui-plan/hosted/` (see [security.md](security.md#hosted-alignment)) |
