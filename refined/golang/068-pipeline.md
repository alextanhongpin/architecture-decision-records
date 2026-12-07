# ADR golang-068: Concurrent Pipelines

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-075](075-monad.md) (`Result[T]`), [ADR golang-070](070-background.md), [ADR golang-045](045-batching.md), [ADR golang-049](049-semaphore-bulkhead.md), [ADR golang-095](095-rate-limit.md), [ADR golang-031](031-dataloader.md)

## Context

We process streaming data, such as rows paged from SQL, events, or IDs to enrich, through
several steps. These steps need bounded concurrency, rate limits, batching and
cancellation. The original note collected a long list of candidate stages (map, filter,
fan-out, fan-in, tee, batch, debounce, deduplicate, retry, rate limit, in-flight limit,
progress, heartbeat, buffer…) and usage scenarios, plus prototype code. The prototypes had bugs:

- The batcher deferred its flush and `ticker.Stop()` in a function that returned immediately,
  so they ran before the worker goroutine started. It also used a local `WaitGroup`, so
  `Stop` never waited.
- `InFlightRequest` didn't actually bound work in flight.
- The `Context` stage blocked on `out <- v` without watching `ctx.Done()`.

The note also claimed that closing the first channel is enough for cancellation. That only
holds while every consumer keeps reading. If a downstream stage stops early, upstream
goroutines block forever.

## Decision

A pipeline is a chain of **stage functions**, `func(ctx, <-chan In) <-chan Out`, built from a
small `pipeline` package. **Every** send and receive selects on `ctx.Done()`. Errors travel as
values (`Result[T]`). Stages are composed in plain Go code, not with a DSL.

Rules:

- **Shape:** a stage takes `ctx context.Context` and an input `<-chan In`, starts its own
  goroutine(s), and returns an output `<-chan Out` that it closes when done. It uses two type
  parameters, because the output is either the same type or a `Result[T]`.
- **Cancellation:** every channel send MUST be in a `select` with `<-ctx.Done()`. Cancelling
  the root context MUST stop every stage, regardless of how far downstream reading has
  progressed. This prevents goroutine leaks when a consumer stops early.
- **Errors:** a stage that can fail emits `Result[T]` (value + error) and does not stop the
  pipeline. The sink decides whether to retry, skip, dead-letter or cancel. Fail-fast
  pipelines cancel the shared context on the first error.
- **Concurrency:** `Map(ctx, n, in, fn)` runs `n` workers on one input channel. That is
  fan-out with a built-in in-flight limit. Output order is not preserved unless the stage
  says so. Parallel sub-requests *within* one item use `errgroup` inside `fn`, not a stage.
- **Rate:** throughput limits use a `golang.org/x/time/rate` limiter stage, which supports
  burst and waits honoring the context (see ADR golang-095).
- **Batching:** `Batch(ctx, in, size, maxWait)` emits when `size` items are collected or
  `maxWait` passes since the first item, whichever comes first. It flushes the remainder on
  close. Deduplication is an optional `Distinct` stage before it (see ADR golang-045 for even
  batch splitting).
- **Buffering:** channels are unbuffered by default. Buffering is an explicit
  `Buffer(ctx, in, n)` stage, not an option on every stage.
- **Back-pressure on sources:** generators that read from a database page with a cursor and
  only fetch the next page when the previous one has been consumed. Generators store the last
  cursor so a job can resume. They MUST NOT load everything into memory.
- **Scope:** the package stays small: Generator, Map, Filter, Batch, Distinct, RateLimit,
  Buffer, Tee, Merge (fan-in). Retry, circuit breaking and caching belong inside `fn`, using
  their own packages. Durable or cross-process work uses the job queue
  ([ADR golang-022](022-outbox-pattern.md), [ADR database-024](../database/024-postgres-job-queue.md)),
  not in-memory pipelines.

```go
package pipeline

import (
	"context"
	"sync"
	"time"

	"golang.org/x/time/rate"
)

func send[T any](ctx context.Context, out chan<- T, v T) bool {
	select {
	case out <- v:
		return true
	case <-ctx.Done():
		return false
	}
}

func Generator[T any](ctx context.Context, vs ...T) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for _, v := range vs {
			if !send(ctx, out, v) {
				return
			}
		}
	}()
	return out
}

// Map runs n workers; at most n items are being processed at any time.
func Map[In, Out any](ctx context.Context, n int, in <-chan In, fn func(context.Context, In) Out) <-chan Out {
	out := make(chan Out)
	var wg sync.WaitGroup
	for range n {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for v := range in {
				if !send(ctx, out, fn(ctx, v)) {
					return
				}
			}
		}()
	}
	go func() { wg.Wait(); close(out) }()
	return out
}

func RateLimit[T any](ctx context.Context, lim *rate.Limiter, in <-chan T) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for v := range in {
			if lim.Wait(ctx) != nil || !send(ctx, out, v) {
				return
			}
		}
	}()
	return out
}

func Batch[T any](ctx context.Context, in <-chan T, size int, maxWait time.Duration) <-chan []T {
	out := make(chan []T)
	go func() {
		defer close(out)
		var (
			buf   []T
			timer *time.Timer
			fire  <-chan time.Time
		)
		flush := func() bool {
			if timer != nil {
				timer.Stop()
				fire = nil
			}
			if len(buf) == 0 {
				return true
			}
			b := buf
			buf = nil
			return send(ctx, out, b)
		}
		for {
			select {
			case v, ok := <-in:
				if !ok {
					flush()
					return
				}
				buf = append(buf, v)
				if len(buf) == 1 {
					timer = time.NewTimer(maxWait)
					fire = timer.C
				}
				if len(buf) >= size && !flush() {
					return
				}
			case <-fire:
				if !flush() {
					return
				}
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func Buffer[T any](ctx context.Context, in <-chan T, n int) <-chan T {
	out := make(chan T, n)
	go func() {
		defer close(out)
		for v := range in {
			if !send(ctx, out, v) {
				return
			}
		}
	}()
	return out
}
```

Composition, for example to enrich user IDs in batches:

```go
ctx, cancel := context.WithCancel(ctx)
defer cancel() // stops every stage if we return early

ids := source.StreamUserIDs(ctx)             // cursor-paginated generator
batches := pipeline.Batch(ctx, ids, 100, 16*time.Millisecond)
results := pipeline.Map(ctx, runtime.NumCPU(), batches,
	func(ctx context.Context, ids []string) result.Result[[]User] { return result.Of(repo.FindByIDs(ctx, ids)) })

for r := range results {
	if r.Err != nil {
		slog.ErrorContext(ctx, "enrich batch failed", "error", r.Err)
		continue
	}
	sink(r.Value)
}
```

## Consequences

### Positive
- Stages compose freely, because they share one signature.
- Context-aware sends prevent goroutine leaks when a consumer stops early.
- Concurrency, rate and batching are explicit and bounded at each step.

### Negative / Trade-offs
- Channels add per-item overhead. For CPU-bound loops over in-memory slices, a plain loop or
  `errgroup` with `SetLimit` is faster and simpler.
- `Map` with `n > 1` reorders items. Order-sensitive flows need `n = 1` or sequence numbers.
- In-memory pipelines lose in-flight items on crash. Durability needs a queue.

## Alternatives Considered
- **Pipeline DSL** (`generator | fork(10) | task | branch`): attractive, but hard to type in Go.
  Plain function composition is enough.
- **Passing a `done` channel instead of a context:** the context also carries deadlines and
  request-scoped values, and matches the rest of our code.
- **Third-party stream libraries:** large APIs, most of which we would never use.

## References
- [Go Concurrency Patterns: Pipelines and cancellation](https://go.dev/blog/pipelines)
