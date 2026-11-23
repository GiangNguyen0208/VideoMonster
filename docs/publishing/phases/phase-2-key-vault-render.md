# Phase 2: Key vault and per-user render

**Goal.** A user must be signed in to enter agent/AI keys. Keys are encrypted per user and used only for that user's jobs. Project creation and rendering stay locked until the user has a working key.

## Scope

1. **`backlot/studio_vault.py`** (v1 module): add/rotate/delete a secret (`provider` in an allow-list derived from the tool probe, same source as `studio_setup.allowed_env_keys`), list with hints, "validate" (cheap call, e.g. model list) with result stored as `last_check`. Write-only: responses carry `{provider, hint, last_check, last_used_at}`.
2. **Routes** (all `current_user`): `GET/PUT/DELETE /api/v1/vault/secrets`, `POST /vault/secrets/{provider}/check`. The old global `PUT /setup/env` is removed for non-admin and, once keys are imported, disabled (`STUDIO_READONLY_ENV` behaviour is kept for the legacy path while it exists).
3. **Setup page**: capability probe (ffmpeg, tools) stays **global**; the *key present* state and `KeyForm` become **per user**. Footer text changes from "stored in .env" to "encrypted, only your jobs can use it". The "locked / unlock more with one key" cards reflect the signed-in user's keys. `probe_cache` stays global but the `build_view(probe)` overlays the user's key presence.
4. **Gating**: `has_gemini_key()` (`backlot/studio_spec.py:100`) takes the user; `flow_state`/`render_view` expose per-user `gemini_key`; project creation (`POST /projects`) and `POST /render` return 409 `key_required` with the provider name; UI shows "Add your Gemini key to start" with a link to Setup.
5. **Render as a subprocess**: `studio_spec.start_render` stops running `render_project` in a thread. It authorizes, decrypts the **owner's** key, and spawns `python -m backlot render <id>` with the key in the **environment** (never argv) plus `OPENMONTAGE_NO_DOTENV=1`. Progress is read from the process's JSON-lines stdout (add `--progress-json` to `cmd_render`), mapped to `job.progress/output` as today. `jobs.start` is still used; the job gains `owner_id`.
6. **Loader opt-out**: `lib/env_loader.load_env`, `tools/base_tool._load_dotenv` and `tools/tool_registry.discover` skip the global `.env` when `OPENMONTAGE_NO_DOTENV=1`. Without this flag the global `.env` silently refills missing vars in the child.
7. **Import existing keys**: on first admin creation, if `.env` holds known provider keys, offer a one-time import into that admin's vault; afterwards the UI offers to remove them from `.env`.
8. **Use audit**: every decryption writes `audit_log(action='key_use', detail={provider, job})` and updates `last_used_at`.
9. **Docs**: [security.md](../security.md) rules 1-5 are test-enforced here.

## Deliverables

`backlot/studio_vault.py`, `studio_spec.start_render` rewrite, `cmd_render --progress-json`, loader opt-out in three files, Setup/KeyForm changes, tests.

## Acceptance

- Signed-out `PUT /vault/secrets` is 401. A secret is never returned; a canary key does not appear in logs, responses, SSE, process `argv` (inspect `ps`-style via the spawned `Popen` args in a test) or `render_run.json`.
- User A's render subprocess env contains A's key and **not** B's nor the global `.env` keys (opt-out verified with a canary in `.env`).
- Two users rendering at once do not mix keys (fake tool prints the key hash it saw).
- `POST /projects` and `POST /render` without a key: 409 `key_required`; with a key: success.
- Spec-mode flow: render progress in the UI is unchanged (steps, parts done, failure list).
- Existing `studio_spec` tests updated to the subprocess path (fake subprocess helper).

## Risks

Subprocess startup cost (about a second) is negligible against render time. The agent (Claude Code in the terminal) still reads the **global `.env`**: Studio's vault does not change how the agent authenticates. State this on the Setup page. Rendering from the CLI by the machine owner keeps using `.env` (no user context).
