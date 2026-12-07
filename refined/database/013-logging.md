# ADR database-013: Database Query Logging and Observability

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Applies [ADR backend-013](../backend/013-logging.md) (logging canonical) to the data layer; related [ADR backend-002](../backend/002-correlation-id.md), [ADR database-015](015-debug-redis-memory.md), [ADR database-024](024-postgres-job-queue.md)

## Context

Slow queries, missing indexes, lock waits and pool exhaustion usually go unnoticed until users
feel them. We need visibility into database behavior from two sides:

- **Application side:** which code path issued which statement, how long it took, how many
  rows it touched, and which request it belonged to.
- **Server side:** what PostgreSQL itself saw (slow statements, plans, lock waits, DDL), including
  traffic that does not come from our services (migrations, ad-hoc sessions, cron jobs).

Constraints:

- Statements and bind parameters can contain PII and secrets.
- Logging every query is expensive in latency, storage and money.
- Logging must follow the canonical format of [ADR backend-013](../backend/013-logging.md):
  structured JSON, `log/slog` in Go, `snake_case` keys, the standard keys
  (`ts, level, msg, service, env, request_id, trace_id, error`), never log secrets/PII, and log
  an error once, at the boundary that handles it.

The original draft used `zap`, a `correlation_id` key, `log_statement = 'all'` (which contradicts
its own "slow queries only" goal and writes every parameter to disk), pre-PostgreSQL 13
`pg_stat_statements` columns and the `pg_stat_activity.waiting` column that was removed in 9.6.
This version fixes those points and moves Redis/cache monitoring to
[ADR database-015](015-debug-redis-memory.md).

## Decision

We instrument the data layer with **metrics and traces for every statement**, and **logs only
for slow statements** (and, in development, optionally all statements). On the server we enable
the slow-query log, `auto_explain`, `pg_stat_statements`, lock-wait logging and DDL logging.
Data-change auditing is a domain concern handled with audit tables, not with statement logs.

### Application-side rules

- Every query MUST go through one instrumented layer (a `database/sql` wrapper or a pgx
  `QueryTracer`). Repositories MUST NOT log queries themselves.
- The instrumented layer MUST record for every statement:
  - a histogram `db_query_duration_seconds{operation,table}`;
  - a counter `db_query_errors_total{operation,table,code}` where `code` is the SQLSTATE
    (for example `23505`) or `unknown`;
  - an OpenTelemetry span named `db.<operation>` with `db.system=postgresql`,
    `db.operation`, `db.sql.table` and the sanitized statement.
- A statement whose duration is `>= DB_SLOW_QUERY_THRESHOLD` (default `100ms`) MUST be logged at
  `warn` with message `slow query`. Fast successful statements are logged at `debug` only when
  `DB_LOG_ALL_QUERIES=true`, which MUST be off in production.
- Failed statements MUST NOT be logged by the instrumented layer. It records the metric and the
  span error and returns the error, wrapped with `%w`; the boundary that handles the error logs
  it once (canonical rule).
- Log entries MUST use these keys: `request_id` and `trace_id` (taken from `context.Context`),
  `db_operation`, `db_table`, `query_fingerprint`, `statement` (the parameterized SQL text,
  truncated to `DB_MAX_STATEMENT_LENGTH`, default 1000), `duration_ms`, `rows_affected`.
- Bind parameters MUST NOT be logged in production. `DB_LOG_PARAMETERS=true` is allowed only
  in local development. We log the statement template (`$1`, `$2` placeholders), never SQL with
  values interpolated.
- Connection pool statistics MUST be exported with the Prometheus `collectors.NewDBStatsCollector`
  (or the pgxpool equivalent). `sql.DBStats` counters are cumulative; we expose them as counters
  instead of adding them to our own counters on every tick.
- Every query MUST run with a context deadline ([ADR golang-007](../golang/007-timeouts.md)), so
  a slow query fails instead of hanging.

### Instrumented wrapper (essential code)

```go
package dbobs

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log/slog"
	"time"

	"github.com/jackc/pgx/v5/pgconn"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/trace"
)

type Config struct {
	SlowQueryThreshold time.Duration // DB_SLOW_QUERY_THRESHOLD, default 100ms
	LogAllQueries      bool          // DB_LOG_ALL_QUERIES, dev only
	MaxStatementLength int           // DB_MAX_STATEMENT_LENGTH, default 1000
}

type DB struct {
	db      *sql.DB
	cfg     Config
	logger  *slog.Logger
	tracer  trace.Tracer
	metrics *Metrics
}

func (d *DB) ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error) {
	info := Analyze(query) // operation, table, fingerprint; never looks at args
	ctx, span := d.tracer.Start(ctx, "db."+info.Operation)
	defer span.End()

	start := time.Now()
	res, err := d.db.ExecContext(ctx, query, args...)
	elapsed := time.Since(start)

	var rows int64 = -1
	if err == nil {
		rows, _ = res.RowsAffected()
	}
	d.observe(ctx, span, info, query, elapsed, rows, err)
	if err != nil {
		return nil, fmt.Errorf("exec %s %s: %w", info.Operation, info.Table, err)
	}
	return res, nil
}

func (d *DB) observe(ctx context.Context, span trace.Span, info QueryInfo, query string,
	elapsed time.Duration, rows int64, err error) {
	span.SetAttributes(
		attribute.String("db.system", "postgresql"),
		attribute.String("db.operation", info.Operation),
		attribute.String("db.sql.table", info.Table),
		attribute.String("db.statement", truncate(query, d.cfg.MaxStatementLength)),
	)
	d.metrics.duration.WithLabelValues(info.Operation, info.Table).Observe(elapsed.Seconds())

	if err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, "query failed")
		d.metrics.errors.WithLabelValues(info.Operation, info.Table, sqlState(err)).Inc()
		return // logged once by the caller that handles the error
	}

	level, msg := slog.LevelDebug, "query executed"
	if elapsed >= d.cfg.SlowQueryThreshold {
		level, msg = slog.LevelWarn, "slow query"
	} else if !d.cfg.LogAllQueries {
		return
	}
	// request_id and trace_id are added by the context-aware slog handler (backend-013).
	d.logger.LogAttrs(ctx, level, msg,
		slog.String("db_operation", info.Operation),
		slog.String("db_table", info.Table),
		slog.String("query_fingerprint", info.Fingerprint),
		slog.String("statement", truncate(query, d.cfg.MaxStatementLength)),
		slog.Int64("duration_ms", elapsed.Milliseconds()),
		slog.Int64("rows_affected", rows),
	)
}

func sqlState(err error) string {
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) {
		return pgErr.Code
	}
	return "unknown"
}
```

`QueryContext` and `QueryRowContext` follow the same shape. With pgx natively, implement
`pgx.QueryTracer` (`TraceQueryStart` / `TraceQueryEnd`) with the same body instead of a wrapper.

### Server-side configuration

```ini
# postgresql.conf (or the managed-service parameter group)
log_min_duration_statement = 500ms   # server-side slow log; app threshold is lower
log_statement = 'ddl'                # audit every schema change; never 'all' in production
log_lock_waits = on                  # logs waits longer than deadlock_timeout (1s)
log_temp_files = 0
log_connections = on
log_disconnections = on
log_line_prefix = '%m [%p] user=%u db=%d app=%a client=%h '

shared_preload_libraries = 'pg_stat_statements,auto_explain'
pg_stat_statements.max = 10000
pg_stat_statements.track = top

auto_explain.log_min_duration = 1s
auto_explain.log_analyze = on
auto_explain.log_buffers = on
auto_explain.sample_rate = 0.1       # log_analyze adds overhead; sample it
```

- Each service MUST set `application_name` in its DSN so server logs and `pg_stat_activity`
  identify the caller.
- We review the top statements from `pg_stat_statements` weekly and when latency alerts fire
  (PostgreSQL 13+ column names):

```sql
SELECT queryid, calls,
       round(mean_exec_time::numeric, 1)  AS mean_ms,
       round(total_exec_time::numeric, 0) AS total_ms,
       rows,
       round(100.0 * shared_blks_hit / nullif(shared_blks_hit + shared_blks_read, 0), 1) AS hit_pct,
       left(query, 200) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

- Lock waits are investigated with `pg_blocking_pids()` and `wait_event_type`
  (not the removed `waiting` column):

```sql
SELECT a.pid, a.application_name, a.wait_event_type, a.wait_event,
       pg_blocking_pids(a.pid) AS blocked_by,
       now() - a.query_start   AS waiting_for,
       left(a.query, 200)      AS query
FROM pg_stat_activity a
WHERE cardinality(pg_blocking_pids(a.pid)) > 0;
```

### Audit

- **Schema changes:** captured by `log_statement = 'ddl'` and by the migration history table
  ([ADR database-006](006-migration.md)).
- **Data changes:** recorded by the application in domain audit/history tables written in the
  same transaction as the change (for example `order_status_history` in
  [ADR database-019](019-update.md)). Statement logs are not an audit trail.
- **Compliance access auditing** (who read what), when required, uses the `pgaudit`
  extension with `pgaudit.log = 'read,write,ddl'` on the specific roles/tables in scope, shipped
  to a separate retention-controlled sink.

### Alerts

```yaml
groups:
  - name: database
    rules:
      - alert: DatabaseSlowQueriesP95
        expr: histogram_quantile(0.95, sum by (le) (rate(db_query_duration_seconds_bucket[5m]))) > 0.5
        for: 5m
        labels: { severity: warning }
      - alert: DatabaseErrorRate
        expr: sum(rate(db_query_errors_total[5m])) > 1
        for: 5m
        labels: { severity: critical }
      - alert: DatabasePoolSaturated
        expr: go_sql_in_use_connections / go_sql_max_open_connections > 0.9
        for: 5m
        labels: { severity: warning }
```

## Consequences

### Positive

- Every statement is measured and traced at low cost; only the interesting ones are logged.
- Logs are joinable with the request (`request_id`, `trace_id`) and follow the shared format.
- No parameters or interpolated SQL reach the logs, so PII exposure is limited to statement text.
- Server-side settings cover traffic that bypasses our services and catch plan regressions.

### Negative / Trade-offs

- A wrapper or tracer must be maintained and used everywhere; direct `*sql.DB` use bypasses it.
- `pg_stat_statements` and sampled `auto_explain` add a small, measurable server overhead.
- Without parameters in logs, reproducing a slow query sometimes needs `EXPLAIN` with
  representative values from the developer.
- Table/operation labels derived from SQL parsing are heuristics; complex statements may be
  labelled `other`.

## Alternatives Considered

- **`log_statement = 'all'`:** complete but expensive and writes every parameter (PII) to disk.
  Rejected.
- **Logging failed queries in the wrapper:** produces duplicate error logs, since the handling
  boundary logs them too. Rejected in favor of metrics + spans + one log at the boundary.
- **APM agent only:** helpful but does not cover server-side events (lock waits, DDL,
  autovacuum) or give us SQLSTATE-level metrics. Used as a complement, not a replacement.

## References

- PostgreSQL documentation: error reporting and logging, `pg_stat_statements`, `auto_explain`
- OpenTelemetry semantic conventions for database spans
