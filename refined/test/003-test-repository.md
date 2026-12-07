# ADR test-003: Testing Repositories Against a Real Database

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-004](../database/004-dockertest.md), [ADR test-002](002-test-usecase.md), [ADR database-006](../database/006-migration.md)

## Context

Repository code is mostly SQL. Mocking the database, using an embedded database (not an option
for Postgres and MySQL), or swapping in SQLite gives weak guarantees: dialects, constraints,
locking and type behavior differ from production. Containers make running the real database
in tests cheap.

## Decision

Repository tests run against the **same database engine and major version as production**,
started with dockertest/testcontainers ([ADR database-004](../database/004-dockertest.md)).
Only the repository layer talks to the real database; layers above use real repositories or
simple fakes, not SQL mocks.

Setup:

- One container per test package, started in `TestMain` and removed afterwards.
- Migrations: run the real migration files once at startup
  ([ADR database-006](../database/006-migration.md)). For very large schemas, it is acceptable
  to apply only the migrations for the tables under test.
- Seeding: seed only **base data** the test depends on (e.g. users with different
  memberships). Do not seed the table under test; create its rows through the repository
  methods themselves, which tests them too.
- Isolation and parallelism: each test gets a fresh database cloned from a migrated **template
  database** (`CREATE DATABASE test_x TEMPLATE app_template`), so tests can run with
  `t.Parallel()`. Alternatively, wrap each test in a transaction that is rolled back.

Performance settings for the test database only:

```bash
postgres -c fsync=off -c synchronous_commit=off -c full_page_writes=off
# and mount the data directory on tmpfs
```

## Consequences

### Positive

- Tests catch real SQL errors, constraint violations and dialect issues.
- Upper layers can trust repositories and stay simple to test.

### Negative / Trade-offs

- Requires Docker in CI and locally; first container start adds seconds.
- Template databases add some setup code.

## Alternatives Considered

- **Mocking SQL (sqlmock):** fast, but tests the query string, not its behavior.
- **SQLite instead of Postgres/MySQL:** different dialect and semantics.
- **Embedded databases:** not available for our engines.
