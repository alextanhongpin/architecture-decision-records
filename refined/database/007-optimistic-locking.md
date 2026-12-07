# ADR database-007: Optimistic Locking

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-008](../database/008-pessimistic-locking.md), [ADR golang-017](../golang/017-use-locking.md), [ADR golang-009](../golang/009-use-distributed-lock.md), [ADR database-010](../database/010-state-machine.md), [ADR golang-018](../golang/018-errors-management.md)

## Context

Concurrent read-modify-write cycles lose updates: two clients read version A, both modify it,
the second write silently overwrites the first. We need a concurrency-control strategy that does
not hold database locks while a user edits a form or while a service calls other services.

Terminology used in all our locking ADRs:

- **Optimistic locking** (this ADR): no lock is held; a write succeeds only if the row is still at
  the version that was read. Conflicts are detected at write time.
- **Pessimistic locking** ([ADR database-008](../database/008-pessimistic-locking.md)): a lock is
  acquired before reading, so conflicting writers wait or fail fast.
- **Distributed lock** ([ADR golang-009](../golang/009-use-distributed-lock.md),
  [ADR golang-017](../golang/017-use-locking.md)): mutual exclusion across processes for work that is
  not a single database row update.

The original ADR had two defects: the version was incremented by both a trigger and the `UPDATE`
statement, and the HTTP handler re-read the row and retried automatically, which overwrote the
client's stale data — the exact lost update optimistic locking exists to prevent.

## Decision

We use **version-column optimistic locking** as the default for updates to individual aggregates.
The `version` column is incremented **only by the `UPDATE` statement** (no trigger), and the update
is conditional on the version that was read.

Rules:

- Tables updated concurrently **MUST** have `version bigint NOT NULL DEFAULT 1`.
- Updates **MUST** be `UPDATE ... SET ..., version = version + 1 WHERE id = $id AND version = $expected`.
  Zero affected rows means a conflict (or a missing row; disambiguate with a cheap existence check).
- Conflicts are reported as the sentinel `ErrVersionConflict`, checked with `errors.Is`, and mapped
  at the transport layer only, with error code `VERSION_CONFLICT` in the standard error envelope
  ([ADR backend-025](../backend/025-json-response.md)): **HTTP 412** when the version came from
  `If-Match`, **HTTP 409** when it came in the request body or the server ran out of retries.
- **When the expected version comes from a client** (form edit, `If-Match`), the server **MUST NOT**
  retry; it returns 409 and the client re-reads and re-applies the user's change.
- **When the whole read-modify-write happens on the server** (e.g. applying a command), the
  operation **MAY** retry: re-read, re-apply the command, re-attempt, at most 3 times with jittered
  backoff, honoring the context deadline.
- HTTP APIs expose the version as an `ETag` (`W/"<version>"`) and accept `If-Match` on `PUT`/`PATCH`;
  a missing `If-Match` on a protected resource returns `428 Precondition Required`.
- Timestamp columns (`updated_at`) **MUST NOT** be used as the version: clock resolution and skew
  make equality checks unreliable.
- For simple counters, prefer an atomic statement (`SET stock = stock - $1 WHERE id = $2 AND stock >= $1`)
  over read-modify-write; no version check is needed.

### Schema

```sql
CREATE TABLE products (
    id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name           text NOT NULL,
    price_cents    bigint NOT NULL CHECK (price_cents >= 0),
    stock_quantity integer NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0),
    version        bigint NOT NULL DEFAULT 1,
    created_at     timestamptz NOT NULL DEFAULT now(),
    updated_at     timestamptz NOT NULL DEFAULT now()
);
-- No extra index is needed: the primary key lookup already finds the row.
```

### Repository

```go
package product

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

var (
	ErrNotFound        = errors.New("product not found")
	ErrVersionConflict = errors.New("product was modified concurrently")
)

type Product struct {
	ID            int64
	Name          string
	PriceCents    int64
	StockQuantity int
	Version       int64
}

type Repository struct{ db *sql.DB }

// Update writes p if, and only if, the stored version still equals p.Version.
func (r *Repository) Update(ctx context.Context, p *Product) error {
	err := r.db.QueryRowContext(ctx, `
		UPDATE products
		SET name = $1, price_cents = $2, stock_quantity = $3,
		    version = version + 1, updated_at = now()
		WHERE id = $4 AND version = $5
		RETURNING version`,
		p.Name, p.PriceCents, p.StockQuantity, p.ID, p.Version,
	).Scan(&p.Version)
	if errors.Is(err, sql.ErrNoRows) {
		var exists bool
		if err := r.db.QueryRowContext(ctx,
			`SELECT EXISTS (SELECT 1 FROM products WHERE id = $1)`, p.ID).Scan(&exists); err != nil {
			return fmt.Errorf("check product %d: %w", p.ID, err)
		}
		if !exists {
			return ErrNotFound
		}
		return ErrVersionConflict
	}
	if err != nil {
		return fmt.Errorf("update product %d: %w", p.ID, err)
	}
	return nil
}
```

### Server-side retry (commands only)

```go
// Apply re-reads and re-applies fn on conflict. Use only when no client-supplied
// version is involved.
func (s *Service) Apply(ctx context.Context, id int64, fn func(*Product) error) (*Product, error) {
	const maxAttempts = 3
	for attempt := 1; ; attempt++ {
		p, err := s.repo.Get(ctx, id)
		if err != nil {
			return nil, err
		}
		if err := fn(p); err != nil {
			return nil, err // business rule failure: do not retry
		}
		err = s.repo.Update(ctx, p)
		if err == nil {
			return p, nil
		}
		if !errors.Is(err, ErrVersionConflict) || attempt == maxAttempts {
			return nil, fmt.Errorf("apply to product %d (attempt %d): %w", id, attempt, err)
		}
		backoff := time.Duration(attempt*attempt) * 10 * time.Millisecond
		backoff += time.Duration(rand.Int64N(int64(backoff)))
		select {
		case <-ctx.Done():
			return nil, ctx.Err()
		case <-time.After(backoff):
		}
	}
}
```

### HTTP mapping

```go
func (h *Handler) UpdateProduct(w http.ResponseWriter, r *http.Request) {
	expected, ok := parseIfMatch(r.Header.Get("If-Match")) // W/"7" -> 7
	if !ok {
		h.writeError(w, r, http.StatusPreconditionRequired, "PRECONDITION_REQUIRED", "If-Match header is required")
		return
	}
	in, err := decodeProductInput(r)
	if err != nil {
		h.writeError(w, r, http.StatusBadRequest, "VALIDATION_FAILED", err.Error())
		return
	}
	p := in.toProduct(r.PathValue("id"), expected)

	switch err := h.repo.Update(r.Context(), p); {
	case errors.Is(err, product.ErrNotFound):
		h.writeError(w, r, http.StatusNotFound, "NOT_FOUND", "product not found")
	case errors.Is(err, product.ErrVersionConflict):
		h.writeError(w, r, http.StatusPreconditionFailed, "VERSION_CONFLICT", "product was modified; reload and retry")
	case err != nil:
		h.writeInternalError(w, r, err) // logs once, returns INTERNAL_ERROR
	default:
		w.Header().Set("ETag", fmt.Sprintf(`W/"%d"`, p.Version))
		h.writeData(w, r, http.StatusOK, toProductResponse(p))
	}
}
```

### Optimistic vs. pessimistic: when to use which

| Situation | Use |
|---|---|
| User edits a resource over seconds/minutes (forms, admin UIs, `PUT`/`PATCH`) | Optimistic (this ADR) |
| Low to moderate contention, read-heavy aggregates | Optimistic |
| Short server-side transaction on a hot row, conflicts frequent (balances, inventory reservation) | Pessimistic `SELECT ... FOR UPDATE` ([ADR database-008](../database/008-pessimistic-locking.md)) |
| Single-column arithmetic | Atomic conditional `UPDATE`, no lock or version |
| Work queue claiming | `FOR UPDATE SKIP LOCKED` ([ADR database-024](../database/024-postgres-job-queue.md)) |
| Mutual exclusion around non-database work across instances | Distributed lock ([ADR golang-009](../golang/009-use-distributed-lock.md)) |

### Testing

Integration tests ([ADR database-004](../database/004-dockertest.md)) **MUST** cover: concurrent
updates with the same version (exactly one succeeds, the other gets `ErrVersionConflict`), stale
version from a client (409/412, no retry), and server-side retry convergence. We expose a
`db_optimistic_conflicts_total{table}` counter; a sustained high rate means the table should move
to pessimistic locking or a different design.

## Consequences

### Positive

- No database locks held across user think-time or network calls; high concurrency.
- Lost updates become explicit, testable conflicts.
- Maps naturally onto HTTP conditional requests (ETag / If-Match).

### Negative / Trade-offs

- Clients must handle 409/412 by reloading and re-applying.
- Under heavy contention retries waste work; such tables should use pessimistic locking.
- Every writer (including scripts) must respect the version column.

## Alternatives Considered

- **Trigger-maintained version** — rejected: double increments when combined with the `UPDATE`,
  and invisible to the code that relies on it.
- **Timestamp-based versioning** — rejected (precision and clock skew).
- **Automatic three-way merge on conflict** — rejected as a default; field-level merge rules are
  domain specific and belong in the specific use case, not in a generic locker.
