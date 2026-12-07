# ADR system-design-001: Patterns for Low Latency

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-007](../golang/007-timeouts.md), [ADR backend-026](../backend/026-red-monitoring.md), [ADR backend-018](../backend/018-cache.md), [ADR architecture-003](../architecture/003-background-job.md), [ADR architecture-016](../architecture/016-pageviews.md)

## Context

User-facing latency directly affects conversion and perceived quality, and in a request that fans
out to several dependencies the slowest call dominates: tail latency (p99) of the whole request is
worse than the tail latency of any single dependency. Latency work is often done by intuition
(adding caches everywhere, rewriting hot code) without measuring where time is actually spent.

The original ADR was a title only ("Patterns for low latency"). This ADR records how we set latency
targets and which patterns we apply, in order of preference.

## Decision

We manage latency with **explicit budgets, measurement first, and a fixed order of techniques**:
remove work from the critical path before making the remaining work faster, and bound every wait.

### Budgets and measurement

1. Every user-facing endpoint has a latency SLO expressed as a percentile (default: p95 < 300 ms,
   p99 < 1 s for reads; documented per endpoint where different).
2. Latency is measured with histograms per route and per dependency (RED,
   [ADR backend-026](../backend/026-red-monitoring.md)) and with distributed traces (`traceparent`).
   Optimizations start from a trace or profile (`pprof`) that shows where time goes, never from
   guesses.
3. The request budget is split across dependencies; each outbound call gets a context deadline
   within the remaining budget ([ADR golang-007](../golang/007-timeouts.md)).

### Techniques, in order of preference

1. **Do less on the critical path.** Anything the response does not depend on (emails, webhooks,
   analytics, audit fan-out) is moved to background jobs
   ([ADR architecture-003](../architecture/003-background-job.md)) or buffered writes
   ([ADR architecture-016](../architecture/016-pageviews.md)).
2. **Fix the data access.** Eliminate N+1 queries (batch/`IN`/dataloader), add the right indexes,
   select only needed columns, paginate with cursors, and keep transactions short.
3. **Precompute.** Maintain aggregates/read models on write or on a schedule instead of computing
   them per request.
4. **Cache** read-mostly data close to the consumer (in-process for small hot sets, Redis for shared
   data) with explicit TTLs and stampede protection (singleflight, jittered expiry); see
   [ADR backend-018](../backend/018-cache.md). Never cache without an invalidation/TTL strategy.
5. **Parallelize independent calls** with `errgroup` and a shared deadline instead of calling
   sequentially.
6. **Reuse connections.** Pooled DB connections sized to the workload; shared `http.Client` with
   keep-alive; HTTP/2 or gRPC for chatty internal calls.
7. **Reduce payloads.** Compression for large responses, smaller JSON (no unused fields), pagination
   limits; serve static assets through a CDN.
8. **Co-locate.** Keep services and their databases in the same region/zone; avoid cross-region
   calls on the request path.
9. **Tame the tail** only where measurements justify it: hedged requests for idempotent reads
   (send a second request after the p95 delay, take the first answer), load shedding when queues
   build up, and circuit breakers to fail fast on unhealthy dependencies.
10. **Optimize code last.** Allocation reduction and algorithmic changes in hot paths identified by
    profiling.

### Rules

- Every outbound call MUST have a deadline; no unbounded waits (locks, channels, pools) on the
  request path.
- Batching that adds waiting time (e.g. write coalescing) MUST have a maximum delay well below the
  latency budget.
- Latency regressions are caught by load tests for critical endpoints in CI/staging and by p95/p99
  alerts in production.

## Consequences

### Positive

- Latency work is targeted at measured bottlenecks with clear success criteria.
- Background processing and bounded waits keep tail latency predictable under partial failures.

### Negative / Trade-offs

- Moving work off the critical path introduces eventual consistency.
- Caches and precomputed data add staleness and invalidation complexity.
- Hedged requests and parallel fan-out increase load on dependencies; use them selectively.

## Alternatives Considered

- **Scaling hardware first** — helps throughput, rarely fixes latency caused by sequential or
  redundant work.
- **Caching everything by default** — hides inefficient queries and creates consistency bugs.

## References

- Jeffrey Dean, Luiz André Barroso, *The Tail at Scale* (CACM, 2013).
