# ADR backend-013: Structured Logging

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-002](002-correlation-id.md) (request ID), [ADR backend-012](012-use-metrics.md) (metrics), [ADR backend-010](010-config.md) (config); golang-048 (Go logging of errors) and golang-004 align with this ADR

## Context

Logs are our primary tool for explaining individual failures. Unstructured text cannot be
queried reliably, inconsistent field names across services break cross-service searches, and
careless logging leaks secrets and personal data or drowns signal in noise (the same error
logged at every layer).

The original ADR built a custom asynchronous logger that silently dropped entries when its
channel was full, raced on its statistics, never flushed on shutdown, and wrote files with
rotation. It also introduced a `correlation_id` (from `X-Correlation-ID`) alongside
`request_id`, used `timestamp`/`message` keys, and logged both "request started" and "request
completed". This revision is the canonical logging decision.

## Decision

All services emit **structured JSON logs, one object per line, to stdout**. Go services use the
standard library **`log/slog`** with `slog.JSONHandler`. The platform's log agent ships stdout to
the central store.

### Standard keys

Keys are `snake_case`. Every line carries:

| Key | Meaning |
|---|---|
| `ts` | RFC 3339 timestamp, UTC, millisecond precision |
| `level` | `DEBUG`, `INFO`, `WARN`, `ERROR` |
| `msg` | Short, constant, human-readable message (no interpolated values) |
| `service` | Service name |
| `env` | `development`, `staging`, `production` |
| `request_id` | From [ADR backend-002](002-correlation-id.md), when in a request/message context |
| `trace_id` | W3C trace ID, when tracing is active |
| `error` | Error string, on lines reporting an error |

`version` (build version) is added as a base attribute. Additional context uses `snake_case`
keys (`user_id`, `order_id`, `duration_ms`, `status_code`). There is no `correlation_id`.

### Rules

- **Library:** `log/slog` only; no zerolog/logrus/custom loggers in new code. No async or
  buffered wrappers that can drop logs — stdout writes are fast enough and the agent buffers.
- **Output:** stdout only. No log files, no rotation in the app (12-factor).
- **Levels:** `ERROR` = needs attention (a request or job failed unexpectedly); `WARN` =
  degraded but handled (fallback used, retry exhausted for optional work); `INFO` = significant
  lifecycle and business events; `DEBUG` = disabled in production by default. Level comes from
  `LOG_LEVEL` ([ADR backend-010](010-config.md)).
- **Log an error once**, at the boundary that handles it (HTTP handler, job runner, consumer).
  Lower layers wrap with `%w` and return; libraries never log.
- **Context:** loggers are request-scoped via `context.Context` (middleware adds `request_id`);
  use the `*Context` methods (`InfoContext`) so handlers can add `trace_id`.
- **One access log line per request**, written after completion: `method`, `route`,
  `status_code`, `duration_ms`, `bytes`. Health probes are not logged.
- **Never log secrets or PII**: passwords, tokens, API keys, authorization headers, full card
  numbers, emails, phone numbers, addresses, request/response bodies of sensitive endpoints.
  Opaque internal IDs (`user_id`) are allowed. Protection is by construction — sensitive types
  implement `slog.LogValuer` returning `[REDACTED]`, and a `ReplaceAttr` hook redacts known keys
  (`password`, `token`, `authorization`, `secret`, `api_key`) as a safety net. Regex scanning of
  values is not relied upon.
- **Stack traces** only for panics and unexpected `ERROR`s, under key `stack`.
- **Volume:** high-frequency `DEBUG`/`INFO` paths are sampled or removed; rates and latencies
  belong in metrics ([ADR backend-012](012-use-metrics.md)), not per-call log lines.
- **Retention:** 30 days hot in the log store by default; longer only for audit logs, which are a
  separate stream.
- **Local development** MAY use `LOG_FORMAT=text`; everything else uses JSON.

### Setup

```go
package logging

func New(service, env, version string, cfg config.LogConfig) *slog.Logger {
    var level slog.Level
    _ = level.UnmarshalText([]byte(cfg.Level)) // validated at config load

    opts := &slog.HandlerOptions{
        Level: level,
        ReplaceAttr: func(groups []string, a slog.Attr) slog.Attr {
            switch a.Key {
            case slog.TimeKey:
                return slog.String("ts", a.Value.Time().UTC().Format("2006-01-02T15:04:05.000Z07:00"))
            case slog.MessageKey:
                a.Key = "msg"
            case "password", "token", "authorization", "secret", "api_key":
                return slog.String(a.Key, "[REDACTED]")
            }
            return a
        },
    }
    var h slog.Handler = slog.NewJSONHandler(os.Stdout, opts)
    if cfg.Format == "text" {
        h = slog.NewTextHandler(os.Stdout, opts)
    }
    return slog.New(h).With(
        slog.String("service", service),
        slog.String("env", env),
        slog.String("version", version),
    )
}

type ctxKey struct{}

func WithLogger(ctx context.Context, l *slog.Logger) context.Context {
    return context.WithValue(ctx, ctxKey{}, l)
}

func FromContext(ctx context.Context) *slog.Logger {
    if l, ok := ctx.Value(ctxKey{}).(*slog.Logger); ok {
        return l
    }
    return slog.Default()
}
```

The request-ID middleware ([ADR backend-002](002-correlation-id.md)) stores
`base.With("request_id", id)` with `WithLogger`. A tracing-aware handler wrapper adds `trace_id`
from the span in `ctx`.

### Access log middleware

```go
func AccessLog(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rw := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
        next.ServeHTTP(rw, r)
        logging.FromContext(r.Context()).InfoContext(r.Context(), "http request",
            slog.String("method", r.Method),
            slog.String("route", r.Pattern),
            slog.Int("status_code", rw.status),
            slog.Int64("duration_ms", time.Since(start).Milliseconds()),
            slog.Int64("bytes", rw.bytes),
        )
    })
}
```

### Logging an error once

```go
// repository: wrap, do not log
return fmt.Errorf("insert order %s: %w", o.ID, err)

// handler: the boundary that decides the response logs it
logging.FromContext(ctx).ErrorContext(ctx, "create order failed",
    slog.String("order_id", o.ID), slog.Any("error", err))
```

### Example line

```json
{"ts":"2026-12-06T10:00:00.123Z","level":"ERROR","msg":"create order failed","service":"order-api","env":"production","version":"1.8.0","request_id":"550e8400-e29b-41d4-a716-446655440000","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","order_id":"ord_42","error":"insert order ord_42: connection refused"}
```

## Consequences

### Positive

- One schema across services: search by `request_id`, `service`, `level` everywhere.
- Standard library logger, no custom buffering bugs, no lost logs on shutdown.
- Fewer duplicate error lines and lower log volume and cost.
- Secrets/PII protection is part of the types, not an afterthought.

### Negative / Trade-offs

- JSON is less pleasant to read raw locally (text format available for development).
- Redaction by construction requires discipline when adding new sensitive types.
- Removing per-call debug logs means relying on metrics and traces for some investigations.

## Alternatives Considered

- **zerolog / zap**: slightly faster, but `slog` is standard, fast enough and interoperable.
- **Asynchronous in-app batching**: risks dropping or losing logs on crash for negligible gain.
- **Separate `correlation_id`**: redundant with `request_id` plus `trace_id`.

## References

- [`log/slog`](https://pkg.go.dev/log/slog)
- [The Twelve-Factor App: Logs](https://12factor.net/logs)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
