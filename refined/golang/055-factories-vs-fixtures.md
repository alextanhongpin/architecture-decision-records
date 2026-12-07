# ADR golang-055: Test Factories vs Fixtures

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-004](../database/004-dockertest.md), [ADR golang-052](052-testing-private.md)

## Context

Tests need entities in many variants. A user can be a `superuser`, `admin`, `guest` or `owner`; an
order can be `paid` or `expired`; an amount can be zero or negative. Tests should cover all of these
without each test hand-building large structs.

There are two different needs:

- **Constructing** entities in memory (unit tests of domain and application logic);
- **Creating** rows in a database (repository and integration tests), where insertion order matters
  because of foreign keys (an order needs a customer, which needs a tenant).

Today these are mixed, verbose, and copy-pasted, so a new required field breaks dozens of tests.

## Decision

We separate **factories** (in-memory, non-persistent entities) from **fixtures** (persisted rows),
build both on chainable helpers with valid defaults, and name variants systematically.

Rules:

1. **Factories** return valid in-memory entities with sensible defaults; each call can override what
   the test cares about. They have no I/O.

   ```go
   package factory

   func User(opts ...func(*domain.User)) domain.User {
       u := domain.User{ID: newID(), Name: "Alice", Email: "alice@example.com", Role: domain.RoleGuest}
       for _, o := range opts {
           o(&u)
       }
       return u
   }

   func Admin(u *domain.User) { u.Role = domain.RoleAdmin }
   func Superuser(u *domain.User) { u.Role = domain.RoleSuperuser }

   // usage
   admin := factory.User(factory.Admin)
   ```

2. **Fixtures** persist entities into a real database (dockertest/testcontainers,
   [ADR database-004](../database/004-dockertest.md)) and create required parents automatically, so a
   test asks only for what it needs:

   ```go
   order := fixture.New(t, db).Order(fixture.Paid) // inserts tenant → customer → order
   ```

   Fixtures reuse factories for the entity values; they only add persistence and dependency order.
3. Fixtures are for repository and integration tests. Domain and application tests use factories
   and in-memory fakes.
4. Variant naming:
   - field-level invariants: field name as prefix – `AmountZero`, `AmountNegative`, `AgeBelow13`;
   - entity-level variants: type, state or a specific name – `IPhone`/`Android`, `Expired`/`Paid`,
     a book title or country;
   - users: personas (`Alice`, `Bob`, `John`) or roles (`Superuser`, `Admin`, `Guest`, `Owner`).
5. Every role/state variant that has distinct behavior SHOULD have a named factory option so tests
   cover all of them explicitly.
6. When adopting this pattern in a package, record test line counts before and after in the PR; the
   goal is fewer lines per test, and the metric keeps us honest.

## Consequences

### Positive

- Adding a required field changes one factory, not every test.
- Tests read as intent (`factory.User(factory.Admin)`) rather than struct literals.
- Fixtures handle foreign key order once.

### Negative / Trade-offs

- Hidden defaults can surprise readers; tests must override any value they assert on.
- Fixture helpers need maintenance as the schema evolves.
