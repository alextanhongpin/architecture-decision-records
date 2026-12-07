# ADR golang-070: In-Process Background Batch Processing

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-024](../database/024-background-jobs.md) (durable jobs, owner), [ADR golang-022](022-outbox-pattern.md), [ADR golang-068](068-pipeline.md), [ADR golang-069](069-dataloader-external-cache.md), [ADR golang-005](005-use-graceful-shutdown.md), [ADR golang-048](048-logging-errors.md)

## Context

Some work should not block the request but also doesn't need durable queue semantics. Examples
are flushing analytics events, warming caches, coalescing many small writes into one bulk
insert, and sending best-effort notifications. Batching these trades a little latency for a
lot of throughput.

The original ADR presented a large "comprehensive background job system": a batch processor,
a priority-queue processor and a cache-aware processor. It never said that everything runs
in memory and is lost on crash, which conflicts with the canonical decision that durable
background jobs use a PostgreSQL queue (`FOR UPDATE SKIP LOCKED`) plus a transactional outbox.
The code also had defects:

- `Flush` closed and replaced the job channel while goroutines were reading it, which is a race.
- The priority queue locked a mutex inside `heap.Interface` methods while callers already held
  it, which deadlocks.
- The cache processor used `Result.Value` on a type that had no such field, and had empty
  worker functions.
- Retries slept in unbounded goroutines.
- It logged with `fmt.Printf`, used `UnixNano` timestamps as job IDs, and used non-standard
  Redis keys.

## Decision

We use a small, generic **in-process batch processor** for **best-effort, loss-tolerant**
background work. It has a bounded queue, size/time-based batching, bounded workers, bounded
retries and graceful draining. Anything that must survive a crash or deploy goes to the
durable PostgreSQL job queue or the outbox instead.

Rules:

- **When to use.** Use the in-process processor only when losing queued items on crash is
  acceptable, or when the items can be rebuilt. Business-critical jobs (payments, emails the
  user is waiting for, state transitions) MUST use the durable queue (ADR database-024) or the
  outbox (ADR golang-022).
- **Bounded queue and back-pressure.** `Submit` MUST NOT block indefinitely. It enqueues or
  returns `ErrQueueFull` immediately (`TrySubmit`), or waits until the caller's context is
  done (`Submit(ctx, …)`). Queue depth is exported as a metric.
- **Batching.** A batch is emitted at `MaxBatchSize` items or `MaxWait` after its first
  item, whichever comes first.
- **Workers.** A fixed pool of `Workers` goroutines processes batches. Each handler call gets
  a context with a deadline (ADR golang-007).
- **Partial failure.** Handlers return per-item errors. Failed items are retried with
  exponential backoff up to `MaxAttempts`, using a timer re-enqueue, not a sleeping goroutine
  per item. Items that exhaust their retries are logged once at `error` (with `error` and the
  item ID), or sent to an optional dead-letter callback.
- **Shutdown.** `Close(ctx)` stops accepting new items, flushes the partial batch, and waits
  for in-flight batches until `ctx` is done (ADR golang-005). Pending retries are dropped
  and counted.
- **Priorities.** We use **separate processors per priority class**, sized independently,
  rather than one shared heap. If strict ordering by priority is truly required, the work
  belongs in the durable queue with a priority column.
- **Cache + DB lookups.** Cross-request batched loading through Redis and the database is
  covered by ADR golang-069, not by this processor.
- **Observability.** Use `log/slog` and counters (`processed`, `failed`, `dropped`) with
  atomics. Item IDs come from the caller, or are UUIDs.

```go
package background

import (
	"context"
	"errors"
	"log/slog"
	"sync"
	"sync/atomic"
	"time"
)

var (
	ErrQueueFull = errors.New("background: queue full")
	ErrClosed    = errors.New("background: closed")
)

type Item[T any] struct {
	ID       string
	Data     T
	attempts int
}

// Handler processes a batch and returns an error per failed item ID.
type Handler[T any] func(ctx context.Context, batch []Item[T]) map[string]error

type Options struct {
	QueueSize      int           // default 1000
	MaxBatchSize   int           // default 100
	MaxWait        time.Duration // default 50ms
	Workers        int           // default 4
	MaxAttempts    int           // default 3
	BaseBackoff    time.Duration // default 1s
	HandlerTimeout time.Duration // default 30s
}

type Processor[T any] struct {
	opts    Options
	handle  Handler[T]
	queue   chan Item[T]
	batches chan []Item[T]
	closing chan struct{}
	once    sync.Once
	wg      sync.WaitGroup

	Processed, Failed, Dropped atomic.Int64
}

func New[T any](h Handler[T], opts Options) *Processor[T] {
	opts = opts.withDefaults()
	p := &Processor[T]{
		opts: opts, handle: h,
		queue:   make(chan Item[T], opts.QueueSize),
		batches: make(chan []Item[T]),
		closing: make(chan struct{}),
	}
	p.wg.Add(1 + opts.Workers)
	go p.batcher()
	for range opts.Workers {
		go p.worker()
	}
	return p
}

func (p *Processor[T]) Submit(ctx context.Context, it Item[T]) error {
	select {
	case <-p.closing:
		return ErrClosed
	default:
	}
	select {
	case p.queue <- it:
		return nil
	case <-p.closing:
		return ErrClosed
	case <-ctx.Done():
		return ctx.Err()
	}
}

func (p *Processor[T]) batcher() {
	defer p.wg.Done()
	defer close(p.batches)
	var (
		buf  []Item[T]
		tick <-chan time.Time
	)
	flush := func() {
		if len(buf) > 0 {
			p.batches <- buf
			buf, tick = nil, nil
		}
	}
	for {
		select {
		case it := <-p.queue:
			buf = append(buf, it)
			if len(buf) == 1 {
				tick = time.After(p.opts.MaxWait)
			}
			if len(buf) >= p.opts.MaxBatchSize {
				flush()
			}
		case <-tick:
			flush()
		case <-p.closing:
			for { // drain whatever is already queued, then stop
				select {
				case it := <-p.queue:
					buf = append(buf, it)
					if len(buf) >= p.opts.MaxBatchSize {
						flush()
					}
				default:
					flush()
					return
				}
			}
		}
	}
}

func (p *Processor[T]) worker() {
	defer p.wg.Done()
	for batch := range p.batches {
		ctx, cancel := context.WithTimeout(context.Background(), p.opts.HandlerTimeout)
		errs := p.handle(ctx, batch)
		cancel()
		for _, it := range batch {
			err, failed := errs[it.ID]
			if !failed {
				p.Processed.Add(1)
				continue
			}
			p.Failed.Add(1)
			p.retry(it, err)
		}
	}
}

func (p *Processor[T]) retry(it Item[T], err error) {
	it.attempts++
	if it.attempts >= p.opts.MaxAttempts {
		p.Dropped.Add(1)
		slog.Error("background item failed permanently", "item_id", it.ID, "attempts", it.attempts, "error", err)
		return
	}
	backoff := p.opts.BaseBackoff << (it.attempts - 1)
	time.AfterFunc(backoff, func() {
		select {
		case p.queue <- it:
		default:
			p.Dropped.Add(1) // queue full or closing: best effort
		}
	})
}

// Close stops intake, flushes pending items and waits for workers or ctx.
func (p *Processor[T]) Close(ctx context.Context) error {
	p.once.Do(func() { close(p.closing) })
	done := make(chan struct{})
	go func() { p.wg.Wait(); close(done) }()
	select {
	case <-done:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

`Options.withDefaults` fills the defaults documented on each field (ADR golang-063).

## Consequences

### Positive
- Batching gives high throughput for small, frequent, loss-tolerant tasks with very little
  infrastructure.
- Memory and concurrency are bounded, back-pressure is explicit, and shutdown is graceful.
- The boundary with the durable queue is clear, so critical work isn't silently lost.

### Negative / Trade-offs
- Queued and retrying items are lost on crash or `kill -9`. This is acceptable only by
  definition of use.
- Batching adds up to `MaxWait` latency per item.
- Per-replica queues mean there is no global ordering or cross-replica fairness.

## Alternatives Considered
- **Durable queue for everything:** the safest option, but it adds a database write per item
  and is overkill for analytics or cache warming.
- **Shared priority heap:** complex locking, and starvation needs extra handling. Separate
  processors are simpler.
- **Goroutine per task:** unbounded concurrency and no batching.
