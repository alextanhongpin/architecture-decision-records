# ADR architecture-018: Architectural Metapatterns

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-011](011-modular-monolith.md), [ADR architecture-002](002-event-driven.md), [ADR architecture-005](005-event-sourcing.md), [ADR architecture-007](007-system-flow.md), [ADR architecture-019](019-reusable-architecture.md), [ADR backend-008](../backend/008-use-circuit-breaker.md)

## Context

Architecture discussions go in circles when people use different names for the same idea, or pick
patterns because they are fashionable. Metapatterns — layers, services, events, pipelines, brokers,
CQRS, sagas, bulkheads, circuit breakers — are a shared vocabulary for system structure and its
trade-offs. Our individual ADRs already decide which of them we use and when; this ADR is the map
that ties the vocabulary to those decisions and gives a selection guide.

## Decision

We use the metapattern catalog below as our shared vocabulary, and we choose patterns by the
**"start simple, evolve on evidence"** principle: the default is a modular monolith with synchronous
in-process calls and a Postgres outbox/job queue; each step up in complexity needs a concrete,
documented driver (scale, team autonomy, audit, latency).

### Catalog and our position

| Metapattern | What it is | Our decision |
|---|---|---|
| Layered | Horizontal layers with downward dependencies | Used only *inside* features (controller → action → gateway); we organize by feature first ([ADR architecture-014](014-feature-driven-architecture.md), [ADR architecture-019](019-reusable-architecture.md)) |
| Modular monolith | One deployable split into isolated modules | **Default** ([ADR architecture-011](011-modular-monolith.md)) |
| Services (SOA/microservices) | Independently deployable services | Only by extracting a proven module, with a documented driver |
| Event-driven | Producers emit facts, consumers react | For side effects and cross-module reactions, via outbox ([ADR architecture-002](002-event-driven.md)) |
| Pipes and filters | Chain of transformations | Steps inside an action ([ADR architecture-001](001-step-driven-development.md)); stream processing ([ADR architecture-004](004-streaming.md)) |
| Broker | Intermediary routes messages | Postgres job queue/outbox relay by default ([ADR architecture-003](003-background-job.md)); external broker only when another deployable consumes |
| Repository / gateway | Abstracts data access in domain types | One gateway per feature/module ([ADR architecture-019](019-reusable-architecture.md)) |
| CQRS | Separate write and read models | Only where read shapes differ strongly; read models fed by events |
| Event sourcing | State as an event log | Opt-in per aggregate ([ADR architecture-005](005-event-sourcing.md)) |
| Saga | Multi-step transaction with compensations | For flows spanning several systems ([ADR architecture-007](007-system-flow.md)) |
| Bulkhead | Isolate resources per dependency | Separate pools/semaphores and queues per dependency |
| Circuit breaker | Fail fast on unhealthy dependency | Standard library and rules in [ADR backend-008](../backend/008-use-circuit-breaker.md) |
| Agents (actors with tools) | Actors perform tasks using tool interfaces | For automation/integration workloads ([ADR architecture-020](020-agents.md)) |

### Trade-off matrix

| Pattern | Complexity | Scalability | Consistency | Operational cost |
|---|---|---|---|---|
| Layered / modular monolith | Low | Medium (scale whole app) | Strong (local transactions) | Low |
| Microservices | High | High (per service) | Eventual across services | High |
| Event-driven | Medium–High | High | Eventual | Medium |
| Pipes and filters | Low–Medium | Medium | Strong within a pipeline | Low |
| CQRS | High | High (reads) | Eventual between models | Medium |
| Event sourcing | High | Medium | Strong per aggregate, eventual for projections | Medium–High |
| Saga | High | Medium | **Eventual** (compensations, intermediate states visible) | Medium |

### Selection rules

1. **Start with the default** and record any deviation as an ADR with the driver that justifies it.
2. **Consistency needs first:** if an operation needs atomicity, keep it inside one module and one
   transaction; patterns that introduce eventual consistency (events, CQRS, sagas, services) must be
   acceptable to the business for that operation.
3. **Count the operational cost:** every new runtime component (broker, service, store) needs
   monitoring, on-call knowledge and failure handling.
4. **Team expertise matters:** complex patterns require people who have operated them.
5. **Patterns combine at clear boundaries** — e.g. event sourcing inside one module, events between
   modules — never mixed ad hoc within the same component.

### Bulkhead sketch

```go
// One semaphore per dependency: a slow email provider cannot exhaust capacity for payments.
type Bulkhead struct{ slots chan struct{} }

func NewBulkhead(size int) *Bulkhead { return &Bulkhead{slots: make(chan struct{}, size)} }

func (b *Bulkhead) Do(ctx context.Context, fn func(context.Context) error) error {
	select {
	case b.slots <- struct{}{}:
		defer func() { <-b.slots }()
		return fn(ctx)
	case <-ctx.Done():
		return fmt.Errorf("bulkhead full: %w", ctx.Err())
	}
}
```

## Consequences

### Positive

- Shared vocabulary and a single map from pattern to decision.
- Complexity is added deliberately, with recorded drivers.

### Negative / Trade-offs

- The default may need to evolve under unexpected load; extraction work is deferred, not avoided.
- The catalog must be kept in sync as ADRs change.

### Anti-patterns

- Pattern overuse (CQRS/event sourcing for CRUD).
- Mixing patterns without clear boundaries.
- Choosing patterns for hypothetical future needs.
- Cargo-culting patterns without understanding their trade-offs.

## References

- Denys Poltorak, *Architectural Metapatterns*.
- Gregor Hohpe, Bobby Woolf, *Enterprise Integration Patterns*.
- Martin Fowler, *Patterns of Enterprise Application Architecture*.
- Sam Newman, *Building Microservices*.
