# ADR golang-059: Application Flow Introspection

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-032](032-use-expvars.md), [ADR backend-002](../backend/002-correlation-id.md), [ADR golang-048](048-logging-errors.md), [ADR golang-041](041-simulate.md)

## Context

Like `expvar` ([ADR golang-032](032-use-expvars.md)) and `net/http/pprof`, it is valuable to inspect a
running service over HTTP: which operations run, how often, how long they take, how often they fail,
and what a recent request looked like step by step. This helps with debugging, finding bottlenecks
and understanding business flows without extra infrastructure.

The original ADR implemented a large in-house flow tracker. Reviewing it found several problems:

- context values keyed by plain strings (`"flow_id"`, `"current_operation"`), which collide across
  packages and are flagged by `go vet`;
- a package-level global singleton tracker;
- data races (operations mutated outside the lock), and a compile error in history cleanup;
- its own trace IDs instead of the request ID / W3C `traceparent` we already propagate;
- a Prometheus bridge that re-added cumulative totals every 30 seconds (double counting) and observed
  averages as if they were samples;
- `snake_case` JSON in HTTP responses and unauthenticated debug endpoints.

## Decision

We keep the idea – a lightweight, in-process flow view exposed on debug endpoints – but build it on the
standards we already use: **OpenTelemetry spans for flow structure, Prometheus metrics for
aggregates, and a bounded in-memory recorder of recent flows for the debug UI.**

Rules:

1. Operations are instrumented once, with OpenTelemetry spans (`tracer.Start(ctx, "PlaceOrder")`).
   The span hierarchy *is* the flow; we do not maintain a parallel flow model.
2. Aggregate statistics (calls, errors, latency histograms per operation) come from metrics recorded
   at span end (or the RED middleware), never from periodically copying totals.
3. A `flowrecorder` span processor keeps the last N completed traces (default 1,000) in a ring buffer,
   with sampling for high-traffic services, keyed by `request_id` from `X-Request-ID`
   ([ADR backend-002](../backend/002-correlation-id.md)) and `trace_id`.
4. Debug endpoints are served on the **internal admin port only** (never the public listener), next to
   `expvar` and `pprof`:
   - `GET /debug/flow/operations` – per-operation calls, error rate, p50/p95/p99;
   - `GET /debug/flow/flows?limit=50` – recent flows (summary);
   - `GET /debug/flow/flows/{requestId}` – span tree of one flow;
   - `GET /debug/flow` – a minimal HTML view.
   JSON uses `camelCase` and the standard envelope.
5. Recorded flows MUST NOT contain secrets or PII: only operation names, durations, status, error
   codes and allow-listed attributes.
6. The recorder is created in `main` and injected; no package-level globals. Context keys, where
   needed, use unexported key types.
7. The recorder can be disabled per environment; its memory is bounded by N and attribute limits.

```go
// Recorder keeps recent traces in a bounded ring buffer.
type Recorder struct {
    mu    sync.Mutex
    flows []Flow // ring buffer
    next  int
}

// OnEnd implements sdktrace.SpanProcessor (other methods omitted).
func (r *Recorder) OnEnd(s sdktrace.ReadOnlySpan) {
    if !s.Parent().IsValid() { // root span completes a flow
        r.mu.Lock()
        r.flows[r.next] = toFlow(s) // assembled from buffered child spans
        r.next = (r.next + 1) % len(r.flows)
        r.mu.Unlock()
    }
}
```

## Consequences

### Positive

- One instrumentation (spans) feeds tracing backends, metrics and the local debug view.
- Correct, race-free aggregates; no custom metric bridge.
- Debug data correlates with logs via `request_id` and `trace_id`.

### Negative / Trade-offs

- Depends on the OpenTelemetry SDK being configured even when no tracing backend is used.
- In-memory history is per instance and lost on restart; it complements, not replaces, a tracing
  backend.
- Exposing internals requires keeping the admin port strictly internal.

## Alternatives Considered

- **In-house flow tracker (original proposal):** rejected for the issues listed in Context.
- **Tracing backend only (Jaeger/Tempo):** preferred for production analysis; the debug view stays
  useful locally and in environments without a backend.

## References

- [OpenTelemetry Go](https://github.com/open-telemetry/opentelemetry-go)
- [`expvar`](https://pkg.go.dev/expvar)
