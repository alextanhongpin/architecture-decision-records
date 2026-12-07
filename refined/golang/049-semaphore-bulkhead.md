# ADR golang-049: Semaphores and Bulkheads for Concurrency Limits

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges golang-081 (Semaphore). Related: [ADR golang-043](043-variable-unit.md), [ADR golang-044](044-local-vs-remote-state.md), [ADR golang-018](018-errors-management.md), [ADR golang-034](034-handler-interface.md)

## Context

Unbounded concurrency exhausts resources: database connection pools, file descriptors, memory
(goroutine explosions leading to OOM), CPU (context-switch thrashing) and the rate limits of
downstream services. One slow dependency can then take the whole service down. The bulkhead pattern
compartmentalizes resources so that a saturated dependency only affects the calls that use it.

We have two distinct situations:

1. **Bounded fan-out** – one operation spawns many goroutines (process 1,000 items, call N URLs) and
   we want at most K at a time. The draft ADR golang-081 noted that `errgroup` already does this.
2. **Shared resource protection** – many independent requests compete for one resource (a
   database, a provider API, a CPU-heavy encoder) and we cap how many may use it concurrently
   across the whole process.

## Decision

Use `golang.org/x/sync/errgroup` with `SetLimit` for bounded fan-out, and a small bulkhead built on
`golang.org/x/sync/semaphore.Weighted` for protecting shared resources. Do not hand-roll channel
semaphores.

Rules:

1. **Fan-out** MUST use `errgroup.WithContext` + `SetLimit(n)`; the first error cancels the rest:

   ```go
   g, ctx := errgroup.WithContext(ctx)
   g.SetLimit(8)
   for _, item := range items {
       g.Go(func() error { // Go 1.22+: item is per-iteration
           return process(ctx, item)
       })
   }
   if err := g.Wait(); err != nil {
       return fmt.Errorf("process items: %w", err)
   }
   ```

2. **Bulkheads** MUST be one instance per protected resource (named), shared by all callers, sized
   from the real limit of that resource (e.g. below the DB pool size, at the provider's
   concurrency limit).
3. Waiting for a permit MUST be bounded by the caller's context deadlines
   ([ADR golang-007](007-timeouts.md)) and optionally a maximum queue wait. When no permit is
   obtained, return the sentinel `ErrBulkheadFull` (wrapped with the bulkhead name); the transport
   layer maps it to `503 Service Unavailable` ([ADR golang-018](018-errors-management.md)).
4. Weighted acquisition MAY be used for operations with different costs (e.g. batch inserts)
   ([ADR golang-043](043-variable-unit.md)); a weight larger than capacity is rejected.
5. Non-essential work SHOULD use `TryAcquire` (fail fast instead of queueing).
6. Bulkheads are per process. A global limit across instances requires remote state
   ([ADR golang-044](044-local-vs-remote-state.md)).
7. Expose `in_use`, `waiting`, `rejected_total` metrics per bulkhead.

```go
package bulkhead

var ErrBulkheadFull = errors.New("bulkhead full")

type Bulkhead struct {
    Name    string
    MaxWait time.Duration // 0 = only the caller's deadline applies
    sem     *semaphore.Weighted
    size    int64
}

// New is justified: the semaphore must be initialized with the capacity.
func New(name string, size int64, maxWait time.Duration) *Bulkhead {
    return &Bulkhead{Name: name, MaxWait: maxWait, sem: semaphore.NewWeighted(size), size: size}
}

func (b *Bulkhead) Do(ctx context.Context, weight int64, fn func(context.Context) error) error {
    if weight <= 0 || weight > b.size {
        return fmt.Errorf("bulkhead %s: invalid weight %d", b.Name, weight)
    }
    waitCtx := ctx
    if b.MaxWait > 0 {
        var cancel context.CancelFunc
        waitCtx, cancel = context.WithTimeout(ctx, b.MaxWait)
        defer cancel()
    }
    if err := b.sem.Acquire(waitCtx, weight); err != nil {
        if ctx.Err() != nil {
            return ctx.Err() // caller gave up
        }
        return fmt.Errorf("bulkhead %s: %w", b.Name, ErrBulkheadFull)
    }
    defer b.sem.Release(weight)
    return fn(ctx)
}

func (b *Bulkhead) TryDo(ctx context.Context, fn func(context.Context) error) error {
    if !b.sem.TryAcquire(1) {
        return fmt.Errorf("bulkhead %s: %w", b.Name, ErrBulkheadFull)
    }
    defer b.sem.Release(1)
    return fn(ctx)
}
```

Testing: assert that observed concurrency never exceeds the limit (atomic counter + max tracking,
run with `-race`), and that a saturated bulkhead returns `ErrBulkheadFull` within `MaxWait`.

## Consequences

### Positive

- Saturation of one dependency is contained; other endpoints keep working.
- Bounded memory and goroutine counts under load spikes.
- Standard-library-adjacent primitives; very little custom code.

### Negative / Trade-offs

- Wrongly sized bulkheads either underuse resources or fail to protect them; sizing needs load tests.
- Rejections surface as `503`s that clients must retry with backoff.
- Queueing adds latency; `MaxWait` must stay well below request timeouts.

## Alternatives Considered

- **Buffered-channel semaphores:** work, but no weights, no context-aware acquire, easy to leak.
- **Worker pools with fixed goroutines:** good for long-lived pipelines, heavier for request paths.

## References

- [Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)
- [`golang.org/x/sync/semaphore`](https://pkg.go.dev/golang.org/x/sync/semaphore)
- [`golang.org/x/sync/errgroup`](https://pkg.go.dev/golang.org/x/sync/errgroup)
