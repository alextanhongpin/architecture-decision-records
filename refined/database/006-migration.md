# ADR database-006: Database Migration Strategy and Execution

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-002](../database/002-migration-files.md) (file naming/layout), [ADR database-003](../database/003-migrating-sql.md) (safe SQL / expand-contract), [ADR database-004](../database/004-dockertest.md)

## Context

This ADR is the **owner of our migration decision**. The three original migration ADRs
contradicted each other:

- database-002 used dbmate with single-file `-- migrate:up` migrations;
- database-003 relied on generated rollback scripts and "rollback capability";
- database-006 ran migrations embedded in the application for "small" databases, mixed PostgreSQL
  and MySQL syntax, and recommended MySQL-only tools (gh-ost, pt-online-schema-change) as if they
  applied to PostgreSQL.

Running migrations on application start is attractive (no extra pipeline step) but couples a risky,
long-running, single-shot operation to the start-up of N replicas, hides failures behind crash
loops and hits liveness timeouts on anything but trivial changes. Large tables need online
techniques regardless of who runs the SQL.

## Decision

Summary: **plain SQL, versioned, forward-only migrations** (format in
[ADR database-002](../database/002-migration-files.md), writing rules in
[ADR database-003](../database/003-migrating-sql.md)) are applied by **golang-migrate as a separate
pipeline step before the application is deployed**. Breaking changes use expand/contract.
Changes to large tables use online schema-change techniques.

| Aspect | Decision |
|---|---|
| Format | Plain SQL, `YYYYMMDDHHMMSS_description.up.sql`, one logical change per file |
| Tool | golang-migrate (CLI image pinned to an immutable version tag) |
| Direction | Forward-only in production; no down migrations outside local development |
| When | Dedicated pipeline step (CI job / Kubernetes `Job`) **before** the new version rolls out |
| Compatibility | Schema version N+1 must work with app versions N and N+1 (expand/contract) |
| Concurrency | One runner at a time (golang-migrate takes a PostgreSQL advisory lock) |
| Large tables | Online techniques (below); never a blocking rewrite |
| Failure | Stop the deploy; fix forward; `migrate force` only after manual repair |

### Rules

- Migrations **MUST** run as their own step with their own credentials (a DDL-capable role); the
  application role **SHOULD NOT** have DDL privileges.
- The deploy **MUST NOT** proceed if the migration step fails or leaves the version dirty.
- Running migrations on application start **MAY** be used only for trivial deployments: a single
  replica, a database small enough that every migration finishes in seconds (roughly < 1 GB, no
  table > 1M rows), and agreed downtime tolerance (internal tools, prototypes). It **MUST** still use
  the same migration files and golang-migrate library, and must not run from every replica in
  parallel without the advisory lock.
- Contract steps (drops) ship in a release **after** the code that stopped using the objects is
  fully rolled out.
- Every migration sets `lock_timeout` ([ADR database-003](../database/003-migrating-sql.md)); the
  runner itself has an overall timeout.
- The same migration files are applied in integration tests
  ([ADR database-004](../database/004-dockertest.md)), CI and every environment.

### Pipeline

```
build ──► test (migrations applied to fresh DB) ──► migrate (staging) ──► deploy (staging)
                                                     │
                                                     └─► migrate (prod) ──► deploy (prod)
```

```yaml
# Kubernetes Job run by the pipeline before `kubectl rollout`
apiVersion: batch/v1
kind: Job
metadata:
  name: orders-migrate-20261206101500
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 900
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: registry.example.com/orders-migrations:1.42.0   # migrate CLI + db/migrations
          args: ["-path", "/migrations", "-database", "$(DATABASE_URL)", "up"]
          env:
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: orders-db-migrator, key: url } }
```

### Size-based execution

| Table size | Approach |
|---|---|
| Small (< 1M rows, < 1 GB) | Regular migration following [ADR database-003](../database/003-migrating-sql.md) |
| Medium (1M–100M rows) | Same, strictly using `CONCURRENTLY`, `NOT VALID`/`VALIDATE`, and batched backfill jobs outside the migration; rehearse on a production-sized copy |
| Large (> 100M rows or > 100 GB), or any change that needs a full table rewrite | Online schema change: PostgreSQL — new table + trigger/logical-replication sync + batched copy + swap (tooling such as `pgroll` or `pg-osc`); MySQL — `gh-ost` (preferred) or `pt-online-schema-change` |

Online table-swap pattern (PostgreSQL), when a rewrite is unavoidable:

1. Create `orders_new` with the target structure (expand).
2. Install triggers on `orders` that mirror inserts/updates/deletes into `orders_new`.
3. Copy existing rows in keyset batches, throttled on replication lag.
4. Verify row counts/checksums; in one short transaction with `lock_timeout`, rename
   `orders` → `orders_old` and `orders_new` → `orders`.
5. Drop triggers and, in a later release, `orders_old` (contract).

### Monitoring during a migration

- Watch `pg_stat_activity` for sessions waiting on locks held by the migrator, and
  `pg_stat_progress_create_index` for concurrent index builds.
- Watch replication lag; backfill jobs pause when lag exceeds the threshold.
- The migration job logs version, duration and outcome as structured logs
  ([ADR backend-013](../backend/013-logging.md)).

### Embedded runner (trivial deployments only)

```go
package migrations

import (
	"embed"
	"errors"
	"fmt"

	"github.com/golang-migrate/migrate/v4"
	_ "github.com/golang-migrate/migrate/v4/database/postgres"
	"github.com/golang-migrate/migrate/v4/source/iofs"
)

//go:embed *.sql
var files embed.FS

// Up applies pending migrations; used by the migrate CLI wrapper and, for
// trivial single-replica deployments only, at start-up.
func Up(databaseURL string) error {
	src, err := iofs.New(files, ".")
	if err != nil {
		return fmt.Errorf("load migrations: %w", err)
	}
	m, err := migrate.NewWithSourceInstance("iofs", src, databaseURL)
	if err != nil {
		return fmt.Errorf("init migrate: %w", err)
	}
	defer m.Close()
	if err := m.Up(); err != nil && !errors.Is(err, migrate.ErrNoChange) {
		return fmt.Errorf("apply migrations: %w", err)
	}
	return nil
}
```

## Consequences

### Positive

- One canonical way to change schemas; the three migration ADRs no longer conflict.
- Migration failures stop the pipeline visibly instead of crash-looping application pods.
- Rolling deploys are safe because schema and code are compatible across one version.
- Large tables are changed without long locks.

### Negative / Trade-offs

- An extra pipeline step, image and database role per service.
- Expand/contract needs multiple releases for breaking changes.
- Online schema changes for very large tables require specialized tooling and rehearsal.

## Alternatives Considered

- **Always run on application start** — rejected beyond trivial deployments (see Context).
- **Down migrations / generated rollback scripts** — rejected; they cannot restore data and are
  rarely tested. Recovery is roll-forward plus backups/PITR.
- **Declarative schema tools applying diffs directly to production** — rejected; we review and
  version the exact SQL that runs.
