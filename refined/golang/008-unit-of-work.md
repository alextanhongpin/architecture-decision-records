# ADR golang-008: Unit of Work

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-006](006-repository-pattern.md), [ADR golang-022](022-outbox-pattern.md), [ADR database-004](../database/004-dockertest.md)

## Context

Repositories ([ADR golang-006](006-repository-pattern.md)) each own one aggregate, but many use
cases must change several aggregates atomically: create a user and its audit record, place an
order and reserve inventory, write a row and its outbox event. Passing `*sql.Tx` through every
signature leaks persistence into services; letting each repository start its own transaction
breaks atomicity.

Reference implementation: <https://github.com/alextanhongpin/uow>.

The original ADR used a string context key, offered manual `Begin/Commit/Rollback` on a context
(easy to leak an open transaction), tested against in-memory SQLite (diverges from Postgres
semantics) and included an in-memory "undo log" unit of work that did not provide atomicity.

## Decision

The application service defines the transaction boundary with a single callback API,
`uow.Do(ctx, fn)`. The active transaction travels in `context.Context`; repositories ask the unit
of work for the current executor and transparently run inside the transaction when one exists.

Rules:

- Transaction boundaries MUST live in the application service layer, never in repositories or
  handlers.
- The only public API is `Do(ctx, func(ctx context.Context) error) error`: begin, run, commit on
  `nil`, roll back on error or panic (re-panicking after rollback). There is no public manual
  `Begin/Commit` on contexts.
- Nested `Do` calls join the outer transaction (no new transaction, no commit). If a nested
  step needs partial rollback, it MUST use an explicit savepoint helper.
- The context key is an unexported struct type.
- Repositories obtain their executor with `uow.Executor(ctx, db)`; they never call `Begin`.
- Inside `Do`, code MUST NOT perform non-transactional side effects (HTTP calls, publishing
  messages, sending emails). Events are written to the outbox in the same transaction
  ([ADR golang-022](022-outbox-pattern.md)).
- Transactions stay short; the callback respects `ctx` deadlines ([ADR golang-007](007-timeouts.md)).
- Isolation level defaults to the database default (Read Committed on Postgres); a use case that
  needs more passes `sql.TxOptions` via `DoWithOptions` and handles serialization failures with
  retry ([ADR golang-027](027-retry-mechanism.md)).
- Tests run against a real Postgres via dockertest/testcontainers, not SQLite.

### Implementation

```go
package uow

type txKey struct{}

// DBTX is satisfied by *sql.DB and *sql.Tx.
type DBTX interface {
	ExecContext(ctx context.Context, q string, args ...any) (sql.Result, error)
	QueryContext(ctx context.Context, q string, args ...any) (*sql.Rows, error)
	QueryRowContext(ctx context.Context, q string, args ...any) *sql.Row
}

type UnitOfWork struct{ DB *sql.DB }

func (u *UnitOfWork) Do(ctx context.Context, fn func(ctx context.Context) error) error {
	return u.DoWithOptions(ctx, nil, fn)
}

func (u *UnitOfWork) DoWithOptions(ctx context.Context, opts *sql.TxOptions, fn func(ctx context.Context) error) (err error) {
	if _, ok := ctx.Value(txKey{}).(*sql.Tx); ok {
		return fn(ctx) // join the outer transaction
	}

	tx, err := u.DB.BeginTx(ctx, opts)
	if err != nil {
		return fmt.Errorf("uow: begin: %w", err)
	}
	defer func() {
		if p := recover(); p != nil {
			_ = tx.Rollback()
			panic(p)
		}
		if err != nil {
			if rbErr := tx.Rollback(); rbErr != nil {
				err = errors.Join(err, fmt.Errorf("uow: rollback: %w", rbErr))
			}
		}
	}()

	if err = fn(context.WithValue(ctx, txKey{}, tx)); err != nil {
		return err
	}
	if err = tx.Commit(); err != nil {
		return fmt.Errorf("uow: commit: %w", err)
	}
	return nil
}

// Executor returns the transaction in ctx, or db when there is none.
func Executor(ctx context.Context, db *sql.DB) DBTX {
	if tx, ok := ctx.Value(txKey{}).(*sql.Tx); ok {
		return tx
	}
	return db
}
```

### Repository

```go
type AuditRepository struct{ DB *sql.DB }

func (r *AuditRepository) Create(ctx context.Context, a *audit.Log) error {
	_, err := uow.Executor(ctx, r.DB).ExecContext(ctx,
		`INSERT INTO audit_logs (id, action, user_id, metadata, created_at) VALUES ($1, $2, $3, $4, now())`,
		a.ID, a.Action, a.UserID, a.Metadata)
	if err != nil {
		return fmt.Errorf("create audit log: %w", err)
	}
	return nil
}
```

### Application service

```go
type UserService struct {
	UoW    interface{ Do(context.Context, func(context.Context) error) error }
	Users  userRepo
	Audits auditRepo
	Outbox outboxWriter
}

func (s *UserService) CreateUser(ctx context.Context, req CreateUserRequest) (*user.User, error) {
	u := &user.User{ID: uuid.NewString(), Email: req.Email, Name: req.Name}

	err := s.UoW.Do(ctx, func(ctx context.Context) error {
		if err := s.Users.Create(ctx, u); err != nil {
			return err
		}
		if err := s.Audits.Create(ctx, &audit.Log{ID: uuid.NewString(), Action: "user_created", UserID: u.ID}); err != nil {
			return err
		}
		return s.Outbox.Add(ctx, events.UserCreated{UserID: u.ID}) // same transaction
	})
	if err != nil {
		return nil, fmt.Errorf("create user: %w", err)
	}
	return u, nil
}
```

For unit tests of the service, a fake unit of work simply calls `fn(ctx)`.

### Testing

```go
func TestCreateUser_RollsBackOnAuditFailure(t *testing.T) {
	db := testPostgres(t) // dockertest/testcontainers, migrations applied
	svc := &UserService{
		UoW:    &uow.UnitOfWork{DB: db},
		Users:  &postgres.UserRepository{DB: db},
		Audits: failingAuditRepo{err: errors.New("boom")},
		Outbox: &postgres.Outbox{DB: db},
	}

	_, err := svc.CreateUser(t.Context(), CreateUserRequest{Email: "a@example.com", Name: "A"})
	require.Error(t, err)

	var n int
	require.NoError(t, db.QueryRow(`SELECT count(*) FROM users WHERE email = 'a@example.com'`).Scan(&n))
	assert.Zero(t, n, "user insert must be rolled back")
}
```

## Consequences

### Positive
- Services express atomic use cases without knowing about `*sql.Tx`.
- Repositories work identically inside and outside transactions.
- Rollback on error and panic is centralized and always correct.
- Composes naturally with the transactional outbox.

### Negative / Trade-offs
- The transaction is implicit in the context; forgetting to pass the callback's `ctx` silently
  runs a query outside the transaction. Code review and tests guard against this.
- Joining outer transactions means a nested step cannot commit independently.
- Only works for a single database; cross-service consistency needs sagas
  ([ADR golang-016](016-saga.md)).

## Alternatives Considered
- **Pass `*sql.Tx` explicitly** — explicit but leaks into every layer and duplicates repository
  methods (`CreateWithTx`).
- **Manual `Begin/Commit` on context** — flexible but error-prone (leaked transactions). Removed.
- **In-memory undo log** — not atomic and not durable. Rejected.

## References
- Martin Fowler, *Patterns of Enterprise Application Architecture* — Unit of Work
- <https://github.com/alextanhongpin/uow>
