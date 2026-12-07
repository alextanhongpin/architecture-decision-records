# ADR golang-030: Instrumentation Events for Libraries

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-004](004-logger-management.md), [ADR golang-032](032-expvars.md), [ADR backend-012](../backend/012-use-metrics.md), [ADR backend-013](../backend/013-logging.md), [ADR golang-026](026-dual-types.md)

## Context

Our internal libraries (retry, rate limiter, HTTP clients, caches, dataloaders) do interesting
things that applications want to observe: retries, cache hits, batch sizes, circuit-breaker state
changes. If a library logs directly or depends on a specific metrics/tracing backend, every
consumer inherits that choice, and libraries end up with conflicting loggers and label sets.

The original ADR solved this with a generic event framework that re-implemented log levels (which
`slog` already has), carried `map[string]interface{}` fields, spawned a goroutine per handler per
event (unbounded goroutines and lost ordering), and its example logged full URLs at `INFO` for every
request.

## Decision

Libraries separate the **frontend** (emitting typed events) from the **backend** (handling them).
Each library defines a small set of typed event structs and a `Hooks`/`Observer` value that
consumers optionally provide. Applications adapt those events to `slog`, Prometheus/OpenTelemetry
metrics and traces at the composition root.

Rules:

- Libraries MUST NOT log by default and MUST NOT import a metrics or tracing backend
  ([ADR golang-004](004-logger-management.md)). The exception is the OpenTelemetry *API* package for
  tracing spans, which is a no-op unless the application installs an SDK.
- Each library exposes typed events (structs with explicit fields), e.g. `retry.AttemptEvent`,
  `cache.LookupEvent`, and an optional observer:
  - a struct of optional callbacks (`Hooks{OnAttempt func(context.Context, AttemptEvent)}`) for
    1–3 event kinds, or
  - an interface with one method per event kind for richer libraries.
  A nil observer means zero overhead (one nil check).
- Events are delivered **synchronously** on the caller's goroutine; observers must be fast and
  non-blocking. If an adapter needs async work, it owns a bounded queue and drops (and counts)
  overflow.
- Events carry `context.Context` so adapters can extract `request_id`/`trace_id`; events never
  contain secrets, full URLs with query strings, or PII.
- Field names in adapters follow logging (`snake_case`) and metric naming conventions
  ([ADR backend-012](../backend/012-use-metrics.md)); labels are low-cardinality (no IDs or URLs).
- Applications provide standard adapters in one place (`internal/observability`): slog at
  `DEBUG` for detailed events, metrics for counters/histograms, span events for traces.
- Tests use a recording observer to assert emitted events.

### Library side

```go
package retry

type AttemptEvent struct {
	Operation string
	Attempt   int
	Delay     time.Duration
	Err       error
}

type GiveUpEvent struct {
	Operation string
	Attempts  int
	Elapsed   time.Duration
	Err       error
}

type Hooks struct {
	OnAttempt func(ctx context.Context, e AttemptEvent)
	OnGiveUp  func(ctx context.Context, e GiveUpEvent)
}

func (h *Hooks) attempt(ctx context.Context, e AttemptEvent) {
	if h != nil && h.OnAttempt != nil {
		h.OnAttempt(ctx, e)
	}
}
```

### Application adapter

```go
var retryAttempts = promauto.NewCounterVec(prometheus.CounterOpts{
	Name: "retry_attempts_total",
	Help: "Retry attempts by operation.",
}, []string{"operation"})

func RetryHooks(logger *slog.Logger) *retry.Hooks {
	return &retry.Hooks{
		OnAttempt: func(ctx context.Context, e retry.AttemptEvent) {
			retryAttempts.WithLabelValues(e.Operation).Inc()
			logger.DebugContext(ctx, "retrying", "operation", e.Operation, "attempt", e.Attempt,
				"delay_ms", e.Delay.Milliseconds(), "error", e.Err)
		},
		OnGiveUp: func(ctx context.Context, e retry.GiveUpEvent) {
			trace.SpanFromContext(ctx).AddEvent("retry.give_up",
				trace.WithAttributes(attribute.Int("attempts", e.Attempts)))
		},
	}
}
```

### Testing

```go
var got []retry.AttemptEvent
hooks := &retry.Hooks{OnAttempt: func(_ context.Context, e retry.AttemptEvent) { got = append(got, e) }}
// ... run the policy with hooks ...
assert.Len(t, got, 2)
```

## Consequences

### Positive
- Libraries stay backend-agnostic and silent by default; applications choose how to observe them.
- Typed events are discoverable and checked by the compiler.
- Near-zero overhead when no observer is installed.

### Negative / Trade-offs
- Each library defines its own event types; adapters must be written per library.
- Synchronous delivery means a slow observer slows the library; adapters must be cheap.

## Alternatives Considered
- **Generic event bus with levels and `map[string]any` fields** (original) — duplicates `slog`,
  loses types, and the goroutine-per-event delivery is unbounded. Rejected.
- **Accept a `*slog.Logger` only** — covers logs but not metrics or traces; acceptable for very small
  libraries.
- **Depend on OpenTelemetry metrics API directly** — viable, but couples every library to OTel
  semantics; hooks keep the choice in the application.

## References
- [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)
- [httptrace.ClientTrace](https://pkg.go.dev/net/http/httptrace) — standard-library example of a hooks struct
