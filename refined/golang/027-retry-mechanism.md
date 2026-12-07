# ADR golang-027: Retry Mechanism

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-007](007-timeouts.md), [ADR golang-015](015-external-api-clients.md), [ADR golang-064](064-wrapping-errors.md), [ADR golang-020](020-idempotency.md), [ADR backend-004](../backend/004-use-rate-limiting.md), [ADR backend-022](../backend/022-thundering-herd.md)

## Context

Transient failures (timeouts, connection resets, `503`, `429`) often succeed when retried later. A
naive loop with a fixed sleep is easy to write but causes problems:

- Without jitter, many clients retry in lockstep (thundering herd).
- Exponential backoff with jitter makes the total duration unpredictable; a sequential caller can
  be blocked far longer than its SLA.
- Retrying non-retryable errors (validation, `context.Canceled`) wastes time and load.
- Retries at every layer multiply (3 × 3 × 3 = 27 attempts) and can turn a brownout into an
  outage.

The original draft explored these issues (soft/hard total limits, a precomputed delay list,
iterator-based retries, retry budgets) and also contained rate-limit response headers, which
belong to [ADR backend-004](../backend/004-use-rate-limiting.md), and treated `429` as an abort
condition, which conflicts with honouring `Retry-After`.

## Decision

We provide one small `retry` package. A **policy is a list of base delays** (e.g.
`100ms, 200ms, 400ms, 800ms, 1.6s`); the number of attempts is `len(delays)+1`. Jitter is applied
to each delay. The **total duration is bounded by the caller's context deadline**, not by extra
"max duration" options. Errors are classified explicitly, and retries are throttled by a budget.

Rules:

- **Policy:** a slice of delays. Helpers build common shapes (`Exponential(base, n, cap)`,
  `Constant(d, n)`); custom shapes (exponential then capped) are just different slices. Default:
  `Exponential(100ms, 4, 2s)`.
- **Jitter:** "equal jitter" by default — `d/2 + rand(d/2)` — overridable. Jitter never pushes a
  wait past the context deadline.
- **Total time limit:** use `context.WithTimeout`. Before sleeping, if the next wait would exceed
  the deadline, stop immediately and return the last error (no pointless final sleep). This
  replaces the draft's soft/hard limit options.
- **Classification:**
  - Never retry `context.Canceled` or after `ctx.Done()`.
  - Retry network errors, `context.DeadlineExceeded` of the *attempt* (not of the parent),
    `502/503/504`, `429`, and `500` only for idempotent operations.
  - An error wrapped with `retry.Retryable(err, after)` carries a server-provided delay
    (`Retry-After`), which overrides the policy delay for that attempt (still capped by the deadline).
  - `retry.ErrAbort` (and any error marked `retry.Permanent`) stops immediately; wrapping rules for
    abort sentinels follow [ADR golang-064](064-wrapping-errors.md).
  - Everything else is permanent by default (opt-in retry, not opt-out).
- **Idempotency:** only idempotent operations, or writes carrying an idempotency key
  ([ADR golang-020](020-idempotency.md)), may be retried.
- **One layer retries:** retry at the outermost layer that owns the operation (usually the adapter
  for an external call, or the job runner). Inner layers return errors.
- **Retry budget:** clients share a token-bucket budget per dependency (e.g. retries ≤ 10 % of
  requests, minimum 10/s) as in gRPC A6 / Finagle; when the budget is empty, fail fast.
- **Background work** that needs long delays (minutes) is rescheduled via the job queue
  (`run_at`), not slept in a goroutine.
- **Observability:** an `OnRetry(attempt, delay, err)` hook records metrics
  (`retry_attempts_total{dependency,outcome}`, total duration) and debug logs.

### API

```go
package retry

var ErrAbort = errors.New("retry: aborted")

type Policy struct {
	Delays []time.Duration
	Jitter func(time.Duration) time.Duration // nil = equal jitter
	Budget *Budget                           // optional, shared per dependency
	OnRetry func(attempt int, delay time.Duration, err error)
}

func Exponential(base time.Duration, n int, maxDelay time.Duration) []time.Duration {
	ds := make([]time.Duration, n)
	for i := range ds {
		ds[i] = min(base<<i, maxDelay)
	}
	return ds
}

// Do calls fn until it succeeds, returns a non-retryable error, the delays are exhausted,
// or ctx is done. The last error is returned, wrapped.
func (p Policy) Do(ctx context.Context, fn func(ctx context.Context) error) error {
	var err error
	for attempt := 0; ; attempt++ {
		if err = fn(ctx); err == nil {
			return nil
		}
		if !shouldRetry(ctx, err) || attempt >= len(p.Delays) || !p.Budget.Take() {
			return fmt.Errorf("retry: attempt %d: %w", attempt+1, err)
		}
		wait := p.jitter(p.Delays[attempt])
		if after, ok := retryAfter(err); ok {
			wait = after
		}
		if dl, ok := ctx.Deadline(); ok && time.Until(dl) < wait {
			return fmt.Errorf("retry: deadline before attempt %d: %w", attempt+2, err)
		}
		if p.OnRetry != nil {
			p.OnRetry(attempt+1, wait, err)
		}
		t := time.NewTimer(wait)
		select {
		case <-ctx.Done():
			t.Stop()
			return fmt.Errorf("retry: %w", errors.Join(err, ctx.Err()))
		case <-t.C:
		}
	}
}

func shouldRetry(ctx context.Context, err error) bool {
	switch {
	case ctx.Err() != nil, errors.Is(err, context.Canceled), errors.Is(err, ErrAbort), isPermanent(err):
		return false
	}
	return isRetryable(err) // Retryable-marked errors, net.Error timeouts, connection resets
}
```

### Iterator form

For loops that need custom control flow, the same policy is exposed as an iterator
(`iter.Seq2`, Go 1.23+):

```go
for attempt, err := range policy.Attempts(ctx) {
	if err != nil {
		return err // deadline/limit reached; err wraps the cause
	}
	if lastErr = call(ctx); lastErr == nil || !retry.ShouldRetry(ctx, lastErr) {
		break
	}
	_ = attempt
}
```

### Usage

```go
policy := retry.Policy{Delays: retry.Exponential(100*time.Millisecond, 4, 2*time.Second), Budget: paymentsBudget}

ctx, cancel := context.WithTimeout(ctx, 5*time.Second) // total time bound
defer cancel()
err := policy.Do(ctx, func(ctx context.Context) error {
	return client.Charge(ctx, req, idemKey) // same idempotency key every attempt
})
```

## Consequences

### Positive
- Predictable worst-case duration (the context deadline) and predictable delays (the list).
- Fewer wasted retries thanks to explicit classification and budgets.
- One implementation shared by adapters, job runners and sagas.

### Negative / Trade-offs
- Callers must classify errors (mark retryable ones) at adapter boundaries.
- Budgets can cause fast failures during incidents — intentionally.

## Alternatives Considered
- **Max-duration soft/hard limits in the policy** — duplicates what context deadlines already do.
- **Generated backoff on the fly** — equivalent but less transparent than an explicit delay list.
- **Third-party libraries (cenkalti/backoff)** — fine, but our small package encodes our
  classification and budget rules.

## References
- [Exponential backoff and jitter (AWS)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- Marc Brooker, [Fixing retries with token buckets and circuit breakers](https://brooker.co.za/blog/2022/02/28/retries.html)
- [gRPC A6: client retries](https://github.com/grpc/proposal/blob/master/A6-client-retries.md)
- [Finagle retry budgets](https://finagle.github.io/blog/2016/02/08/retry-budgets/)
