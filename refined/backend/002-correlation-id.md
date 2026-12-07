# ADR backend-002: Generate and Propagate a Correlation (Request) ID

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-013](013-logging.md) (logging), [ADR backend-025](025-json-response.md) (response envelope)

## Context

A single user action fans out across gateways, services, queues and databases. Without a shared
identifier we cannot join the log lines, metrics exemplars and traces that belong to one request,
and support cannot match a customer complaint to server-side evidence.

The original version of this ADR accepted several header names (`X-Request-ID`,
`X-Correlation-ID`, `Request-ID`, `Correlation-ID`), used two ID formats (UUID and KSUID), logged
through zerolog, and its sibling logging ADR introduced a *separate* `correlation_id`. This
revision settles on one header, one log key and one context helper.

## Decision

Every service accepts or generates a request ID, carries it in `context.Context`, logs it, returns
it, and forwards it downstream. Distributed tracing uses W3C Trace Context in addition.

Rules:

- **Header:** `X-Request-ID` is the only request-ID header we read and write.
  `X-Correlation-ID` and other variants are not used.
- **Accept or generate:** if the incoming request has a valid `X-Request-ID` (non-empty, at most
  128 printable ASCII characters), reuse it; otherwise generate a UUID (v4 or v7). Invalid values
  are replaced, never echoed, to prevent log injection.
- **Edge trust:** public edges (API gateway / ingress) MAY overwrite client-supplied IDs; internal
  services MUST keep the value they receive.
- **Context:** the ID is stored in `context.Context` via a typed, unexported key and read through
  helpers. Functions take `ctx` as the first parameter so the ID flows automatically.
- **Logging:** every log line produced while handling the request includes `request_id`
  (snake_case, per [ADR backend-013](013-logging.md)). The logger is enriched once in middleware.
- **Response:** the ID is set on the `X-Request-ID` response header for every response and
  included in the body as `meta.requestId` ([ADR backend-025](025-json-response.md)), so clients
  can quote it in bug reports.
- **Propagation:** outbound HTTP/gRPC calls set `X-Request-ID` (gRPC metadata key
  `x-request-id`); messages published to queues carry it as a message attribute/header and
  consumers restore it into `ctx`.
- **Tracing:** W3C `traceparent`/`tracestate` are propagated by OpenTelemetry instrumentation;
  the trace ID is logged as `trace_id`. The request ID and trace ID are different values with
  different purposes (support handle vs. span tree) and both are kept.
- IDs MUST NOT encode user data or secrets, and are unique per request (never reused).

### Context helpers

```go
package requestid

import (
    "context"

    "github.com/google/uuid"
)

const Header = "X-Request-ID"

type ctxKey struct{}

func WithID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, ctxKey{}, id)
}

func FromContext(ctx context.Context) (string, bool) {
    id, ok := ctx.Value(ctxKey{}).(string)
    return id, ok && id != ""
}

func New() string { return uuid.NewString() }

// valid rejects empty, oversized or non-printable values.
func valid(id string) bool {
    if id == "" || len(id) > 128 {
        return false
    }
    for i := 0; i < len(id); i++ {
        if id[i] < 0x21 || id[i] > 0x7e {
            return false
        }
    }
    return true
}
```

### HTTP middleware

The middleware stores the ID and attaches a request-scoped `*slog.Logger` to the context.

```go
func Middleware(base *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            id := r.Header.Get(Header)
            if !valid(id) {
                id = New()
            }
            w.Header().Set(Header, id)

            ctx := WithID(r.Context(), id)
            ctx = logging.WithLogger(ctx, base.With(slog.String("request_id", id)))
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

`logging.WithLogger` / `logging.FromContext` are defined in [ADR backend-013](013-logging.md).

### Outbound propagation

Propagation is done once, in a `http.RoundTripper`, not in each client method:

```go
type propagatingTransport struct{ next http.RoundTripper }

func (t propagatingTransport) RoundTrip(req *http.Request) (*http.Response, error) {
    if id, ok := FromContext(req.Context()); ok && req.Header.Get(Header) == "" {
        req = req.Clone(req.Context())
        req.Header.Set(Header, id)
    }
    return t.next.RoundTrip(req)
}

// Usage: wrap together with OpenTelemetry's transport for traceparent.
client := &http.Client{
    Timeout:   10 * time.Second,
    Transport: propagatingTransport{next: otelhttp.NewTransport(http.DefaultTransport)},
}
```

Callers must build requests with `http.NewRequestWithContext(ctx, ...)` so the ID is available.

### Example log output

```json
{"ts":"2026-12-06T10:00:00.123Z","level":"INFO","msg":"user created","service":"user-api","env":"production","request_id":"550e8400-e29b-41d4-a716-446655440000","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","user_id":"u_123"}
```

## Consequences

### Positive

- One searchable key (`request_id`) ties together logs across all services for one request.
- Customers and support share a concrete handle (`X-Request-ID` / `meta.requestId`).
- Centralized middleware and transport mean handlers and clients get propagation for free.

### Negative / Trade-offs

- Every hop (HTTP, gRPC, queues, background jobs) must propagate explicitly; a missed hop breaks
  the chain.
- Request ID and trace ID coexist, which needs to be explained to new engineers.
- Validation/length limits mean some exotic upstream IDs are replaced.

## Alternatives Considered

- **Multiple accepted header names**: rejected; ambiguous precedence and inconsistent logs.
- **Trace ID only (no request ID)**: trace IDs depend on sampling and tracing being enabled;
  a request ID is always present and cheap.
- **KSUID / custom formats**: no material benefit over UUID for this purpose; UUID is supported by
  every tool we use.

## References

- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [OpenTelemetry Go contrib `otelhttp`](https://pkg.go.dev/go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp)
