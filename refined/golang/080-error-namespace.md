# ADR golang-080: Error Namespaces

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-018](018-errors-management.md) (error codes, owner), [ADR golang-078](078-error-tags.md), [ADR backend-013](../backend/013-logging.md), [ADR golang-048](048-logging-errors.md)

## Context

Once several services and shared libraries use the same error convention, identical codes
appear in aggregated logs with different meanings:

```
code: USER_NOT_FOUND  msg: User does not exist        (from authsvc)
code: USER_NOT_FOUND  msg: User may have been deleted (from the shared core library)
```

The original note proposed embedding a namespace into the code itself, e.g.
`authsvc.user/not_found` and `core.user/not_found`. That conflicts with golang-018: error codes
are `SCREAMING_SNAKE_CASE`, are part of the public API contract, and must not change when code
moves between services or libraries. The note also asked for the app version to be logged.

## Decision

Error **codes stay `SCREAMING_SNAKE_CASE`** and carry no namespace. The **origin** is recorded
as a separate structured field, **`error_namespace`**, in the form `<service-or-module>.<package>`
(e.g. `authsvc.user`, `core.user`). It is attached when the error is defined and logged at the
boundary together with the standard `service` key and `version`.

Rules:

- Each package that defines coded errors declares its namespace once, as a constant, and
  passes it when constructing its errors (golang-018's error type gets a `Namespace` field).
- The namespace is lowercase, dot-separated, and uses the Go module/service short name plus
  the package name. It MUST NOT include environment or version.
- Logs at the error-handling boundary MUST include `code`, `error_namespace`, `service`
  and `version` (build version injected via `-ldflags` or `debug.ReadBuildInfo`). The base
  logger adds `service` and `version` once, at startup.
- API responses expose only `error.code` and `error.message`. The namespace is internal
  diagnostic information and MUST NOT appear in responses.
- When a library error is wrapped by a service, the innermost coded error keeps its namespace.
  The service may map it to its own code at its boundary.

```go
package user

const Namespace = "authsvc.user"

var ErrNotFound = apperr.New("USER_NOT_FOUND", "user does not exist", apperr.ErrNotFound).In(Namespace)

// boundary
var appErr *apperr.Error
if errors.As(err, &appErr) {
	logger.ErrorContext(ctx, "request failed",
		"error", err, "code", appErr.Code, "error_namespace", appErr.Namespace)
}
// base logger: slog.New(h).With("service", "authsvc", "env", env, "version", buildVersion)
```

(`errors` here is the project error package from golang-018, which re-exports `Is/As`. `In` sets the `Namespace` field.)

## Consequences

### Positive
- Codes remain stable, and clients can switch on them. The origin is still unambiguous in logs.
- Logs can be filtered by namespace and by version, so a regression can be traced to a release.

### Negative / Trade-offs
- One more field to populate when defining errors.
- The namespace is only as reliable as the package author's constant.

## Alternatives Considered
- **Namespace inside the code** (`authsvc.user/not_found`, the original proposal): breaks the
  `SCREAMING_SNAKE_CASE` code convention and couples API contracts to code location.
- **Rely on stack traces:** noisy, and not available for errors from other services.
