# ADR golang-006: Repository Pattern

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-008](008-unit-of-work.md), [ADR golang-010](010-domain-layer.md), [ADR golang-024](024-concrete-dependencies.md), [ADR golang-018](018-errors-management.md), [ADR database-004](../database/004-dockertest.md)

## Context

When business logic calls `database/sql` directly, SQL, driver error codes and scanning code
leak into use cases; the logic cannot be tested without a database and swapping storage touches
everything. A repository encapsulates persistence for one aggregate behind domain-oriented
methods.

The original ADR had several inconsistencies we resolve here: it said "always use interfaces"
while [ADR golang-024](024-concrete-dependencies.md) says to prefer concrete dependencies; the
Postgres code referenced an undefined `User` type, compared errors with `==` and type
assertions, put `json:"created_at"` tags on the domain entity (contradicting `camelCase` API
fields and the mapper layer), used offset pagination (the canonical default is cursor), and
"compensated" a failed multi-repository write with a non-transactional delete.

## Decision

Each aggregate root has one repository that maps between domain entities and storage. The
repository is a **concrete struct** in the infrastructure package; the consuming application
service declares a **small interface** with only the methods it uses. Repositories return domain
entities and domain errors, never driver types.

Rules:

- One repository per aggregate root; no "god" repository and no generic `Repository[T]` with
  `map[string]any` filters.
- Methods are domain-oriented (`GetByEmail`, `ListActive`, `MarkInactive`) rather than generic
  CRUD with raw SQL parameters. Methods MUST NOT accept raw SQL or expose `*sql.DB`.
- All methods take `ctx context.Context` first and respect its deadline
  ([ADR golang-007](007-timeouts.md)).
- Driver errors are translated at the repository boundary with `errors.Is`/`errors.As`:
  `sql.ErrNoRows` → `domain.ErrUserNotFound`; unique violation (`23505`) →
  `domain.ErrUserAlreadyExists`; everything else is wrapped with `%w` and context
  ([ADR golang-018](018-errors-management.md)).
- Domain entities carry no `json`/`db` tags; mapping to API DTOs happens in the transport layer,
  mapping to rows inside the repository.
- List methods use keyset (cursor) pagination by default, matching the API envelope's
  `nextCursor`.
- Repositories hold a `*sql.DB` and resolve their executor per call with
  `uow.Executor(ctx, r.DB)`, which returns the active transaction from the context (if any) or the
  pool, so the same code runs inside or outside a transaction. Multi-repository atomic writes use
  the unit of work in [ADR golang-008](008-unit-of-work.md), never manual compensation.
- Timestamps come from an injected clock or the database (`now()`), not scattered `time.Now()`.
- Repositories are tested against a real database (dockertest/testcontainers). Application
  services may be unit-tested with an in-memory fake that satisfies the consumer interface; a
  shared contract test runs against both implementations to keep them honest.
- We use `pgx` (via `pgx/v5/stdlib` when `database/sql` is needed); `lib/pq` is in maintenance
  mode and is not used for new code.

### Domain side

```go
package user

var (
	ErrUserNotFound      = errors.New("user: not found")
	ErrUserAlreadyExists = errors.New("user: already exists")
)

type User struct {
	ID        string
	Email     string
	Name      string
	CreatedAt time.Time
	UpdatedAt time.Time
}

// Consumer-defined interface, declared next to the service that uses it.
type Repository interface {
	Create(ctx context.Context, u *User) error
	GetByID(ctx context.Context, id string) (*User, error)
	GetByEmail(ctx context.Context, email string) (*User, error)
}
```

### Infrastructure side

```go
package postgres

type UserRepository struct {
	DB *sql.DB
}

// conn returns the transaction from ctx (see ADR golang-008) or the pool.
func (r *UserRepository) conn(ctx context.Context) uow.DBTX { return uow.Executor(ctx, r.DB) }

func (r *UserRepository) Create(ctx context.Context, u *user.User) error {
	const q = `INSERT INTO users (id, email, name, created_at, updated_at)
	           VALUES ($1, $2, $3, now(), now())
	           RETURNING created_at, updated_at`
	err := r.conn(ctx).QueryRowContext(ctx, q, u.ID, u.Email, u.Name).Scan(&u.CreatedAt, &u.UpdatedAt)
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) && pgErr.Code == pgerrcode.UniqueViolation {
		return fmt.Errorf("%w: %s", user.ErrUserAlreadyExists, u.Email)
	}
	if err != nil {
		return fmt.Errorf("create user %s: %w", u.ID, err)
	}
	return nil
}

func (r *UserRepository) GetByID(ctx context.Context, id string) (*user.User, error) {
	const q = `SELECT id, email, name, created_at, updated_at FROM users WHERE id = $1`
	var u user.User
	err := r.conn(ctx).QueryRowContext(ctx, q, id).Scan(&u.ID, &u.Email, &u.Name, &u.CreatedAt, &u.UpdatedAt)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, fmt.Errorf("%w: id=%s", user.ErrUserNotFound, id)
	}
	if err != nil {
		return nil, fmt.Errorf("get user %s: %w", id, err)
	}
	return &u, nil
}

// ListActive uses keyset pagination: pass the last seen (created_at, id) as the cursor.
func (r *UserRepository) ListActive(ctx context.Context, after Cursor, limit int) ([]user.User, error) {
	const q = `SELECT id, email, name, created_at, updated_at FROM users
	           WHERE active AND (created_at, id) < ($1, $2)
	           ORDER BY created_at DESC, id DESC LIMIT $3`
	rows, err := r.conn(ctx).QueryContext(ctx, q, after.CreatedAt, after.ID, limit)
	if err != nil {
		return nil, fmt.Errorf("list active users: %w", err)
	}
	defer rows.Close()

	var out []user.User
	for rows.Next() {
		var u user.User
		if err := rows.Scan(&u.ID, &u.Email, &u.Name, &u.CreatedAt, &u.UpdatedAt); err != nil {
			return nil, fmt.Errorf("scan user: %w", err)
		}
		out = append(out, u)
	}
	return out, rows.Err()
}
```

### Interface segregation at the consumer

```go
// The signup service only needs these two methods.
type signupRepo interface {
	GetByEmail(ctx context.Context, email string) (*user.User, error)
	Create(ctx context.Context, u *user.User) error
}

type SignupService struct{ Users signupRepo }
```

### Contract test

```go
func testUserRepoContract(t *testing.T, repo user.Repository) {
	ctx := t.Context()
	u := &user.User{ID: "u1", Email: "a@example.com", Name: "A"}
	require.NoError(t, repo.Create(ctx, u))

	got, err := repo.GetByID(ctx, "u1")
	require.NoError(t, err)
	assert.Equal(t, u.Email, got.Email)

	err = repo.Create(ctx, &user.User{ID: "u2", Email: "a@example.com"})
	assert.ErrorIs(t, err, user.ErrUserAlreadyExists)

	_, err = repo.GetByID(ctx, "missing")
	assert.ErrorIs(t, err, user.ErrUserNotFound)
}

func TestPostgresUserRepo(t *testing.T) { testUserRepoContract(t, &postgres.UserRepository{DB: testDB(t)}) }
func TestMemoryUserRepo(t *testing.T)   { testUserRepoContract(t, memory.NewUserRepository()) }
```

## Consequences

### Positive
- Business logic is free of SQL and driver details and can be unit-tested with fakes.
- Domain errors give callers stable, `errors.Is`-checkable outcomes.
- Concrete repositories keep navigation and IDE support simple; interfaces stay small and
  consumer-owned.
- Context-resolved executors enable transactions without duplicating repository code.

### Negative / Trade-offs
- Extra layer and mapping code compared with calling SQL from services.
- In-memory fakes can drift from real behavior; the contract test mitigates this.
- Simple CRUD-only services may not need the pattern; we still apply it for consistency once a
  service has business logic.

## Alternatives Considered
- **Generic repository (`Repository[T]`)** — reduces boilerplate but pushes untyped filters and
  table-name reflection into every call. Rejected.
- **ORM active record** — couples entities to persistence; see
  [ADR database-001](../database/001-database-orm.md).
- **Provider-side interfaces for every repository** — Go idiom is to define interfaces where they
  are consumed ([ADR golang-024](024-concrete-dependencies.md)).

## References
- Martin Fowler, *Patterns of Enterprise Application Architecture* — Repository
- [Go Code Review Comments — Interfaces](https://go.dev/wiki/CodeReviewComments#interfaces)
