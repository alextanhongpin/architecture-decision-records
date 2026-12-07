# ADR golang-048: Logging Errors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-013](../backend/013-logging.md), [ADR golang-018](018-errors-management.md), [ADR golang-038](038-use-strict-layering.md), [ADR backend-002](../backend/002-use-correlation-id.md)

## Context

In Go, errors are returned as values and propagated up the call stack. At every level we can either
log the error where it happens or return it to the caller. Doing both produces the same failure
logged three or four times at different layers, with no single line holding the full picture, and
inflates log volume. Doing neither loses errors.

The original draft proposed logging in the application service layer so we know which step failed.
That conflicts with our canonical logging rule (log an error once, at the boundary that handles it,
[ADR backend-013](../backend/013-logging.md)), because the application service usually returns the
error to the transport layer, which then has to log it again to record the request outcome.

This ADR is the Go-specific owner of the logging rules in backend-013.

## Decision

**An error is either returned (wrapped with context) or handled; it is logged only where it is
handled.** Logging uses `log/slog` with a JSON handler and the standard keys.

Rules:

1. Code that returns an error MUST NOT log it. Instead it wraps it with the operation that failed,
   using `%w` ([ADR golang-018](018-errors-management.md)):

   ```go
   if err := uc.payments.Charge(ctx, order); err != nil {
       return fmt.Errorf("place order %s: charge payment: %w", order.ID, err)
   }
   ```

   The application service therefore still tells us *which step failed* – through the wrapped
   message, not through its own log line.
2. The error is logged exactly once, at the **boundary that handles it** – the place that does not
   return it further:
   - HTTP/gRPC: the error-handling middleware or handler that maps the error to a response;
   - background jobs and consumers: the worker loop that acks/retries the message;
   - `main`/CLI commands: before exiting non-zero;
   - any code that deliberately swallows an error or falls back
     ([ADR golang-061](061-fallback-pattern.md)) – it logs at `WARN` because it handled the error.
3. Libraries MUST NOT log; they return errors. If a library needs to report non-fatal events, it
   accepts an optional `*slog.Logger` or an `OnError` callback from the caller.
4. Level: expected client errors (validation, not found, conflict → 4xx) are logged at `INFO` or not
   at all; unexpected failures (5xx, failed jobs) at `ERROR`; handled degradations at `WARN`.
5. Log keys are `snake_case`. Every error log line MUST carry the standard keys `ts, level, msg,
   service, env, request_id, trace_id, error`, plus `version` (build version, to tell whether an
   error is specific to a release). `request_id` comes from the `X-Request-ID` propagated through
   `context.Context` ([ADR backend-002](../backend/002-use-correlation-id.md)); use the
   `*Context` slog methods so a context-aware handler can add it.
6. Stack traces SHOULD be attached for unexpected errors only (key `stack_trace`), e.g. by capturing
   the stack in the boundary middleware for 5xx/panics; they are not added to every wrapped error.
7. Never log secrets or PII, including inside error messages and wrapped payloads.

```go
// Boundary: HTTP error middleware. Logs once, maps to the response envelope.
func (h *Handler) fail(w http.ResponseWriter, r *http.Request, err error) {
    status, code := toHTTP(err) // transport-layer mapping, golang-018
    level := slog.LevelInfo
    if status >= 500 {
        level = slog.LevelError
    }
    h.logger.Log(r.Context(), level, "request failed",
        "error", err,
        "status", status,
        "code", code,
        "method", r.Method,
        "path", r.URL.Path,
    )
    writeError(w, r, status, code) // {"data": null, "error": {...}, "meta": {"requestId": ...}}
}
```

```go
// Logger setup in main: JSON, standard static keys.
logger := slog.New(requestContextHandler{slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    ReplaceAttr: renameTimeToTS, // "time" -> "ts"
})}).With("service", cfg.Service, "env", cfg.Env, "version", buildVersion)
```

## Consequences

### Positive

- One log line per failure, containing the full wrapped chain and the request context.
- Lower log volume and cost; easier alerting on error rates.
- Libraries stay free of logging dependencies and policies.

### Negative / Trade-offs

- Developers must wrap errors with meaningful context consistently; a bare `return err` loses the
  step information that a local log line used to provide.
- Errors swallowed without logging are a risk; reviews must check that every handled error is logged.

## Alternatives Considered

- **Log in the application service (original draft):** rejected; leads to duplicate logs once the
  transport layer logs the request outcome.
- **Log at every layer ("log and return"):** rejected; duplicates and noise.
