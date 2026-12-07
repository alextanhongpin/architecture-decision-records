# ADR golang-060: Use Context for Timeouts and Cleanup

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-007](007-timeouts.md), [ADR golang-005](005-graceful-shutdown.md), [ADR golang-009](009-distributed-lock.md)

## Context

Two recurring mistakes:

1. **Timers for timeouts.** Code builds its own timeout with `time.NewTimer`/`time.After` and a
   `select`. That deadline is local to one function: it does not propagate to callees (database,
   HTTP, Redis), does not combine with the caller's deadline or cancellation, and is easy to get
   wrong. The original example even used `break` inside `select`, which only exits the `select`, so
   the loop never terminated.
2. **Cleanup on a cancelled context.** Deferred cleanup that reuses the request context fails exactly
   when it matters:

   ```go
   func task(ctx context.Context) error {
       if err := lock(ctx); err != nil {
           return err
       }
       defer unlock(ctx) // if ctx is cancelled or timed out, unlock fails and the lock leaks until TTL
       // do work
   }
   ```

## Decision

Deadlines and cancellation are expressed with `context.Context`; cleanup that must run after
cancellation uses a context detached with `context.WithoutCancel` plus its own short timeout.

Rules:

1. Timeouts MUST be set with `context.WithTimeout`/`WithDeadline` and passed down, so every callee
   observes the same deadline ([ADR golang-007](007-timeouts.md)). Always `defer cancel()`.
2. `time.After`/`time.NewTimer` MAY be used for delays and periodic work (backoff sleeps, tickers),
   always in a `select` that also watches `ctx.Done()`; not as a substitute for a context deadline.
3. Loops waiting on channels MUST exit via `return` (or a labeled `break`) on `ctx.Done()`.
4. Cleanup that must run even when the operation was cancelled (unlock, release lease, rollback,
   publish compensation) MUST use `context.WithoutCancel(ctx)` – which keeps values such as the request
   ID and trace – combined with a short timeout so cleanup cannot hang forever:

   ```go
   func task(ctx context.Context) error {
       if err := lock(ctx); err != nil {
           return err
       }
       defer func() {
           cctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 2*time.Second)
           defer cancel()
           if err := unlock(cctx); err != nil {
               slog.WarnContext(cctx, "unlock failed", "error", err)
           }
       }()
       // do work with ctx
       return nil
   }
   ```

5. Do not store contexts in structs; pass them as the first argument.

```go
// Waiting for a result with a deadline.
ctx, cancel := context.WithTimeout(ctx, time.Second)
defer cancel()

select {
case res := <-results:
    return res, nil
case <-ctx.Done():
    return nil, fmt.Errorf("wait for result: %w", ctx.Err())
}
```

## Consequences

### Positive

- One deadline flows through the whole call chain and is honored by all libraries.
- Cleanup reliably runs after cancellation, keeping request-scoped values for logging and tracing.
- Fewer leaked goroutines and locks.

### Negative / Trade-offs

- `WithoutCancel` contexts must always get their own timeout, otherwise cleanup can block shutdown.
- `context.WithoutCancel` requires Go 1.21+.
