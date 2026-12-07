# ADR golang-083: Writing an API Server

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-038](038-use-strict-layering.md), [ADR golang-072](072-dependency-injection.md), [ADR golang-085](085-container.md), [ADR golang-077](077-clean-handler.md), [ADR golang-005](005-graceful-shutdown.md), [ADR golang-007](007-timeouts.md), [ADR backend-005](../backend/005-use-healthcheck.md), [ADR backend-010](../backend/010-config.md), [ADR database-006](../database/006-migration.md)

## Context

We start new API services often. Each one shouldn't reinvent the project layout,
bootstrap and conventions. The original draft proposed a template project instantiated with
[`gonew`](https://pkg.go.dev/golang.org/x/tools/cmd/gonew), and a linear getting-started
path: run the infrastructure, run the server, test the health endpoint, add an endpoint, then
add the repository, actions (use cases) and entities. Its decision ("introduce a linear
approach, then variations, and a consistent project structure") was not yet specified.

## Decision

New Go API services are created from our **template repository via `gonew`**. They follow
**one standard layout and bootstrap sequence**, and new features are added in a fixed,
linear order.

### Creating a service
```bash
go run golang.org/x/tools/cmd/gonew@latest github.com/<org>/go-api-template github.com/<org>/<service>
cd <service>
make up        # docker compose: postgres, redis (pinned versions)
make migrate   # apply SQL migrations (separate step, ADR database-006)
make run       # start the server
curl localhost:8080/readyz
```

### Layout
```
cmd/<service>/main.go     # parse config, build container, run server
internal/config/          # typed env config, validated at startup
internal/container/       # composition root (ADR golang-085)
internal/handler/         # HTTP adapters only (ADR golang-077)
internal/usecase/         # application actions, one per feature
internal/domain/          # entities, value objects, domain errors
internal/repository/      # persistence implementations
migrations/               # versioned plain-SQL migrations
```
Dependencies point inward: handler → usecase → domain. Repositories implement interfaces
declared by the use cases (ADR golang-038).

### Bootstrap (fixed in the template)
- `main` follows the sequence: config load + validate → container (connect + ping) → server.
  Startup fails fast on errors.
- The `net/http` server has `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout` and
  `IdleTimeout` set (ADR golang-007).
- `/livez` and `/readyz` endpoints (ADR backend-005).
- Middleware: `X-Request-ID`, structured `slog` request logging, panic recovery, rate
  limiting where needed (ADR golang-095).
- Graceful shutdown on SIGTERM (ADR golang-005).
- A multi-stage `Dockerfile` that builds a static binary and copies it into
  `gcr.io/distroless/static-debian12:nonroot`, with exec-form `ENTRYPOINT`. Images are tagged
  with an immutable version (git SHA or semver) and never deployed as `latest` ([ADR docker-003](../docker/003-use-distroless.md), [ADR docker-004](../docker/004-version-tag.md)).
  Local compose services also pin versions (`postgres:16.4`, `redis:7.4`).

### Adding a feature (linear order)
1. Domain entity and errors.
2. Use case with a consumer-side repository interface, plus unit tests with fakes.
3. Migration and repository implementation, plus an integration test (ADR golang-067).
4. Handler with request/response DTOs, registered in the router.
5. Wiring in the container.

Variations (background workers, outbox publishers, gRPC) are added as documented template
modules, not ad hoc.

## Consequences

### Positive
- A new service is runnable in minutes, with the canonical conventions already in place.
- Every service has the same layout, so engineers can move between codebases easily.

### Negative / Trade-offs
- The template must be maintained. Services created from older versions drift and need
  periodic updates.
- Small tools may find the layout heavy. They can drop unused directories.

## Alternatives Considered
- **Cookiecutter-style generators:** require another toolchain. `gonew` is Go-native.
- **Shared framework library:** couples services to a framework release cycle. A copied
  template keeps services independent.
