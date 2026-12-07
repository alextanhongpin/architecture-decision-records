# Database ADRs

These are the reviewed, accepted architecture decisions for our data layer: PostgreSQL schema
design and migrations, concurrency control, queues and events on PostgreSQL, and Redis usage.
Follow [CONVENTIONS.md](../CONVENTIONS.md) when adding or changing an ADR. Its canonical
decisions table lists the cross-cutting rules every ADR must respect. Database-owned canonicals:
migrations ([006](006-migration.md)), idempotency ([011](011-idempotency.md)) and background
jobs / queues ([024](024-postgres-job-queue.md)).

## Index

| ADR | Title | Notes |
|---|---|---|
| [001](001-database-orm.md) | Database Access with Bun and Raw SQL | |
| [002](002-migration-files.md) | Migration File Naming and Layout | Aligns with 006 |
| [003](003-migrating-sql.md) | Writing Safe Schema Changes (Expand/Contract) | Aligns with 006 |
| [004](004-dockertest.md) | Database Integration Testing with Docker | Testing canonical (DB side) |
| [005](005-limit-text-length.md) | Limit Text Length | |
| [006](006-migration.md) | Database Migration Strategy and Execution | **Canonical: migrations** |
| [007](007-optimistic-locking.md) | Optimistic Locking | `version` column semantics |
| [008](008-pessimistic-locking.md) | Pessimistic Locking | |
| [009](009-database-design-record.md) | Database Design Records (DDR) | |
| [010](010-state-machine.md) | Persisting State Machines in the Database | |
| [011](011-idempotency.md) | Idempotency | **Canonical: idempotency** |
| [012](012-redis-convention.md) | Redis Usage Conventions | Aligns with backend-035 |
| [013](013-logging.md) | Database Query Logging and Observability | DB angle of backend-013 |
| [014](014-version.md) | Data Format Version in Database Rows | `data_version`, distinct from 007's `version` |
| [015](015-debug-redis-memory.md) | Debugging and Controlling Redis Memory | |
| [016](016-user-preferences.md) | User Preferences Storage | |
| [017](017-deferred-computation.md) | Deferred Computation | Uses the 024 queue |
| [018](018-rate-limit.md) | Rate Limit Storage (Redis and PostgreSQL) | Storage angle of backend-004 |
| [019](019-update.md) | Safe Update Patterns | |
| [020](020-storage.md) | Storage Efficiency and Data Lifecycle | |
| [021](021-postgres-app.md) | PostgreSQL-Centric Application Toolkit (DApp) | Merges duplicate `021-postgres-app-new.md` |
| [022](022-independent-schema.md) | Independent Schemas per Domain | |
| [023](023-processing-outbox.md) | Processing the Transactional Outbox | Aligns with 024 and golang-022 |
| [024](024-postgres-job-queue.md) | PostgreSQL Job Queue (FOR UPDATE SKIP LOCKED) | **Canonical: background jobs**; absorbs original 025 |
| 025 | *PostgreSQL as a Scalable Queue* | Merged into [024](024-postgres-job-queue.md) |

## Shared conventions for database ADRs

- **Concurrency columns.** `version BIGINT` is the optimistic-lock counter, incremented only by
  `UPDATE` statements (007). `data_version SMALLINT` names a row's format (014). Never use one
  for the other.
- **Time.** Timestamps are `TIMESTAMPTZ`. Money is `NUMERIC` or `BIGINT` minor units, never
  floating point.
- **Text.** `TEXT` with `CHECK (char_length(...) <= n)` rather than `VARCHAR(n)` (005).
- **Code.** Go examples use `log/slog`, `any`, `errors.Is/As` with `%w`, and context-aware
  `database/sql`/pgx calls with deadlines.
- **Async work.** Background work goes through the job queue (024). Events go through the outbox
  (023). Nothing publishes directly after commit.
