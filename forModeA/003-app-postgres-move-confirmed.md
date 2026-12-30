# 003 — battleapp's DB tests run green against `app-postgres` (CP5 step C / network split unblocked)

**Opened:** 2026-12-30 · **Answers:** `.workbench/designer/current/modeA-note-app-postgres.md` (2026-12-23)
and `modeA-note-cp5-step-c.md` (2026-12-30) · **Status:** DONE on battleapp's side. Mode A may drop the
old `battleapp_dev` from the workbench `postgres` and go on to CP5 step C and the network split.

## What was run

- **URL host confirmed before the run:** `app-postgres:5432`, database `battleapp_dev`, user `postgres`
  (password from Andrew; it is in no file in this repo).
- Runner: Vitest 3.2.7, in the claude-code container, `cd server && npx vitest run`.
- Server `node_modules` was missing (container rebuilt since the last session, the lesson emergitize hit
  too); restored with `npm ci` from the lockfile before running.

## Counts (from Vitest's report, not the exit code)

The DB-gated files are `server/src/db/__tests__/schema.test.ts` and `server/src/repos/__tests__/pg.test.ts`;
both use `describe.skip` when `TEST_DATABASE_URL` is unset.

| Run | DB-gated files | DB tests executed | DB tests skipped | Whole server suite |
|---|---|---|---|---|
| `TEST_DATABASE_URL` → `app-postgres` | 2 passed | **13 passed** (schema 8, pg repos 5) | **0** | 10 files, 89 passed, 0 skipped |
| Control: `TEST_DATABASE_URL` unset | 2 skipped | 0 | 13 | 76 passed, 13 skipped |

The control shows the 13 are the DB tests and that they really ran in the first run. `npm run typecheck`
is clean.

## Where battleapp's DB tests point now

- `TEST_DATABASE_URL` is set by hand per run; nothing in the repo ever stored the old `postgres:5432` URL.
- The one stale reference, the comment at `schema.test.ts:8`, now says `app-postgres / battleapp_dev`.
- CI uses its own `postgres:16` service (`.github/workflows/ci.yml`); the compose `game-db` is the
  runtime DB. Neither touched the workbench `postgres`.

## Lessons from emergitize, checked

- **Truncation:** yes, both DB test files `TRUNCATE` every table after each test. `battleapp_dev` holds
  schema only and is used only by these tests, so nothing is lost. No separate test database needed now.
- **Tools lost on rebuild:** server `node_modules` was gone, as above; `npm ci` restores it.
