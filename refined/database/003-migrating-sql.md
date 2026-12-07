# ADR database-003: Writing Safe Schema Changes (Expand/Contract)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-006](../database/006-migration.md) (owner of the migration decision), [ADR database-002](../database/002-migration-files.md), [ADR database-005](../database/005-limit-text-length.md)

## Context

A migration that is correct SQL can still cause an outage: an `ALTER TABLE` that takes an
`ACCESS EXCLUSIVE` lock and waits behind a long query blocks every reader; a full-table `UPDATE`
bloats the table and saturates replicas; dropping a column breaks the old application version still
serving traffic during a rolling deploy. ORMs hide the generated SQL, which makes this worse.

The original ADR proposed regex-based "dangerous SQL" validators, `EXPLAIN`-based syntax checks
and automatically generated rollback scripts. These are unreliable (regexes cannot parse SQL,
`EXPLAIN` does not accept DDL, generated rollbacks cannot restore dropped data) and contradict our
forward-only policy ([ADR database-006](../database/006-migration.md)). This ADR replaces them with
rules for writing the SQL itself.

## Decision

Every schema change is written so that it is **backward compatible with the currently deployed
application** and **takes only brief locks**. Breaking changes are split into
**expand → migrate → contract** steps across separate deploys. Recovery is by rolling forward, with
backups/PITR as the last resort, never by generated down scripts.

### Rules

- Every migration **MUST** start with `SET lock_timeout = '5s';` (and a `statement_timeout`
  appropriate to the step) so that a blocked DDL fails fast instead of queueing traffic behind it.
- The running application version **MUST** work with both the old and the new schema. Never rename
  or drop a column/table, or change its type, in one step.
- Index creation on existing tables **MUST** use `CREATE INDEX CONCURRENTLY` (alone in its file,
  see [ADR database-002](../database/002-migration-files.md)); drops use `DROP INDEX CONCURRENTLY`.
- New foreign keys and `CHECK` constraints on existing tables **MUST** be added `NOT VALID` and
  validated in a later migration with `ALTER TABLE ... VALIDATE CONSTRAINT` (which takes only a
  `SHARE UPDATE EXCLUSIVE` lock).
- Adding `NOT NULL` to an existing column: add `CHECK (col IS NOT NULL) NOT VALID`, validate it,
  then `SET NOT NULL` (PostgreSQL 12+ skips the scan using the validated check), then drop the check.
- Adding a column with a constant default is safe (metadata-only since PostgreSQL 11). Volatile
  defaults (`now()`, `gen_random_uuid()`) on large tables rewrite the table: add the column nullable,
  backfill, then set the default.
- Backfills of more than a few thousand rows **MUST NOT** run inside a schema migration. Run them as
  a batched, resumable job using keyset pagination (never `OFFSET`), with small transactions and a
  pause between batches.
- Destructive steps (`DROP COLUMN`, `DROP TABLE`) happen only in the contract phase, after the code
  that used them has been removed from all running versions, and after confirming a backup exists.
- Migrations **MUST** be linted in CI with `squawk` (PostgreSQL) and applied to a production-like
  copy (or a restored snapshot) before production for any change to a table over ~1M rows.

### Expand/contract example: rename `users.full_name` to `display_name`

| Phase | Migration / deploy | App behavior |
|---|---|---|
| 1. Expand | `ALTER TABLE users ADD COLUMN display_name text;` | Writes both columns, reads `full_name` |
| 2. Migrate | Batched backfill job copies `full_name` → `display_name` | Writes both, reads `display_name` with fallback |
| 3. Enforce | Add `NOT NULL` via `CHECK ... NOT VALID` → `VALIDATE` → `SET NOT NULL` | Reads/writes `display_name` only |
| 4. Contract | `ALTER TABLE users DROP COLUMN full_name;` (next release) | — |

```sql
-- 20261206100000_add_users_display_name.up.sql  (phase 1: expand)
SET lock_timeout = '5s';
ALTER TABLE users ADD COLUMN display_name text;
```

```sql
-- 20261210100000_add_users_display_name_not_null_check.up.sql  (phase 3: enforce, part 1)
SET lock_timeout = '5s';
ALTER TABLE users
    ADD CONSTRAINT users_display_name_not_null CHECK (display_name IS NOT NULL) NOT VALID;
```

```sql
-- 20261210100100_validate_users_display_name.up.sql  (phase 3: enforce, part 2)
SET lock_timeout = '5s';
ALTER TABLE users VALIDATE CONSTRAINT users_display_name_not_null;
ALTER TABLE users ALTER COLUMN display_name SET NOT NULL;
ALTER TABLE users DROP CONSTRAINT users_display_name_not_null;
```

### Batched backfill

```go
// Backfill copies full_name into display_name in small keyset batches.
func Backfill(ctx context.Context, db *sql.DB, batchSize int) error {
	lastID := "00000000-0000-0000-0000-000000000000"
	for {
		var n int
		err := db.QueryRowContext(ctx, `
			WITH batch AS (
				SELECT id FROM users
				WHERE id > $1::uuid AND display_name IS NULL
				ORDER BY id
				LIMIT $2
			), upd AS (
				UPDATE users u SET display_name = u.full_name
				FROM batch WHERE u.id = batch.id
				RETURNING u.id
			)
			SELECT (SELECT count(*) FROM upd),
			       coalesce((SELECT id FROM upd ORDER BY id DESC LIMIT 1), $1::uuid)::text`,
			lastID, batchSize).Scan(&n, &lastID)
		if err != nil {
			return fmt.Errorf("backfill batch after %q: %w", lastID, err)
		}
		if n == 0 {
			return nil
		}
		slog.InfoContext(ctx, "backfill batch done", "rows", n, "last_id", lastID)
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(100 * time.Millisecond):
		}
	}
}
```

### Operation cheat sheet (PostgreSQL)

| Operation | Safe form |
|---|---|
| Add nullable column / constant default | Direct `ADD COLUMN` |
| Add index | `CREATE INDEX CONCURRENTLY` (own file) |
| Add FK / CHECK | `NOT VALID`, then `VALIDATE CONSTRAINT` |
| Set NOT NULL | Validated `CHECK` first, then `SET NOT NULL` |
| Change column type | New column + backfill + switch + drop (expand/contract) |
| Rename column/table | New column/view + dual write + switch + drop |
| Drop column/table | Contract phase only, after code no longer references it |
| Large table rewrite | Online tool, see [ADR database-006](../database/006-migration.md) |

### Recovery

- A failed migration is fixed by a new forward migration. If golang-migrate marks the version
  dirty, fix the database manually, then `migrate force <version>`.
- Because each step is backward compatible, rolling back the *application* never requires
  rolling back the *schema*.
- Data loss is recovered from backups/point-in-time recovery, which must exist before any contract
  step.

## Consequences

### Positive

- Migrations no longer cause lock pile-ups or break the running version during rolling deploys.
- Mistakes are caught by linting and production-like rehearsal instead of in production.
- A single, explainable recovery model (roll forward) instead of untested down scripts.

### Negative / Trade-offs

- Breaking changes take several deploys and some temporary dual-write code.
- Backfill jobs are extra code to write, run and monitor.
- `lock_timeout` makes migrations fail under contention; they must be retried at a quieter time.

## Alternatives Considered

- **Regex/`EXPLAIN` validators and auto-generated rollback scripts** — rejected as unreliable (see
  Context).
- **Maintenance windows with downtime** — acceptable only for internal tools with agreed downtime.
