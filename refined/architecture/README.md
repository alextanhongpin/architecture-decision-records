# Architecture ADRs

These ADRs cover how we structure systems: the default architecture (a modular monolith organized
by feature with the CAGE layout), how business operations are orchestrated, and when to use
asynchronous patterns (events, jobs, streams, webhooks, event sourcing). They are written to agree
with each other and with the canonical cross-cutting decisions in
[CONVENTIONS.md](../CONVENTIONS.md). In short:

- **Structure:** modular monolith (011) → feature packages (014) → Controller/Action/Gateway/Entity
  (019) → actions written as steps (001) and orchestrated as flows (007).
- **Domain modelling:** strategic DDD everywhere, tactical DDD in complex domains (008); small
  aggregates, state-based with an outbox (009); event sourcing only where it is justified (005).
- **Async:** outbox-based events (002), Postgres `SKIP LOCKED` job queue (003, 010), streaming only
  for continuous high-volume data (004), webhooks as durable jobs (006).

| ADR | Title | Summary |
|---|---|---|
| [001](001-step-driven-development.md) | Step-Driven Development | Write use cases as a list of testable steps in `Exec` |
| [002](002-event-driven.md) | Event-Driven Architecture | Events via transactional outbox, notification-style payloads, idempotent consumers |
| [003](003-background-job.md) | Background Jobs | When to use jobs; durable Postgres queue, transactional enqueue |
| [004](004-streaming.md) | Streaming Systems | SSE/WebSockets and Redis Streams for continuous data only; explicit backpressure |
| [005](005-event-sourcing.md) | Event Sourcing | Opt-in per aggregate; Postgres event store with optimistic concurrency |
| [006](006-webhook.md) | Webhook Architecture | Outgoing deliveries as jobs, signed, retried; incoming verified and queued |
| [007](007-system-flow.md) | System Flow | Implementing business flows: one transaction, outbox side effects, compensations |
| [008](008-domain-driven-design.md) | Domain-Driven Design | Bounded context = module; tactical patterns only for complex domains |
| [009](009-aggregate.md) | Aggregates | Small consistency boundaries, one per transaction, versioned saves + outbox |
| [010](010-cron-job.md) | Cron Jobs | Schedules claim a slot and enqueue onto the job queue; no leader election |
| [011](011-modular-monolith.md) | Modular Monolith | Default architecture: one deployable, isolated modules, owned data |
| [012](012-ab-testing.md) | A/B Testing Architecture | Deterministic hash bucketing, exposure events, warehouse analysis |
| [013](013-diagram-as-code.md) | Diagram as Code | Mermaid in Markdown, validated in CI |
| [014](014-feature-driven-architecture.md) | Feature-Driven Architecture | Organize by feature (vertical slice), not by layer |
| [015](015-storing-state.md) | Storing Workflow State | Ordered integers for sequential steps, bit flags for independent steps |
| [016](016-pageviews.md) | Storing Page Views | Buffered ingest, Redis live counters, Postgres hourly/daily/monthly aggregates |
| [017](017-error-rate.md) | Error Rate Calculation | Monitoring via RED PromQL; in-process decaying rate for local decisions |
| [018](018-metapatterns.md) | Architectural Metapatterns | Shared pattern vocabulary mapped to our decisions; start simple |
| [019](019-reusable-architecture.md) | Reusable Architecture (CAGE) | Standard Controller/Action/Gateway/Entity feature layout |
| [020](020-agents.md) | Agent (Actor) Pattern | Agents with tools and workspaces for automation workloads |
| [021](021-naming.md) | Naming Services with Ticker Symbols | Short, unique, permanent ticker codes for every service |
