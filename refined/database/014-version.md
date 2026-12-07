# ADR database-014: Data Format Version in Database Rows

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-007](007-optimistic-locking.md) (the `version` lock column, which is a different thing), [ADR database-006](006-migration.md) (expand/contract), [ADR database-009](009-database-design-record.md)

## Context

Fast-moving products change what a row *means* more often than they change the schema:

- a reference number moves from `REF-YYMMDD-<hash>` to a UUID and later to a business format;
- an address moves from a single text field to structured fields in JSONB;
- a price gains a currency and later a locale.

Rewriting a large table in one migration is slow and risky, and during a rolling deploy two
application versions read and write the same rows. We need each row to say which format it is
in, so code can interpret old rows correctly while they are migrated gradually.

The original draft mixed two version notions: an `app_version` semver string with
compatibility rules and a `data_version` integer, and its "Related" section described this ADR
as "version-based concurrency control", which is the job of the `version` column of
[ADR database-007](007-optimistic-locking.md). It also migrated rows with `LIMIT/OFFSET` while
changing the filtered column, which skips rows, and did not protect the backfill against
concurrent writers. This version settles those points.

## Decision

Tables whose row format evolves get an integer **`data_version`** column that names the format
of that row. Code branches only on `data_version` (or on a per-field format discriminator),
reads every supported version by **upcasting to the current in-memory model**, always
**writes the current version**, and old rows are converted by an idempotent, keyset-paginated
**background backfill** that respects optimistic locking. Once no old rows remain, the old
decoder is deleted and a constraint forbids the old version.

### Rules

- **Naming and semantics**
  - The column MUST be named `data_version` (`SMALLINT NOT NULL`), with a default equal to the
    current format at the time the column is added.
  - `data_version` MUST NOT be confused with or reused as `version`. `version` is the
    optimistic-locking counter of [ADR database-007](007-optimistic-locking.md), which goes up on
    every update. `data_version` changes only when the row is converted to a new format. A
    table can have both.
  - When a single column evolves on its own schedule (for example a reference number), we MAY
    use a field-level discriminator such as `reference_format TEXT NOT NULL` with a `CHECK`
    listing the allowed values, instead of a row-wide `data_version`.
  - We MAY store `written_by_app_version TEXT` for diagnostics. Business logic MUST NOT
    branch on it.
- **Reading and writing**
  - Repositories MUST decode a row through a registry of per-version decoders that return the
    *current* domain model (upcasting). Domain code never sees old formats.
  - Every write MUST store the current format and set `data_version` to the current value.
  - An unknown (newer) `data_version` MUST fail with a typed error (`ErrUnsupportedDataVersion`),
    not be silently guessed.
- **Rollout (expand/contract)**
  - Step 1: deploy code that can *read* version N+1 but still writes N.
  - Step 2: once that deploy is complete everywhere, deploy code that writes N+1.
  - Step 3: run the backfill.
  - Step 4: when no old rows remain, remove the old decoder and add
    `CHECK (data_version >= N+1)`.
  - This keeps a rollback during step 2 safe, because the previous release can still read N+1.
- **Backfill**
  - It MUST use keyset pagination (`WHERE id > $last ORDER BY id LIMIT $batch`), never `OFFSET`.
  - Each row update MUST be conditional on the expected old format *and* on the optimistic-lock
    `version` it read (`WHERE id = $1 AND data_version = $2 AND version = $3`), and MUST
    increment `version`. A row changed concurrently is skipped and picked up by the next pass.
  - It MUST be idempotent and resumable, run in small batches with a pause between them, and
    report progress (remaining rows per version) as a metric.
  - Large backfills run as jobs on the Postgres queue ([ADR database-024](024-postgres-job-queue.md)).
- Each format change is recorded in the table's design record
  ([ADR database-009](009-database-design-record.md)): what each version means and when it was
  retired.

### Schema

```sql
CREATE TABLE products (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name          TEXT NOT NULL,
    price         NUMERIC(12,2) NOT NULL,
    attributes    JSONB NOT NULL DEFAULT '{}',   -- holds version-specific fields
    data_version  SMALLINT NOT NULL DEFAULT 1,   -- row format
    version       BIGINT   NOT NULL DEFAULT 1,   -- optimistic lock (database-007)
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Supports the backfill and the progress metric while old versions exist.
CREATE INDEX idx_products_data_version ON products (data_version) WHERE data_version < 3;

CREATE TABLE orders (
    id                BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    reference_number  TEXT NOT NULL,
    reference_format  TEXT NOT NULL DEFAULT 'v3_business'
        CHECK (reference_format IN ('v1_sha_date', 'v2_uuid', 'v3_business')),
    total             NUMERIC(12,2) NOT NULL,
    version           BIGINT NOT NULL DEFAULT 1,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (reference_number)
);
```

Example meaning of `products.data_version`:

| Version | Meaning |
|---|---|
| 1 | `price` is in USD; no currency stored |
| 2 | `attributes.currency` holds an ISO 4217 code |
| 3 | `attributes.locale` holds a BCP 47 tag for display formatting |

### Upcasting on read

```go
package product

import (
	"encoding/json"
	"errors"
	"fmt"
)

const CurrentDataVersion = 3

var ErrUnsupportedDataVersion = errors.New("unsupported data version")

// Product is the current in-memory model; domain code only sees this shape.
type Product struct {
	ID       int64
	Name     string
	Price    string // decimal as string to avoid float rounding
	Currency string
	Locale   string
	Version  int64 // optimistic lock
}

type row struct {
	ID          int64
	Name        string
	Price       string
	Attributes  []byte
	DataVersion int
	Version     int64
}

type attrs struct {
	Currency string `json:"currency,omitempty"`
	Locale   string `json:"locale,omitempty"`
}

func decode(r row) (Product, error) {
	var a attrs
	if len(r.Attributes) > 0 {
		if err := json.Unmarshal(r.Attributes, &a); err != nil {
			return Product{}, fmt.Errorf("decode product %d attributes: %w", r.ID, err)
		}
	}
	p := Product{ID: r.ID, Name: r.Name, Price: r.Price, Version: r.Version}

	switch r.DataVersion {
	case 1: // USD implied
		p.Currency, p.Locale = "USD", "en-US"
	case 2:
		p.Currency, p.Locale = a.Currency, "en-US"
	case 3:
		p.Currency, p.Locale = a.Currency, a.Locale
	default:
		return Product{}, fmt.Errorf("product %d data_version %d: %w",
			r.ID, r.DataVersion, ErrUnsupportedDataVersion)
	}
	return p, nil
}

// encode always produces the current format.
func encode(p Product) (attributes []byte, dataVersion int, err error) {
	b, err := json.Marshal(attrs{Currency: p.Currency, Locale: p.Locale})
	if err != nil {
		return nil, 0, fmt.Errorf("encode product %d: %w", p.ID, err)
	}
	return b, CurrentDataVersion, nil
}
```

For field-level discriminators the same idea applies: the reference generator writes only the
current format (`v3_business`, for example `BIZ-US-20261206-000042`), while the parser accepts
every format listed in the `CHECK`, chosen by `reference_format`, never by guessing from the
string shape.

### Background backfill

```go
func (m *Migrator) Backfill(ctx context.Context, from int) error {
	var lastID int64
	for {
		rows, err := m.repo.ListByDataVersion(ctx, from, lastID, m.batchSize)
		// SELECT ... FROM products WHERE data_version = $1 AND id > $2 ORDER BY id LIMIT $3
		if err != nil {
			return fmt.Errorf("list products v%d after %d: %w", from, lastID, err)
		}
		if len(rows) == 0 {
			return nil
		}
		for _, r := range rows {
			lastID = r.ID
			p, err := decode(r)
			if err != nil {
				return err
			}
			attributes, dv, err := encode(p)
			if err != nil {
				return err
			}
			// UPDATE products SET attributes = $1, data_version = $2,
			//        version = version + 1, updated_at = now()
			// WHERE id = $3 AND data_version = $4 AND version = $5
			if _, err := m.repo.Upgrade(ctx, r.ID, attributes, dv, from, r.Version); err != nil {
				return fmt.Errorf("upgrade product %d: %w", r.ID, err)
			}
			// 0 rows affected = concurrent change; the row is now current or will be retried.
		}
		if n, err := m.repo.CountByDataVersion(ctx, from); err == nil {
			m.metrics.remaining.WithLabelValues("products", strconv.Itoa(from)).Set(float64(n))
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(m.pause):
		}
	}
}
```

## Consequences

### Positive

- Format changes ship without a big-bang rewrite or downtime, and rolling deploys stay safe.
- Old rows are interpreted correctly because the row says what it is, not a guess from its shape.
- Domain code deals with one model; version handling is confined to the repository.
- The backfill can run safely alongside live traffic because of the conditional update.

### Negative / Trade-offs

- Decoders for every live version must be maintained and tested until the backfill finishes.
- Queries that filter on version-specific fields must account for old formats until cleanup.
- An extra column (and sometimes JSONB attributes) per evolving table.
- Discipline is needed to actually finish the backfill and delete the old code paths.

## Alternatives Considered

- **Big-bang migration in one transaction:** simple to reason about, but long locks and
  table rewrites on large tables, and an unsafe rollback during rolling deploys.
- **Branching on an `app_version` semver string:** couples data interpretation to release
  numbering and needs compatibility rules. Rejected; kept only as optional diagnostics.
- **Reusing the optimistic-lock `version` column:** it changes on every update, so it cannot
  describe a format. Rejected.
