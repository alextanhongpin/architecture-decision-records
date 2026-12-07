# ADR golang-025: Request-Scoped Circular Buffer Logs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-004](004-logger-management.md), [ADR golang-048](048-logging-errors.md), [ADR backend-013](../backend/013-logging.md)

## Context

Production services log at `INFO` or `WARN` to control volume and cost. When a request fails, the
error line alone rarely explains *how* we got there; the `DEBUG` lines that would show the
sequence of steps were never emitted. Raising the log level after an incident does not help with
intermittent failures — by the time we react, the interesting request is gone — and running at
`DEBUG` permanently is too noisy and expensive.

## Decision

Each request (or job) gets a small, bounded **ring buffer** of log records below the configured
level. Records at or above the configured level are written immediately as usual. If the request
ends with an error (5xx, panic, or a failed job), the buffered records are flushed — in order,
tagged with the same `request_id` — immediately before the error line. Successful requests
discard the buffer.

Rules:

- Implemented as a `slog.Handler` wrapper plus middleware; application code just logs with
  `logger.DebugContext(ctx, ...)` as normal ([ADR golang-004](004-logger-management.md)).
- The buffer is attached to the request `context.Context` by middleware and has a fixed capacity
  (default 100 records); when full, the oldest records are overwritten. Memory per request is
  therefore bounded.
- Flush triggers: the transport boundary that logs the error ([ADR golang-048](048-logging-errors.md))
  calls `logbuf.Flush(ctx)`; panic recovery and job runners do the same. Only `5xx`-class failures
  flush by default; client errors (`4xx`) do not.
- Flushed records keep their original timestamp and level and get `buffered=true`, so they can be
  filtered. They follow all logging rules: `snake_case` keys, no secrets or PII.
- Buffer capacity, the buffered level (default `DEBUG`) and enablement are configuration.
- Background goroutines that outlive the request MUST NOT write to the request buffer after the
  request ends (the buffer is closed on completion and later writes go to the base handler).

### Handler

```go
package logbuf

type ctxKey struct{}

type ring struct {
	mu     sync.Mutex
	recs   []slog.Record
	next   int
	full   bool
	closed bool
}

func (r *ring) add(rec slog.Record) bool {
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.closed {
		return false
	}
	r.recs[r.next] = rec.Clone()
	r.next = (r.next + 1) % len(r.recs)
	r.full = r.full || r.next == 0
	return true
}

func (r *ring) drain() []slog.Record {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.closed = true
	if !r.full {
		return slices.Clone(r.recs[:r.next])
	}
	return append(slices.Clone(r.recs[r.next:]), r.recs[:r.next]...)
}

// Handler writes records >= Level to Next and buffers lower records per request.
type Handler struct {
	Next     slog.Handler // configured at Info
	Buffered slog.Level   // e.g. slog.LevelDebug
}

func (h Handler) Enabled(ctx context.Context, l slog.Level) bool {
	return h.Next.Enabled(ctx, l) || (l >= h.Buffered && ctx.Value(ctxKey{}) != nil)
}

func (h Handler) Handle(ctx context.Context, rec slog.Record) error {
	if h.Next.Enabled(ctx, rec.Level) {
		return h.Next.Handle(ctx, rec)
	}
	if r, ok := ctx.Value(ctxKey{}).(*ring); ok && r.add(rec) {
		return nil
	}
	return nil // below level and not buffered: drop
}

func (h Handler) WithAttrs(a []slog.Attr) slog.Handler { return Handler{h.Next.WithAttrs(a), h.Buffered} }
func (h Handler) WithGroup(n string) slog.Handler      { return Handler{h.Next.WithGroup(n), h.Buffered} }

// Start attaches a buffer to ctx.
func Start(ctx context.Context, capacity int) context.Context {
	return context.WithValue(ctx, ctxKey{}, &ring{recs: make([]slog.Record, capacity)})
}

// Flush writes buffered records through next (bypassing its level check) and closes the buffer.
func Flush(ctx context.Context, next slog.Handler) {
	r, ok := ctx.Value(ctxKey{}).(*ring)
	if !ok {
		return
	}
	for _, rec := range r.drain() {
		rec.AddAttrs(slog.Bool("buffered", true))
		_ = next.Handle(ctx, rec)
	}
}

// Discard closes the buffer without writing.
func Discard(ctx context.Context) {
	if r, ok := ctx.Value(ctxKey{}).(*ring); ok {
		r.drain()
	}
}
```

Note: attributes added via `logger.With` before the record reaches this handler are already
applied by `Next.WithAttrs`; for flushed records, the base handler re-applies them, so in practice
the handler chain is built once in `main` and shared.

### Middleware

```go
func BufferLogs(base slog.Handler, capacity int) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			ctx := logbuf.Start(r.Context(), capacity)
			rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
			defer func() {
				if p := recover(); p != nil {
					logbuf.Flush(ctx, base)
					panic(p) // re-raised to the recovery middleware
				}
				if rec.status >= 500 {
					logbuf.Flush(ctx, base)
				} else {
					logbuf.Discard(ctx)
				}
			}()
			next.ServeHTTP(rec, r.WithContext(ctx))
		})
	}
}
```

## Consequences

### Positive
- Full step-by-step context for failed requests, including intermittent ones, without running
  production at `DEBUG`.
- Log volume stays proportional to failures.
- Transparent to application code.

### Negative / Trade-offs
- Small CPU/memory cost per request for formatting-free record cloning (bounded by capacity).
- Very long requests may overwrite the earliest records; capacity is tunable.
- Logs are emitted at the end of the request rather than in real time for buffered levels.

## Alternatives Considered
- **Dynamic log-level toggling** — too slow to react to intermittent issues. Rejected as the
  primary mechanism (still useful via `slog.LevelVar`).
- **Always log at DEBUG and sample** — expensive and may sample out the failing request.
- **Tracing spans only** — complementary; spans show timing but rarely carry the debug details.

## References
- [log/slog Handler guide](https://github.com/golang/example/tree/master/slog-handler-guide)
