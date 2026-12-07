# ADR backend-011: Backend Application Structure

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-010](010-config.md) (config), [ADR backend-013](013-logging.md) (logging), [ADR backend-020](020-business-logic.md) (business logic); golang-018 (errors), golang-022 (outbox) and golang-038 (strict layering) align with this ADR

## Context

Projects organized ad hoc mix HTTP handling, business rules and SQL in the same functions. They
are hard to test without a database, hard to navigate for newcomers, and resist change because
every concern depends on every other. Mature frameworks (Rails, Django, NestJS) and Clean /
Hexagonal Architecture converge on the same idea: separate transport, application orchestration,
domain rules and infrastructure, with dependencies pointing inward.

The original ADR had two migration folders, a `config` package that also wired every dependency,
a logger keyed by `correlation_id`, errors logged *and* returned, events published directly after
the database write, and a domain `Service` instantiated inside the application service. This
revision keeps the layout and fixes those inconsistencies.

## Decision

Go services use a **layered, domain-oriented structure** with inward-pointing dependencies:
`api` (transport) → `application` (use cases) → `domain` (entities, rules, ports) ←
`infrastructure` (adapters implementing domain ports). Wiring happens in `cmd/`.

### Layout

```text
project-root/
├── cmd/
│   ├── server/main.go        # load config, build dependencies, run HTTP server
│   ├── worker/main.go        # background consumers / jobs
│   └── migrate/main.go       # runs migrations as a separate pipeline step
├── internal/
│   ├── api/                  # transport: handlers, DTOs, middleware, routes
│   │   ├── handler/
│   │   ├── middleware/       # request ID, logging, auth, rate limiting
│   │   └── routes.go
│   ├── application/          # use cases: orchestration, transactions
│   │   ├── user/
│   │   └── order/
│   ├── domain/               # entities, value objects, domain errors, repository interfaces
│   │   ├── user/
│   │   └── order/
│   ├── infrastructure/       # adapters
│   │   ├── postgres/
│   │   ├── redis/
│   │   ├── messaging/
│   │   └── httpclient/       # payment, email clients
│   └── config/               # typed config only (ADR backend-010)
├── migrations/               # the single home of SQL migrations
├── pkg/                      # only genuinely reusable, stable libraries
├── tests/integration/        # tests against real dependencies (testcontainers)
├── Dockerfile
└── go.mod
```

### Rules

- **Dependency direction:** `domain` imports only the standard library and small pure helpers;
  it never imports `database/sql`, HTTP or vendor SDKs. `infrastructure` implements interfaces
  declared in `domain` (or in `application` when the port is use-case specific). `api` calls
  `application`, never `infrastructure` directly. Enforced with `depguard`/import-boundary
  linting.
- **api layer:** decodes and validates request DTOs (camelCase,
  [ADR backend-001](001-use-camel-case-for-rest-response.md)), calls one use case, maps results
  and errors to HTTP with the standard envelope ([ADR backend-025](025-json-response.md)). Error
  to status mapping happens here only.
- **application layer:** one use case per method; owns transactions (unit of work) and ordering
  of side effects; publishes domain events through the **transactional outbox** written in the
  same transaction, not by calling the broker after commit.
- **domain layer:** entities enforce invariants in constructors/methods; domain errors are
  sentinel or typed errors (`ErrEmailAlreadyExists`) wrapped with `%w` and checked with
  `errors.Is/As` (golang-018).
- **infrastructure layer:** translates driver errors to domain errors (`sql.ErrNoRows` →
  `user.ErrNotFound`), never leaks driver types upward.
- **Wiring:** `cmd/<binary>/main.go` (or an `internal/app` package it calls) constructs
  everything explicitly with constructor injection; `internal/config` contains only the config
  struct. No DI container, no globals.
- **Logging:** `*slog.Logger` is injected; request-scoped attributes (`request_id`) come from the
  context ([ADR backend-002](002-correlation-id.md)). Errors are logged once, at the boundary
  that handles them (usually the handler or job runner), not at every layer.
- **Migrations:** live only in `/migrations` and run as a separate deploy step, never on app
  start (database-006).
- **`pkg/`** is optional; code goes there only if another repository actually imports it.
- **Start small:** small services MAY collapse `application` and `domain` into one package per
  feature; the dependency direction still applies.

### Example slice

```go
// internal/domain/user/user.go
package user

var (
    ErrNotFound           = errors.New("user not found")
    ErrEmailAlreadyExists = errors.New("email already exists")
)

type User struct {
    ID           string
    Email        string
    Name         string
    PasswordHash string
    CreatedAt    time.Time
}

type Repository interface {
    Create(ctx context.Context, u User) error
    FindByEmail(ctx context.Context, email string) (User, error)
}
```

```go
// internal/application/user/register.go
package user

type Service struct {
    tx     UnitOfWork // runs fn in one DB transaction with repos + outbox bound to it
    hasher PasswordHasher
    clock  func() time.Time
    newID  func() string
}

func (s *Service) Register(ctx context.Context, in RegisterInput) (user.User, error) {
    hash, err := s.hasher.Hash(in.Password)
    if err != nil {
        return user.User{}, fmt.Errorf("hash password: %w", err)
    }
    u := user.User{ID: s.newID(), Email: in.Email, Name: in.Name, PasswordHash: hash, CreatedAt: s.clock()}

    err = s.tx.Do(ctx, func(r Repos) error {
        if err := r.Users.Create(ctx, u); err != nil {
            return err // unique violation already mapped to user.ErrEmailAlreadyExists
        }
        return r.Outbox.Add(ctx, UserRegistered{UserID: u.ID})
    })
    if err != nil {
        return user.User{}, fmt.Errorf("register user: %w", err)
    }
    return u, nil
}
```

```go
// internal/api/handler/user.go
func (h *UserHandler) Register(w http.ResponseWriter, r *http.Request) {
    var req RegisterRequest
    if err := httpx.DecodeAndValidate(r, &req); err != nil {
        httpx.WriteError(w, r, http.StatusBadRequest, "VALIDATION_ERROR", err.Error())
        return
    }
    u, err := h.users.Register(r.Context(), req.toInput())
    switch {
    case errors.Is(err, user.ErrEmailAlreadyExists):
        httpx.WriteError(w, r, http.StatusConflict, "EMAIL_ALREADY_EXISTS", "Email already registered")
    case err != nil:
        logging.FromContext(r.Context()).ErrorContext(r.Context(), "register user failed", slog.Any("error", err))
        httpx.WriteError(w, r, http.StatusInternalServerError, "INTERNAL_ERROR", "Internal error")
    default:
        httpx.WriteData(w, r, http.StatusCreated, toUserResponse(u))
    }
}
```

### Testing

- Domain and application: unit tests with in-memory fakes of the ports, table-driven.
- Infrastructure: integration tests against real Postgres/Redis via testcontainers/dockertest.
- API: handler tests with `httptest`, snapshotting response bodies for large payloads.

## Consequences

### Positive

- Business rules are testable without I/O and protected from framework churn.
- Consistent layout across services speeds up navigation and onboarding.
- Clear places for transactions, error mapping and logging prevent duplicated or missing handling.

### Negative / Trade-offs

- More packages and interfaces than a flat layout; overkill for tiny services (hence "start
  small").
- Mapping between DTOs, domain types and persistence rows is extra code.

## Alternatives Considered

- **Flat package per service**: fine for prototypes, degrades quickly.
- **Package by layer only (`handlers/`, `services/`, `repos/` at the top)**: scatters a feature
  across the tree; we group by feature inside each layer.
- **DI frameworks (wire, fx)**: hide wiring; explicit constructors are clear enough at our scale.

## References

- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Cosmic Python](https://www.cosmicpython.com/)
