# ADR golang-067: TestMain for Integration Test Infrastructure

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-093](093-test-suite.md), [ADR golang-072](072-dependency-injection.md), [ADR database-006](../database/006-migrations.md) (migrations), [ADR database-004](../database/004-dockertest.md)

## Context

Integration tests need real dependencies such as PostgreSQL and Redis. Starting a container
per test is slow. Sharing one database without isolation makes tests flaky. The original ADR
used `TestMain` with testcontainers and `go-txdb`, but it had several problems:

- It used the deprecated `postgres.RunContainer`.
- `GetDB` took `*testing.T` but was called from benchmarks with `*testing.B`.
- It created the schema with inline `CREATE TABLE` statements instead of the project's
  migrations.
- Its infrastructure options called `log.Fatalf` from inside option functions.
- It repeated near-identical repository, service and handler tests.

## Decision

Each package with integration tests starts its shared containers **once in `TestMain`**,
applies the **real migration files**, and gives each test an **isolated transaction**
via `go-txdb`. All of this lives in a small shared `testinfra` package.

Rules:

- `TestMain` MUST start shared infrastructure once per package, run `m.Run()`, then tear down.
  Since Go 1.15, `TestMain` may simply return. We still call `os.Exit(code)` explicitly when
  cleanup runs after `m.Run()`, so that deferred work doesn't mask the exit code.
- Schema setup MUST apply the project's versioned SQL migrations (the same files the
  production migration step uses, ADR database-006). Inline DDL in tests is not allowed.
- Each test MUST get isolated state, by default a `txdb` connection rolled back on
  `t.Cleanup`. Tests that need real commits (e.g. testing transactions or `SKIP LOCKED`
  workers) use a dedicated schema or database and truncate it in cleanup.
- Helpers accept `testing.TB` so tests and benchmarks can share them, and they call
  `t.Helper()`.
- Setup failures MUST fail fast: `TestMain` exits non-zero with a clear message. Helpers call
  `t.Fatal`, never `panic` or `log.Fatal`.
- Integration tests are guarded with `testing.Short()` (skipped with `-short`) or a build tag,
  so unit test runs stay fast.
- Container images use pinned versions that match production (`postgres:16.4`, not `latest`).

```go
package testinfra

import (
	"context"
	"crypto/rand"
	"database/sql"
	"errors"
	"fmt"
	"testing"
	"time"

	txdb "github.com/DATA-DOG/go-txdb"
	"github.com/golang-migrate/migrate/v4"
	_ "github.com/golang-migrate/migrate/v4/database/postgres"
	_ "github.com/golang-migrate/migrate/v4/source/file"
	_ "github.com/jackc/pgx/v5/stdlib"
	"github.com/testcontainers/testcontainers-go"
	"github.com/testcontainers/testcontainers-go/modules/postgres"
	tcredis "github.com/testcontainers/testcontainers-go/modules/redis"
	"github.com/testcontainers/testcontainers-go/wait"
)

type Infra struct {
	PostgresDSN string
	RedisURL    string
	terminate   []func(context.Context) error
}

type Options struct {
	PostgresImage  string // e.g. "postgres:16.4"
	RedisImage     string // e.g. "redis:7.4"; empty = no Redis
	MigrationsPath string // e.g. "file://../../migrations"
}

func Start(ctx context.Context, opts Options) (*Infra, error) {
	inf := &Infra{}

	pg, err := postgres.Run(ctx, opts.PostgresImage,
		postgres.WithDatabase("test"),
		postgres.WithUsername("test"),
		postgres.WithPassword("test"),
		testcontainers.WithWaitStrategy(wait.ForLog("database system is ready to accept connections").
			WithOccurrence(2).WithStartupTimeout(2*time.Minute)),
	)
	if err != nil {
		return nil, fmt.Errorf("starting postgres: %w", err)
	}
	inf.terminate = append(inf.terminate, func(ctx context.Context) error { return pg.Terminate(ctx) })

	if inf.PostgresDSN, err = pg.ConnectionString(ctx, "sslmode=disable"); err != nil {
		return nil, inf.cleanupWith(ctx, err)
	}

	m, err := migrate.New(opts.MigrationsPath, inf.PostgresDSN)
	if err != nil {
		return nil, inf.cleanupWith(ctx, fmt.Errorf("loading migrations: %w", err))
	}
	if err := m.Up(); err != nil && !errors.Is(err, migrate.ErrNoChange) {
		return nil, inf.cleanupWith(ctx, fmt.Errorf("applying migrations: %w", err))
	}

	txdb.Register("txdb", "pgx", inf.PostgresDSN)

	if opts.RedisImage != "" {
		rc, err := tcredis.Run(ctx, opts.RedisImage)
		if err != nil {
			return nil, inf.cleanupWith(ctx, fmt.Errorf("starting redis: %w", err))
		}
		inf.terminate = append(inf.terminate, func(ctx context.Context) error { return rc.Terminate(ctx) })
		if inf.RedisURL, err = rc.ConnectionString(ctx); err != nil {
			return nil, inf.cleanupWith(ctx, err)
		}
	}
	return inf, nil
}

func (inf *Infra) Close(ctx context.Context) error {
	var errs []error
	for i := len(inf.terminate) - 1; i >= 0; i-- {
		errs = append(errs, inf.terminate[i](ctx))
	}
	return errors.Join(errs...)
}

func (inf *Infra) cleanupWith(ctx context.Context, err error) error {
	return errors.Join(err, inf.Close(ctx))
}

// TxDB returns a connection whose work is rolled back when the test ends.
func TxDB(tb testing.TB) *sql.DB {
	tb.Helper()
	db, err := sql.Open("txdb", tb.Name()+"-"+rand.Text())
	if err != nil {
		tb.Fatalf("opening txdb: %v", err)
	}
	tb.Cleanup(func() { _ = db.Close() })
	return db
}
```

(`rand.Text` is from `crypto/rand`, Go 1.24+. Any unique string works.)

```go
package repository_test

var infra *testinfra.Infra

func TestMain(m *testing.M) {
	flag.Parse()
	if testing.Short() {
		os.Exit(m.Run())
	}

	ctx := context.Background()
	var err error
	infra, err = testinfra.Start(ctx, testinfra.Options{
		PostgresImage:  "postgres:16.4",
		RedisImage:     "redis:7.4",
		MigrationsPath: "file://../../migrations",
	})
	if err != nil {
		fmt.Fprintln(os.Stderr, "test infra:", err)
		os.Exit(1)
	}

	code := m.Run()
	if err := infra.Close(ctx); err != nil {
		fmt.Fprintln(os.Stderr, "test infra cleanup:", err)
	}
	os.Exit(code)
}

func TestUserRepository_Create(t *testing.T) {
	if testing.Short() {
		t.Skip("integration test")
	}
	repo := &repository.UserRepository{DB: testinfra.TxDB(t)}

	id, err := repo.Create(t.Context(), &repository.User{Name: "Alice", Email: "alice@example.com"})
	if err != nil {
		t.Fatalf("Create: %v", err)
	}
	got, err := repo.GetByID(t.Context(), id)
	if err != nil {
		t.Fatalf("GetByID: %v", err)
	}
	if got.Email != "alice@example.com" {
		t.Errorf("email: want alice@example.com, got %q", got.Email)
	}
}
```

Service and handler integration tests use the same `TxDB(t)` connection and build the real
dependency graph on top of it. Benchmarks use `TxDB(b)`, or a committed database when they
measure write throughput.

## Consequences

### Positive
- Containers start once per package. Each test is isolated and needs no manual cleanup.
- Tests exercise the real schema produced by the real migrations.
- The same helpers serve tests and benchmarks.

### Negative / Trade-offs
- Docker is required to run integration tests locally and in CI.
- `go test ./...` runs packages in parallel, each with its own containers. Use
  `-p` to bound resource usage, or a single shared instance via env var in CI.
- `txdb` hides commit semantics. Code that depends on commits, savepoints or concurrent
  sessions needs a non-transactional database.

## Alternatives Considered
- **Container per test:** maximal isolation, but too slow.
- **Truncate tables between tests:** works when real commits are needed, but tests can't run
  in parallel and it's slower. Kept as the fallback.
- **In-memory fakes or SQLite:** fast, but they diverge from PostgreSQL behavior.

## References
- [testcontainers-go](https://golang.testcontainers.org/)
- [go-txdb](https://github.com/DATA-DOG/go-txdb)
- [`testing.M`](https://pkg.go.dev/testing#hdr-Main)
