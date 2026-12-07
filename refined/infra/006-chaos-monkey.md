# ADR infra-006: Chaos Engineering and Load Testing

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR infra-002](002-alerts.md), [ADR infra-004](004-configurationless-instrumentation.md)

## Context

We do not know how our services behave under load or when a dependency fails. Questions we
cannot answer today:

- Does autoscaling react fast enough when traffic grows?
- What happens to latency and errors when a database, cache or downstream service goes down?
- Which use cases depend on which dependencies?

Kubernetes gives us the building blocks to find out: the Horizontal Pod Autoscaler (HPA), CPU
and memory limits, and the ability to remove or degrade infrastructure in a controlled way.

## Decision

We run regular, controlled **load tests** and **chaos experiments** in staging (and later, with
safeguards, in production), and measure their impact against our SLIs/SLOs.

Load testing and autoscaling:

- Services define CPU/memory requests and memory limits, and an HPA policy (CPU and/or a
  request-rate metric).
- Load tests (e.g. k6) replay realistic traffic profiles with ramp-up, sustained and spike
  phases.
- We measure request rate, error rate and latency percentiles (RED, available for every
  service via [ADR infra-004](004-configurationless-instrumentation.md)), plus scale-up time
  and saturation (USE).
- Pass criteria are the service's SLOs ([ADR infra-002](002-alerts.md)): for example, p99
  latency stays within the SLO threshold while the HPA scales from minimum to target replicas.

Chaos experiments:

- Each experiment states a hypothesis ("if Redis is unavailable, checkout still succeeds with
  degraded recommendations"), a blast radius, an abort condition and a rollback.
- Failure modes: killing pods, removing a dependency (database, cache, message broker,
  downstream API), injecting latency and packet loss, exhausting CPU/memory.
- Experiments are run with a tool such as Chaos Mesh or LitmusChaos, scheduled and recorded
  like any other change.

Dependency mapping:

- Distributed traces are used to build a map of which use cases (routes, jobs) call which
  dependencies; chaos results are recorded per use case so we know what breaks when each
  dependency fails.
- Findings become backlog items: timeouts, circuit breakers, fallbacks or graceful degradation.

## Consequences

### Positive

- Confidence that autoscaling, timeouts and fallbacks work before a real incident tests them.
- A documented dependency map per use case.

### Negative / Trade-offs

- Staging must be production-like for results to be meaningful, which costs money.
- Experiments can cause outages if guardrails are wrong; they start small and in staging.

## Alternatives Considered

- **Wait for real incidents:** cheapest upfront, most expensive when it happens.
