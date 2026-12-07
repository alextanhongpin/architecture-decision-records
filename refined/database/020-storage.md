# ADR database-020: Storage Efficiency and Data Lifecycle

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-005](005-limit-text-length.md) (text length), [ADR database-016](016-user-preferences.md), [ADR database-024](024-postgres-job-queue.md), [ADR database-009](009-database-design-record.md)

## Context

Storage footprint drives cost, backup and restore time, cache hit rate and query latency. Most
waste comes from a few recurring decisions:

- tables that grow without limit and have no lifecycle;
- oversized or wrong data types;
- relationships modelled without regard to access patterns;
- large blobs kept in hot rows;
- no visibility into what is growing.

The original draft had several inconsistencies:

- It labelled a separate profile table "bad" and then recommended separating rarely used data.
- It enforced a per-user row limit with a `CHECK` containing a subquery, which PostgreSQL rejects.
- It recommended `VARCHAR(255)` over `TEXT`, contradicting
  [ADR database-005](005-limit-text-length.md).
- It claimed `JSONB` is smaller than `JSON` (it usually is not; it is faster to query) and that
  `HSTORE` beats `JSONB`.
- It defined a partitioned table whose primary key omitted the partition key, which is invalid.
- It stored a Bloom filter as one row updated under `FOR UPDATE` on every insert, a global hot
  spot.

## Decision

We design for storage efficiency through a short set of rules about **types, relationships,
large values and lifecycle**, and we make growth **visible**. Specialized structures (bit
flags, Bloom filters, HyperLogLog) are used only when measurements justify them, and in the store
that supports them natively.

### Data types

- **Text:** use `TEXT` with `CHECK (char_length(col) <= n)` (or the domains from
  [ADR database-005](005-limit-text-length.md)) for length limits. `VARCHAR(n)` has no storage
  advantage in PostgreSQL. `CHAR(n)` is used only for truly fixed codes (`CHAR(2)` country,
  `CHAR(3)` currency).
- **Integers:** use the smallest type that will never overflow: `SMALLINT` for small enums or
  counts, `INTEGER` for most counters, `BIGINT` for identities of growing tables and for money in
  minor units. Changing the type of a large table later is a table rewrite.
- **Enumerations:** `TEXT` with a `CHECK` list is the default because it is readable and cheap to
  extend. `SMALLINT` codes are allowed for very large tables when documented in the design record.
- **Money:** `NUMERIC(p,s)` or `BIGINT` minor units, never floating point.
- **Time:** `TIMESTAMPTZ` for instants, `DATE` for calendar dates (4 bytes), ranges
  (`tstzrange`, `int4range`) for intervals, with exclusion constraints when overlaps are forbidden.
- **Network and identifiers:** `INET`/`CIDR` for addresses (7–19 bytes, with operators) instead of
  text. `UUID` (16 bytes) instead of UUID strings (36+ bytes). Prefer time-ordered UUIDv7 or
  `BIGINT` identity for large, insert-heavy tables, for index locality.
- **Semi-structured data:** `JSONB` for attributes that vary per row or are read as a whole. Stable,
  frequently filtered fields get real columns. We do not use `HSTORE` or `JSON` for new work.
- **Booleans:** separate `BOOLEAN` columns are the default, because PostgreSQL packs them well
  and they stay queryable. Bit strings (`BIT(n)`, integer masks) are only for very wide flag sets
  on very large tables, behind accessor functions.
- **Column order:** in new wide, high-volume tables, order columns from fixed-width large
  (`BIGINT`, `TIMESTAMPTZ`) to small to variable-width, to reduce alignment padding.

### Relationships

- **One-to-one:** keep frequently read attributes in the main table. Move rarely read or large
  attributes (bio, settings blobs) to a side table keyed by the same ID, so hot rows stay narrow.
  This applies one rule, "split by access pattern", and does not contradict combining tables.
- **One-to-many that grows without limit** (notifications, events, logs) MUST have a lifecycle:
  archive or delete after a retention period, enforced by a scheduled job. Business caps such as
  "at most 100 unread notifications" are enforced in the write path, not with a subquery `CHECK`.
  The write path does it with an insert that deletes or archives the oldest rows in the same
  transaction, or with a counter row updated conditionally.
- **Many-to-many:** a join table with a composite primary key is the default (indexable,
  constraint-checked). `UUID[]`/`TEXT[]` arrays are allowed for small, bounded collections that
  are always read with the parent and never need referential integrity (for example tags),
  with a GIN index if filtered.
- **Sparse attributes:** use `JSONB` (preferred) or a narrow key/value table when attributes need
  per-key history or constraints ([ADR database-016](016-user-preferences.md) is an example).
  Full EAV for core business data is not allowed.

### Large values

- Values over ~2 KB are compressed and moved out of line (TOAST) automatically. On PostgreSQL 14+,
  set `ALTER TABLE ... ALTER COLUMN ... SET COMPRESSION lz4` for large text/JSONB columns.
- Binary objects (files, images, exports) larger than ~1 MB go to object storage. The database
  stores the key, size, content type and checksum.
- Application-level compression (gzip of a JSON payload into `BYTEA`) is allowed only for
  write-once archives that are never queried in SQL.
- Bulk loads use `COPY` (pgx `CopyFrom`), not row-by-row `INSERT`.

### Lifecycle and partitioning

- Every table records its expected growth and retention in its design record
  ([ADR database-009](009-database-design-record.md)).
- High-volume append-only tables (events, metrics, job history) are range-partitioned by time.
  Retention then becomes `DROP`/`DETACH PARTITION` instead of massive `DELETE`s. The partition key
  MUST be part of the primary key and of every unique index.
- Partitions are created ahead of time by a scheduled job (or `pg_partman`). A missing future
  partition is an alertable condition.
- Deletes of non-partitioned data run in bounded batches (`DELETE ... WHERE id IN (SELECT ...
  LIMIT 5000)`), so vacuum and replicas keep up.
- Indexes are storage too. Unused indexes (`pg_stat_user_indexes.idx_scan = 0` over 30 days, not
  backing a constraint) are reviewed and dropped. Partial indexes are used for skewed predicates
  (for example `WHERE status = 'pending'`).

```sql
CREATE TABLE metrics (
    metric_name  TEXT             NOT NULL,
    recorded_at  TIMESTAMPTZ      NOT NULL,
    id           BIGINT GENERATED ALWAYS AS IDENTITY,
    value        DOUBLE PRECISION NOT NULL,
    tags         JSONB,
    PRIMARY KEY (recorded_at, id)            -- includes the partition key
) PARTITION BY RANGE (recorded_at);

CREATE TABLE metrics_2026_12 PARTITION OF metrics
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

-- Retention: detach and drop whole months.
ALTER TABLE metrics DETACH PARTITION metrics_2025_11 CONCURRENTLY;
DROP TABLE metrics_2025_11;

-- Business cap without a subquery CHECK: keep the newest 100 unread notifications.
WITH inserted AS (
    INSERT INTO notifications (user_id, message) VALUES ($1, $2) RETURNING user_id
)
UPDATE notifications SET archived_at = now()
WHERE id IN (
    SELECT id FROM notifications
    WHERE user_id = $1 AND archived_at IS NULL AND is_read = false
    ORDER BY created_at DESC
    OFFSET 99
);
```

### Specialized structures

- **Approximate membership / cardinality:** Bloom filters and HyperLogLog belong in Redis
  (`BF.*` with RedisBloom, `PFADD`/`PFCOUNT`) or in the `hll` extension. They are not stored as a
  single `BYTEA` row updated under a row lock, which serializes all writers. Use them only when an
  exact index or `COUNT(DISTINCT)` has been measured as too expensive, and document the accepted
  error rate.
- **Spatial:** `point`/PostGIS types instead of separate lat/lon text columns.

### Visibility

A scheduled job exports table, index and TOAST sizes as metrics. We alert on unexpected growth
rate and on dead-tuple ratio:

```sql
SELECT c.oid::regclass                          AS table_name,
       pg_total_relation_size(c.oid)            AS total_bytes,
       pg_relation_size(c.oid)                  AS heap_bytes,
       pg_indexes_size(c.oid)                   AS index_bytes,
       coalesce(pg_total_relation_size(c.reltoastrelid), 0) AS toast_bytes,
       s.n_dead_tup, s.n_live_tup
FROM pg_class c
JOIN pg_stat_user_tables s ON s.relid = c.oid
WHERE c.relkind IN ('r', 'p')
ORDER BY total_bytes DESC
LIMIT 50;
```

## Consequences

### Positive

- Smaller hot rows and indexes, so better cache hit rates and faster scans, backups and restores.
- Retention is cheap and predictable with partitions and batched deletes.
- Types carry meaning and constraints (INET, ranges, NUMERIC), which prevents bad data as well
  as saving space.
- Growth is visible before it becomes an incident.

### Negative / Trade-offs

- Partitioning adds operational work (partition creation, key constraints, cross-partition
  uniqueness limits).
- Moving blobs to object storage means two systems must stay consistent (orphan cleanup job).
- Arrays and JSONB give up referential integrity; we accept that only for bounded, non-critical
  data.
- Choosing types for the long term (BIGINT vs INTEGER) costs a little space now to avoid rewrites
  later.

## Alternatives Considered

- **`VARCHAR(255)` everywhere:** no storage gain in PostgreSQL and an arbitrary limit.
  Rejected in favor of `TEXT` + explicit checks (database-005).
- **Bit-packed flags as the default:** saves bytes but hurts readability and indexing. Kept as an
  exception.
- **Bloom filter rows in PostgreSQL:** global write hot spot. Rejected in favor of Redis or
  extensions.
- **Deleting old data with large `DELETE` statements:** bloats tables and lags replicas.
  Rejected for high-volume tables in favor of partitions.
