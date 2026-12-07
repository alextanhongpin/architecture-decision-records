# ADR database-004: Database Integration Testing with Docker

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-003](../test/003-test-repository.md), [ADR golang-067](../golang/067-test-main.md), [ADR test-001](../test/001-use-test-snapshot.md), [ADR database-002](../database/002-migration-files.md), [ADR database-006](../database/006-migration.md)

## Context

Repository code is only correct if its SQL runs against the real database engine with the real
schema. The alternatives each give weaker guarantees:

| Approach | Problem |
|---|---|
| Mocking the driver (sqlmock) | Verifies the string we sent, not that it works |
| SQLite in place of PostgreSQL | Different dialect, types, locking and constraint behavior |
| Shared local database | State leaks between runs and developers; "works on my machine" |
| Embedded PostgreSQL | Version drift from production, platform-specific binaries |

Docker gives us the production engine and version in an isolated, disposable instance. Starting a
container per test is too slow, so we need a lifecycle that is both isolated and fast.

## Decision

Repository-layer tests run against a **real PostgreSQL (and, where used, Redis) in Docker**,
started **once per test package in `TestMain`** with `ory/dockertest` or `testcontainers-go`
(both accepted; use one per repository). The schema is created by applying the **real migration
files**; each test gets an isolated database cloned from a migrated **template database**.

Rules:

- Only the repository layer tests against a database. Use cases test against repository fakes or
  mocks ([ADR test-003](../test/003-test-repository.md)).
- Containers **MUST** start in `TestMain` ([ADR golang-067](../golang/067-test-main.md)), not per
  test, and be purged on exit; set a container expiry as a safety net.
- The image tag **MUST** match the production major version (e.g. `postgres:16-alpine`); never `latest`.
- Schema **MUST** come from `db/migrations` via golang-migrate
  ([ADR database-002](../database/002-migration-files.md)); no inline `CREATE TABLE` in tests and no
  ORM auto-migration. This also tests the migrations themselves.
- Isolation: migrate once into a template database, then `CREATE DATABASE test_x TEMPLATE app_template`
  per test (or per parallel group). Tests **MAY** then call `t.Parallel()`.
- Seed only reference data shared by many tests; create the rows under test through the repository
  methods themselves.
- Tests are table-driven; large query results and generated SQL are compared with snapshot files
  ([ADR test-001](../test/001-use-test-snapshot.md)) rather than hand-written expected values.
- Speed settings for the test container only: `fsync=off`, `synchronous_commit=off`,
  `full_page_writes=off`, data directory on `tmpfs`.
- Integration tests are guarded by a build tag or `testing.Short()` so `go test -short ./...` stays fast.
- Every query in tests uses a context with a deadline.

### TestMain with a template database

```go
//go:build integration

package postgres_test

import (
	"context"
	"database/sql"
	"fmt"
	"log/slog"
	"os"
	"sync/atomic"
	"testing"
	"time"

	"github.com/golang-migrate/migrate/v4"
	_ "github.com/golang-migrate/migrate/v4/database/postgres"
	_ "github.com/golang-migrate/migrate/v4/source/file"
	_ "github.com/jackc/pgx/v5/stdlib"
	"github.com/ory/dockertest/v3"
	"github.com/ory/dockertest/v3/docker"
)

var (
	adminDSN string // connection to the "postgres" maintenance DB
	hostPort string
	dbSeq    atomic.Int64
)

func TestMain(m *testing.M) {
	os.Exit(run(m))
}

func run(m *testing.M) int {
	pool, err := dockertest.NewPool("")
	if err != nil {
		slog.Error("connect to docker", "error", err)
		return 1
	}
	res, err := pool.RunWithOptions(&dockertest.RunOptions{
		Repository: "postgres",
		Tag:        "16-alpine",
		Env:        []string{"POSTGRES_PASSWORD=secret"},
		Cmd:        []string{"postgres", "-c", "fsync=off", "-c", "synchronous_commit=off", "-c", "full_page_writes=off"},
	}, func(hc *docker.HostConfig) {
		hc.AutoRemove = true
		hc.RestartPolicy = docker.RestartPolicy{Name: "no"}
		hc.Tmpfs = map[string]string{"/var/lib/postgresql/data": "rw"}
	})
	if err != nil {
		slog.Error("start postgres", "error", err)
		return 1
	}
	defer pool.Purge(res)
	_ = res.Expire(600)

	hostPort = res.GetHostPort("5432/tcp")
	adminDSN = fmt.Sprintf("postgres://postgres:secret@%s/postgres?sslmode=disable", hostPort)

	pool.MaxWait = 60 * time.Second
	if err := pool.Retry(func() error {
		db, err := sql.Open("pgx", adminDSN)
		if err != nil {
			return err
		}
		defer db.Close()
		return db.Ping()
	}); err != nil {
		slog.Error("wait for postgres", "error", err)
		return 1
	}

	if err := createTemplate(); err != nil {
		slog.Error("create template database", "error", err)
		return 1
	}
	return m.Run()
}

func createTemplate() error {
	admin, err := sql.Open("pgx", adminDSN)
	if err != nil {
		return err
	}
	defer admin.Close()
	if _, err := admin.Exec(`CREATE DATABASE app_template`); err != nil {
		return fmt.Errorf("create template: %w", err)
	}
	m, err := migrate.New("file://../../db/migrations",
		fmt.Sprintf("postgres://postgres:secret@%s/app_template?sslmode=disable", hostPort))
	if err != nil {
		return fmt.Errorf("init migrate: %w", err)
	}
	defer m.Close()
	if err := m.Up(); err != nil {
		return fmt.Errorf("apply migrations: %w", err)
	}
	return nil
}

// NewTestDB returns a fresh database cloned from the migrated template.
func NewTestDB(t *testing.T) *sql.DB {
	t.Helper()
	name := fmt.Sprintf("test_%d", dbSeq.Add(1))

	admin, err := sql.Open("pgx", adminDSN)
	if err != nil {
		t.Fatalf("open admin: %v", err)
	}
	defer admin.Close()
	if _, err := admin.Exec(fmt.Sprintf(`CREATE DATABASE %s TEMPLATE app_template`, name)); err != nil {
		t.Fatalf("clone template: %v", err)
	}

	db, err := sql.Open("pgx", fmt.Sprintf("postgres://postgres:secret@%s/%s?sslmode=disable", hostPort, name))
	if err != nil {
		t.Fatalf("open test db: %v", err)
	}
	t.Cleanup(func() { db.Close() })
	return db
}
```

### Repository test

```go
func TestUserRepository_GetByID(t *testing.T) {
	t.Parallel()
	db := NewTestDB(t)
	repo := postgres.NewUserRepository(bun.NewDB(db, pgdialect.New()))

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	created, err := repo.Create(ctx, user.New("ada@example.com", "ada"))
	if err != nil {
		t.Fatalf("create: %v", err)
	}

	tests := []struct {
		name    string
		id      uuid.UUID
		wantErr error
	}{
		{name: "existing user", id: created.ID},
		{name: "missing user", id: uuid.New(), wantErr: user.ErrUserNotFound},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := repo.GetByID(ctx, tt.id)
			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("err = %v, want %v", err, tt.wantErr)
			}
			if tt.wantErr == nil && got.Email != created.Email {
				t.Errorf("email = %q, want %q", got.Email, created.Email)
			}
		})
	}
}
```

### What these tests cover

- SQL validity and execution against the production engine and version.
- Scanning/serialization of every column type (JSONB, arrays, timestamps, numerics).
- Constraints, defaults, triggers and the migrations that create them.
- Locking and transaction behavior ([ADR database-007](../database/007-optimistic-locking.md),
  [ADR database-008](../database/008-pessimistic-locking.md)), using multiple connections.
- Generated SQL from the ORM, captured via a query hook and compared to a snapshot when the shape
  of the query matters.

Performance assertions (query must finish under N ms) are **not** part of these tests; timings in a
tuned-for-speed container are not representative. Query performance is checked with `EXPLAIN` on
production-like data instead.

## Consequences

### Positive

- High confidence: the same engine, version and migrations as production.
- Migrations are exercised on every test run.
- Template cloning keeps per-test isolation cheap (tens of milliseconds) and enables parallelism.

### Negative / Trade-offs

- Requires Docker locally and in CI; first run pulls images.
- Container start adds a few seconds per package.
- Hard-coded fingerprints or timing thresholds were dropped; snapshot updates need review discipline.

## Alternatives Considered

- **sqlmock** — useful for exotic error paths only, not as the primary repository test.
- **SQLite / embedded PostgreSQL** — rejected for dialect and version drift.
- **Container per test** (original proposal) — too slow; replaced by one container per package plus
  template databases.
