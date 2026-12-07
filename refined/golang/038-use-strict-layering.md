# ADR golang-038: Use Strict Layering

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-040](040-mapper-layer.md), [ADR golang-037](037-anonymous-struct.md), [ADR golang-048](048-logging-errors.md), [ADR golang-018](018-errors-management.md)

## Context

Our services are layered by responsibility:

- **presentation** – how clients talk to us (REST, gRPC, GraphQL, CLI);
- **application service** (a.k.a. use case) – orchestration of one operation;
- **repository** – a data facade (not database-specific) used by the application service;
- **domain** – business rules and entities;
- **adapters** – concrete integrations (Postgres, Redis, Stripe, ...).

A request travels down the layers and the response travels back up. Each layer may depend only on
the layer(s) below it; a lower layer calling an upper one is a reverse dependency. In Go this shows up
quickly as import cycles, because implementing an interface or returning a type requires importing
the package that declares it.

"Layers" suggest a hierarchy, and it is tempting to mirror that hierarchy literally in nested folders.
That does not work well in Go, where packages, not folders, are the unit of dependency, and where
interfaces are best declared by the consumer.

## Decision

We enforce a strict dependency direction: **presentation → application → domain**, with repositories
declared as interfaces owned by the application layer and implemented by adapters. Nothing below
imports anything above.

Package layout:

```
cmd/                 # CLI entry points and main packages (wiring only)
rest/                # presentation: HTTP
  middleware/
  request/
  response/
  api/v1/
grpc/                # presentation: gRPC
graphql/             # presentation: GraphQL
domain/              # entities, value objects, domain errors, business rules
  application/       # use cases; declares the repository interfaces it needs
    repository/      # repository interfaces + query/command DTOs
adapter/
  postgres/          # implements application/repository interfaces
  stripe/
```

```mermaid
flowchart TD
    c[Client]
    p[Presentation]
    app[Application Service]
    r[Repository interface]
    d[Domain]
    a[Adapter]

    c -- params --> p
    p -. response .-> c
    p -- request --> app
    app -. result .-> p
    app -- query --> r
    a -- implements --> r
    a -- maps to --> d
    d -. returned to .-> app
```

Rules per layer:

1. **Presentation** MUST:
   - parse the transport input (path/query parameters, form, body, headers) into the application
     service's input type and perform pre-validation (shape, required fields);
   - perform authentication/authorization checks;
   - marshal results (JSON in `camelCase` with the standard response envelope, CSV, HTML, ...);
   - translate domain/application errors into transport errors (HTTP status, error code) – the only
     place where that mapping happens ([ADR golang-018](018-errors-management.md));
   - log a failed request once, as the boundary that handles the error
     ([ADR golang-048](048-logging-errors.md)).

   It MUST NOT contain business logic or orchestration.
2. **Application service** MUST read as a step-by-step description of the operation: load, call
   domain logic, persist, publish. It orchestrates but contains no business rules itself. It wraps
   errors with the step that failed (`fmt.Errorf("charge payment: %w", err)`).
3. **Domain** MUST contain the business rules and MUST NOT import application, presentation or
   adapter packages, nor infrastructure libraries (SQL drivers, HTTP clients).
4. **Repository** interfaces MUST be declared next to their consumer (the application layer) and use
   domain types or plain DTOs in their signatures.
5. **Adapters** implement repository and gateway interfaces, own all infrastructure-specific types
   (rows, third-party payloads), and map them to domain types
   ([ADR golang-040](040-mapper-layer.md)).
6. `cmd/` (or `main`) is the composition root: it constructs adapters and injects them into
   application services. It is the only place that knows every layer.
7. Additional layers MAY be added when they abstract a real concern, but they MUST follow the same
   one-directional dependency rule.

## Consequences

### Positive

- No import cycles; dependencies are obvious from import statements.
- Domain and application logic can be tested without infrastructure.
- Swapping an adapter (e.g. payment provider) does not touch business code.

### Negative / Trade-offs

- More packages and more mapping code than a flat layout.
- Nesting `application` under `domain` reads oddly at first; it reflects the dependency direction
  (application depends on domain), not a folder hierarchy of "layers".
- Simple CRUD endpoints pay the cost of the full layering.

## Alternatives Considered

- **Flat package per feature with no layering:** fine for small tools, but business logic drifts into
  handlers.
- **Interfaces declared by the implementer (adapter):** creates the reverse dependency we want to
  avoid.
