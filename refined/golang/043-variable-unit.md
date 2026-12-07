# ADR golang-043: Variable Units (Weighted Counting)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-047 (rate limit)](047-rate-limit.md), [ADR backend-004](../backend/004-use-rate-limiting.md), [ADR golang-049](049-semaphore-bulkhead.md)

## Context

Counters in rate limiters, semaphores and job schedulers usually count in units of one: one request,
one goroutine, one job. That treats very different amounts of work as equal. A `POST` that writes and
fans out events costs far more than a cached `GET`; a bulk export holds far more memory than a single
lookup. Counting both as "1" either lets expensive work through too freely or throttles cheap work
unnecessarily.

## Decision

Counting primitives MUST accept a **variable unit (weight)** per operation, and callers assign
weights that reflect the relative cost of the work.

Rules:

1. Our rate limiter, semaphore/bulkhead and queue APIs MUST expose an `N` variant that takes the
   weight explicitly, with the unit-one call as a convenience:

   ```go
   type Limiter interface {
       Allow(ctx context.Context, key string) (Result, error)                 // weight 1
       AllowN(ctx context.Context, key string, n int64) (Result, error)       // weight n
   }

   // golang.org/x/sync/semaphore already supports weights.
   if err := sem.Acquire(ctx, weight); err != nil { return err }
   defer sem.Release(weight)
   ```

2. Weights MUST be defined in one place per service (a table of operation → weight), not scattered
   as literals, so they can be reviewed and tuned:

   ```go
   var requestWeight = map[string]int64{
       http.MethodGet:    1,
       http.MethodPost:   10,
       http.MethodPut:    10,
       http.MethodDelete: 5,
   }
   ```

3. A weight MUST be positive and MUST NOT exceed the capacity of the primitive; otherwise the
   operation can never proceed. Validate and fail fast with an error.
4. Weights SHOULD be derived from measured cost (latency, DB queries, memory) and revisited when the
   cost profile changes.
5. Typical applications:
   - **Rate limiting:** heavier endpoints consume more of the client's budget
     ([ADR golang-047 (rate limit)](047-rate-limit.md)); responses still report the remaining budget
     in `RateLimit-*` headers.
   - **Semaphores/bulkheads:** expensive operations acquire more permits
     ([ADR golang-049](049-semaphore-bulkhead.md)).
   - **Background job priority:** more important jobs carry a higher weight so the scheduler serves
     them first.

## Consequences

### Positive

- Limits reflect real resource usage, protecting the system better at the same nominal capacity.
- Cheap operations are not starved by a limit sized for expensive ones.

### Negative / Trade-offs

- Weights are another tuning knob; wrong weights can starve legitimate traffic.
- Harder for API clients to predict their remaining budget unless weights are documented.
- Large weights on a weighted semaphore can wait a long time behind many small acquisitions.

## Alternatives Considered

- **Separate limiters per operation type:** simpler to reason about individually, but does not cap the
  total cost a client or process can incur.
