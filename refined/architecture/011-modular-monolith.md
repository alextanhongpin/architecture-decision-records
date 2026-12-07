# ADR architecture-011: Modular Monolith

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-008](008-domain-driven-design.md), [ADR architecture-014](014-feature-driven-architecture.md), [ADR architecture-019](019-reusable-architecture.md), [ADR architecture-002](002-event-driven.md), [ADR architecture-018](018-metapatterns.md)

## Context

Microservices give independent deployment and scaling, but bring network failures, distributed
transactions, duplicated infrastructure and operational overhead — and wrongly drawn service
boundaries are very expensive to fix. A traditional monolith is cheap to run but tends to become a
big ball of mud where everything depends on everything.

We want the operational simplicity of one deployable with boundaries strong enough that a module
can be extracted into a service later, once its boundary is proven.

## Decision

**The modular monolith is our default architecture for new systems.** One deployable (one binary,
one database cluster) is divided into modules (boundaries) aligned with bounded contexts
([ADR architecture-008](008-domain-driven-design.md)). Inside a module, code is organized by feature
using the Controller/Action/Gateway/Entity layout ([ADR architecture-019](019-reusable-architecture.md),
[ADR architecture-014](014-feature-driven-architecture.md)). Extraction to a separate service is a
deliberate later decision, justified by independent scaling, deployment cadence or team ownership.

### Building blocks

- **Module (boundary):** a cohesive business capability (`auth`, `order`, `billing`). Modules do not
  overlap and do not share configuration structs, tables or domain types.
- **Transport:** entry points (HTTP, gRPC, CLI, job handlers) that decode input, call an action and
  encode output. Shared HTTP concerns (envelope, errors, request ID) are in a platform package.
- **Gateway (repository):** a module's access to everything external — its database tables, cache,
  other modules, third-party APIs — exposed in domain types.
- **Adapters:** concrete clients (Postgres, Redis, HTTP clients) wired in `main`.
- **Config:** one typed config struct parsed from environment variables at startup, validated, fail
  fast ([ADR backend-010](../backend/010-config.md)); each module receives only its own sub-struct.

### Rules

1. **Public API per module.** Other modules may only import a module's public package (e.g.
   `order/orderapi`); everything else is `internal/`. Enforced with Go `internal` packages and an
   import linter in CI.
2. **No cycles between modules.** If two modules need each other, extract the shared concept or
   invert the dependency with an event.
3. **Interfaces belong to the consumer** and use the consumer's domain types, never another
   package's storage types.
4. **Data ownership.** Each module owns its tables (separate Postgres schema per module where
   practical). No module reads or writes another module's tables; no cross-module joins or foreign
   keys.
5. **Communication.** Synchronous calls go through the other module's public API (in-process
   function calls). Asynchronous reactions go through domain events written to the outbox in the
   same transaction ([ADR architecture-002](002-event-driven.md)); publish failures never get
   silently swallowed.
6. **Transactions stay inside a module.** A use case that needs atomic changes across modules is a
   sign the boundary is wrong, or it becomes an event-driven flow/saga
   ([ADR architecture-007](007-system-flow.md)).
7. **Shared kernel is minimal**: logging, config loading, HTTP envelope, IDs, clock. No business
   logic in shared packages.

### Layout

```
cmd/api/main.go             # wiring: config, adapters, modules, router
internal/platform/          # shared kernel: httpx, logx, config, db
internal/auth/              # module
    authapi/                # public API used by other modules
    login.go                # action
    login_controller.go     # transport
    gateway.go              # gateway (tables: auth.*)
    user.go                 # entity
    errors.go
internal/notification/      # module
    ...
```

### Cross-module communication example

```go
// auth/register.go — the action records the user and the event atomically via its gateway.
type registerGateway interface {
	CreateUserWithEvent(ctx context.Context, u User, e UserRegistered) error
}

func (a *RegisterAction) Exec(ctx context.Context, req RegisterRequest) (User, error) {
	u, err := newUser(req, a.clock.Now()) // pure step
	if err != nil {
		return User{}, err
	}
	if err := a.gateway.CreateUserWithEvent(ctx, u, UserRegistered{UserID: u.ID}); err != nil {
		return User{}, fmt.Errorf("create user: %w", err)
	}
	return u, nil
}

// notification module subscribes to "auth.user_registered" via the outbox relay
// and enqueues a welcome email job; it never touches auth's tables.
```

### Testing

- Actions: test steps and the success path ([ADR architecture-001](001-step-driven-development.md)).
- Gateways: integration tests against real Postgres with testcontainers/dockertest.
- Module boundaries: an architecture test (import linter) fails the build on forbidden imports.

### Extracting a module later

Because data, API and events are already isolated, extraction means: move the module to its own
deployable, replace the in-process public API with an HTTP/gRPC client implementing the same
interface, move its schema to its own database, and switch the outbox relay to a broker.

## Consequences

### Positive

- One deployable, one database, simple operations and local transactions.
- Enforced boundaries prevent the ball of mud and keep extraction cheap.
- Teams can work on different modules in parallel.

### Negative / Trade-offs

- Modules share a runtime: a memory leak or CPU hog affects all modules.
- One deployment cadence for all modules.
- Boundary discipline (import rules, data ownership) must be enforced by tooling, not goodwill.

### Anti-patterns

- Shared database entities or cross-module joins.
- Cyclic dependencies between modules.
- God modules covering several capabilities.
- Premature extraction into microservices before boundaries stabilize.
- Loading configuration from scattered files instead of the typed env-based config.
