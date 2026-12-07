# ADR frameworks-002: Shared Packages for Cross-Cutting Concerns

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR frameworks-003](003-quality.md), [ADR backend-008](../backend/008-use-circuit-breaker.md), [ADR backend-004](../backend/004-use-rate-limiting.md), [ADR golang-018](../golang/018-errors-management.md)

## Context

In a large organization with many repositories, cross-cutting concerns are reimplemented
in every codebase, each slightly differently:

- error handling;
- logging conventions;
- distributed configuration and feature toggles;
- resiliency (circuit breakers, rate limiters, retries);
- authentication and authorization.

Some of these can be moved to the infrastructure layer — rate limiting and circuit
breaking at an API gateway or service mesh, for example — and when that is sufficient we
prefer it. But engineers often need finer control (per-dependency breakers, per-tenant
limits, domain-specific errors), which has to live in application code. Copy-pasted
implementations drift, carry bugs, and contradict our canonical conventions.

## Decision

Cross-cutting behaviour that cannot (or should not) live in infrastructure is extracted
into **small, focused, versioned shared packages**, designed **capability first**: we list
what the package must do before writing code, specify every capability in depth (including
state transitions and edge cases), illustrate the flows with diagrams, and ship runnable
usage examples. Package quality is measured per [ADR frameworks-003](003-quality.md).

### Rules

- **Infrastructure first:** if a gateway/mesh feature meets the need, use it; write a
  package only for behaviour that needs application context.
- **One concern per package** (e.g. `circuitbreaker`, `ratelimit`, `apperror`), with a
  minimal public API and no transitive dependency on unrelated packages.
- Packages **MUST** implement the canonical conventions: errors per golang-018
  (`%w`, `errors.Is/As`, `SCREAMING_SNAKE_CASE` codes), logging with `log/slog` and
  snake_case keys per backend-013, rate limiting semantics per backend-004 (`429`,
  `Retry-After`), config parsed into typed structs per backend-010.
- **Design document before code**, containing:
  1. a capability list (what the package does, in testable statements);
  2. an in-depth specification of each capability, including all scenarios and edge
     cases (for stateful components, every state transition);
  3. diagrams (state or sequence, as code — e.g. Mermaid) of the main flows;
  4. sample usage covering the common case and configuration.
- Semantic versioning; breaking changes only in a new major version with a migration note.
- Each package has an owner team, a changelog, and is consumed through the module proxy,
  never vendored copies with local edits.

### Worked example: circuit breaker capabilities

Consistent with [ADR backend-008](../backend/008-use-circuit-breaker.md), a circuit
breaker:

- has **three states**: closed, open and half-open;
- starts in the **closed** state;
- counts successes and failures in the current window (resetting on state change);
- **trips** (closed → open) when the failure count reaches a threshold *and* the failure
  ratio reaches a threshold, with a minimum number of requests to avoid tripping on noise;
- in **open**, rejects calls immediately with `ErrCircuitOpen` until a timeout elapses;
- after the timeout moves to **half-open** and allows a limited number of trial requests;
- in half-open, **closes** after a configured number of consecutive successes, and
  **re-opens** on any failure;
- reports state changes through a callback (for metrics and logs).

State transitions:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures >= maxFailures AND failureRatio >= ratio (requests >= minRequests)
    Open --> HalfOpen: openTimeout elapsed
    HalfOpen --> Closed: consecutive successes >= successThreshold
    HalfOpen --> Open: any failure
```

Scenarios to specify and test: burst of failures below `minRequests` (no trip); trip at
exactly the threshold; calls during open (fast fail, no downstream call); timeout boundary;
concurrent trial requests in half-open beyond the limit (rejected); context cancellation
(not counted as a failure); success after re-open.

Sample usage:

```go
cb := circuitbreaker.New(circuitbreaker.Settings{
	Name:             "payments-api",
	MaxFailures:      5,
	FailureRatio:     0.5,
	MinRequests:      10,
	OpenTimeout:      30 * time.Second,
	HalfOpenMaxCalls: 3,
	SuccessThreshold: 3,
	OnStateChange: func(name string, from, to circuitbreaker.State) {
		slog.Info("circuit state changed", "breaker", name, "from", from, "to", to)
	},
})

resp, err := circuitbreaker.Do(ctx, cb, func(ctx context.Context) (*Response, error) {
	return client.Charge(ctx, req)
})
if errors.Is(err, circuitbreaker.ErrCircuitOpen) {
	return nil, fmt.Errorf("charge: %w", ErrPaymentsUnavailable)
}
```

## Consequences

### Positive

- One reviewed implementation per concern; fixes reach every service via upgrades.
- Capability-first design produces clearer APIs and complete test plans.
- Canonical conventions are enforced by construction.

### Negative / Trade-offs

- Shared packages create coupling; poorly managed versions can block teams.
- Owners must maintain packages and support consumers.
- Design documents add upfront time.

## Alternatives Considered

- **Copy-paste per service:** no coupling, but drift and duplicated bugs.
- **Infrastructure only (gateway/mesh):** preferred when sufficient, but lacks application
  context for fine-grained policies.
- **Large "common" library:** convenient, but becomes a dependency magnet; rejected in
  favour of small packages.
