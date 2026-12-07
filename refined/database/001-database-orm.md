# ADR database-001: Database Access with Bun and Raw SQL

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-002](../database/002-migration-files.md), [ADR database-004](../database/004-dockertest.md), [ADR database-007](../database/007-optimistic-locking.md), [ADR golang-006](../golang/006-use-repository.md), [ADR golang-008](../golang/008-use-unit-of-work.md), [ADR golang-040](../golang/040-mapper-layer.md), [ADR golang-018](../golang/018-errors-management.md)

## Context

Our Go services talk to PostgreSQL. The options range from raw `database/sql` (full control, lots of
scanning boilerplate), query builders (sqlx, squirrel), lightweight ORMs (Bun, Ent) to full ORMs
(GORM). The choice affects maintainability, performance, debuggability and how we test.

Forces:

- Most queries are simple CRUD where hand-written scanning code is pure overhead.
- A minority of queries (reporting, CTEs, window functions, locking hints) are clearer in plain SQL.
- The schema is owned by versioned SQL migrations ([ADR database-006](../database/006-migration.md)),
  not by the ORM.
- We want the generated SQL to be visible and predictable.

## Decision

We use **Bun** (`github.com/uptrace/bun` with `pgdialect`/`pgdriver`) as the default data-access
library for PostgreSQL, and **raw SQL through `db.NewRaw`** for complex or performance-critical
queries. All database access lives behind repositories ([ADR golang-006](../golang/006-use-repository.md)).

Rules:

- Repositories **MUST** be the only code that imports `bun`. Use cases depend on repository interfaces.
- The schema **MUST** be created and changed only by migration files
  ([ADR database-002](../database/002-migration-files.md)). Bun's `NewCreateTable`/auto-migration
  **MUST NOT** be used in application or test code.
- Persistence models carry `bun` tags only. They **MUST NOT** carry `json` tags or be returned from
  HTTP handlers; map them to domain types and response DTOs ([ADR golang-040](../golang/040-mapper-layer.md)),
  whose JSON fields are `camelCase` ([ADR backend-001](../backend/001-use-camel-case-for-rest-response.md)).
- Repositories **MUST** translate `sql.ErrNoRows` into a domain sentinel (e.g. `ErrUserNotFound`)
  and wrap other errors with `%w` ([ADR golang-018](../golang/018-errors-management.md)).
- Money **MUST NOT** be stored in `float64`; use `NUMERIC` mapped to an integer minor unit (cents)
  or a decimal type.
- User-controlled sort fields **MUST** be whitelisted; never interpolate them into `ORDER BY`.
- List endpoints **SHOULD** use keyset (cursor) pagination, matching the API envelope
  ([ADR backend-025](../backend/025-json-response.md)); `OFFSET` only for small admin lists.
- Multi-statement writes **MUST** run in one transaction (`db.RunInTx`), passed down via the unit
  of work ([ADR golang-008](../golang/008-use-unit-of-work.md)).
- Every query takes a `context.Context` carrying a deadline ([ADR golang-007](../golang/007-use-timeout.md)).
- Query logging uses a Bun query hook that writes through `log/slog`; enabled at debug level only.

### Connection setup

```go
package database

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/uptrace/bun"
	"github.com/uptrace/bun/dialect/pgdialect"
	"github.com/uptrace/bun/driver/pgdriver"
)

type Config struct {
	DSN             string
	MaxOpenConns    int
	MaxIdleConns    int
	ConnMaxLifetime time.Duration
}

func Open(ctx context.Context, cfg Config) (*bun.DB, error) {
	sqldb := sql.OpenDB(pgdriver.NewConnector(pgdriver.WithDSN(cfg.DSN)))
	sqldb.SetMaxOpenConns(cfg.MaxOpenConns)
	sqldb.SetMaxIdleConns(cfg.MaxIdleConns)
	sqldb.SetConnMaxLifetime(cfg.ConnMaxLifetime)

	db := bun.NewDB(sqldb, pgdialect.New())

	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	if err := db.PingContext(ctx); err != nil {
		return nil, fmt.Errorf("ping database: %w", err)
	}
	return db, nil
}
```

### Model and repository

```go
package postgres

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/uptrace/bun"

	"example.com/app/internal/user"
)

type userRow struct {
	bun.BaseModel `bun:"table:users,alias:u"`

	ID        uuid.UUID `bun:"id,pk,type:uuid"`
	Email     string    `bun:"email,notnull"`
	Username  string    `bun:"username,notnull"`
	IsActive  bool      `bun:"is_active,notnull"`
	CreatedAt time.Time `bun:"created_at,nullzero,notnull,default:current_timestamp"`
	UpdatedAt time.Time `bun:"updated_at,nullzero,notnull,default:current_timestamp"`
}

type UserRepository struct{ db bun.IDB } // *bun.DB or bun.Tx

func NewUserRepository(db bun.IDB) *UserRepository { return &UserRepository{db: db} }

func (r *UserRepository) GetByID(ctx context.Context, id uuid.UUID) (*user.User, error) {
	var row userRow
	err := r.db.NewSelect().Model(&row).Where("u.id = ?", id).Scan(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, user.ErrUserNotFound
	}
	if err != nil {
		return nil, fmt.Errorf("get user %s: %w", id, err)
	}
	return toDomain(row), nil
}

// ListActive uses keyset pagination on (created_at, id).
func (r *UserRepository) ListActive(ctx context.Context, after user.Cursor, limit int) ([]*user.User, error) {
	var rows []userRow
	q := r.db.NewSelect().Model(&rows).
		Where("u.is_active").
		OrderExpr("u.created_at DESC, u.id DESC").
		Limit(limit)
	if !after.IsZero() {
		q = q.Where("(u.created_at, u.id) < (?, ?)", after.CreatedAt, after.ID)
	}
	if err := q.Scan(ctx); err != nil {
		return nil, fmt.Errorf("list active users: %w", err)
	}
	return toDomainList(rows), nil
}
```

### Raw SQL for complex queries

```go
type OrderTrend struct {
	Day         time.Time `bun:"day"`
	OrderCount  int       `bun:"order_count"`
	TotalCents  int64     `bun:"total_cents"`
}

func (r *ReportRepository) OrderTrends(ctx context.Context, from, to time.Time) ([]OrderTrend, error) {
	var trends []OrderTrend
	err := r.db.NewRaw(`
		SELECT date_trunc('day', created_at) AS day,
		       count(*)                      AS order_count,
		       sum(total_cents)              AS total_cents
		FROM orders
		WHERE created_at >= ? AND created_at < ?
		GROUP BY 1
		ORDER BY 1`, from, to).Scan(ctx, &trends)
	if err != nil {
		return nil, fmt.Errorf("order trends: %w", err)
	}
	return trends, nil
}
```

### Transactions

```go
func (s *Service) CreateUserWithProfile(ctx context.Context, in CreateUserInput) (*user.User, error) {
	var created *user.User
	err := s.db.RunInTx(ctx, nil, func(ctx context.Context, tx bun.Tx) error {
		users := postgres.NewUserRepository(tx)
		profiles := postgres.NewProfileRepository(tx)

		u, err := users.Create(ctx, in.User)
		if err != nil {
			return fmt.Errorf("create user: %w", err)
		}
		if err := profiles.Create(ctx, u.ID, in.Profile); err != nil {
			return fmt.Errorf("create profile: %w", err)
		}
		created = u
		return nil
	})
	return created, err
}
```

### When to use what

| Situation | Approach |
|---|---|
| CRUD, simple filters, relations (`Relation("Profile")`) | Bun query builder |
| CTEs, window functions, reporting, `FOR UPDATE SKIP LOCKED`, upserts with complex conflict logic | `db.NewRaw` with placeholders |
| Bulk load of large data sets | `COPY` via `pgx`/`pgdriver` in a dedicated repository method |

## Consequences

### Positive

- Little boilerplate for CRUD while keeping SQL visible and close to what runs.
- Raw SQL is a first-class escape hatch; no fighting the ORM for complex queries.
- Schema stays in reviewed SQL migrations; the ORM never mutates it.
- Repositories built on `bun.IDB` work with both `*bun.DB` and `bun.Tx`, so transactions compose.

### Negative / Trade-offs

- Team must learn Bun's API and tag syntax.
- Bun model tags and migration SQL can drift; integration tests against a real database
  ([ADR database-004](../database/004-dockertest.md)) are required to catch it.
- An extra mapping step between rows, domain types and DTOs.

## Alternatives Considered

- **GORM** — feature-rich but heavy implicit behavior, harder to debug, encourages auto-migration.
- **Raw `database/sql` only** — maximum control, but repetitive scanning code for every CRUD query.
- **sqlc** — type-safe generated code from SQL; a good fit for SQL-first teams and acceptable for
  new services that prefer it, but not our default because dynamic filters are awkward.
- **Ent** — strong typing via code generation, but owns the schema, conflicting with SQL migrations.
