# ADR golang-018: Error Management

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Supersedes golang-001 (Use Centralized Errors, merged here). Owner of the "Errors (Go)" canonical decision. Related: [ADR golang-048](048-logging-errors.md), [ADR golang-064](064-wrapping-errors.md), [ADR golang-066](066-validation-errors.md), [ADR golang-071](071-errors-passing-data.md), [ADR backend-025](../backend/025-json-response.md)

## Context

Error handling determines how debuggable a service is and how predictable its API is for clients.
Two earlier ADRs pulled in opposite directions:

- **golang-001** (centralized errors, already deprecated) concluded that a single global errors
  package creates tight coupling, import cycles and context-free errors, and recommended
  per-package sentinel and typed errors with wrapping.
- **golang-018** (original) then introduced exactly such a central framework: one `errors`
  package (shadowing the standard library) with a fat `Error` struct holding HTTP status, stack
  trace, request ID, user ID, timestamps and translations. It mapped codes to HTTP statuses inside
  the domain error, mutated shared sentinel errors via `WithDetail` (a data race and a leak of
  details across requests), used type assertions instead of `errors.As`, logged through a custom
  logger, and returned a response body that did not match our API envelope.

This ADR merges both into one standard consistent with the canonical decisions: sentinel/typed
domain errors, `%w` wrapping, `errors.Is/As`, HTTP mapping at the transport layer only, and
`SCREAMING_SNAKE_CASE` error codes.

## Decision

Errors are defined by the package that owns the failure, propagated with context via `%w`, inspected
with `errors.Is/As`, and translated to protocol responses only at the transport boundary, where
they are also logged once.

### Rules

**Defining errors**

- Each domain/package defines its own errors next to the code that returns them. There is no
  global application errors package and no package named `errors`.
- Use **sentinel errors** (`var ErrNotFound = errors.New("user: not found")`) for conditions callers
  branch on; prefix messages with the package name.
- Use **typed errors** (structs implementing `error`, pointer receivers) when callers need data
  (e.g. `*ValidationError` with field errors, `*RetryAfterError` with a duration). Typed errors
  that wrap a cause implement `Unwrap`.
- Sentinels are immutable. Never attach request-specific data to a sentinel; wrap it instead:
  `fmt.Errorf("%w: id=%s", ErrNotFound, id)`.
- Do not export error *strings* as API; callers MUST NOT match on `err.Error()`.

**Categorizing errors**

- Cross-cutting categories that the transport layer needs (not found, conflict, validation,
  unauthorized, forbidden, unavailable, rate limited) are expressed by a small `apperr` kind
  package containing **only** category sentinels and an optional `Code` type — no HTTP, no
  logging. Domain sentinels wrap a category:
  `var ErrUserNotFound = fmt.Errorf("user: not found: %w", apperr.ErrNotFound)`.
- Alternatively a typed error may implement a behavior interface (`interface{ Temporary() bool }`)
  checked with `errors.As`; we prefer category sentinels for consistency.
- Error codes are `SCREAMING_SNAKE_CASE` strings (`USER_NOT_FOUND`, `VALIDATION_ERROR`). Codes
  MAY be namespaced by service for cross-service logs (see ADR golang-080).

- Errors that need a stable code use the small `apperr.Error` type: `apperr.New(code, msg)`
  creates it, it wraps a category sentinel, and it has an optional `Namespace` field (the service
  or library that owns the error, e.g. `authsvc.user`) set with `In(ns)`, which returns a copy so
  shared sentinels are never mutated. The namespace is logged as `error_namespace`
  ([ADR golang-080](080-error-namespace.md)) and never appears in API responses.

**Common error code catalog** (shared across services; domain-specific codes are added per service)

| Code | HTTP | Meaning |
|---|---|---|
| `VALIDATION_ERROR` | 422 | Request body/params invalid; `details` lists field errors |
| `UNAUTHORIZED` | 401 | Missing/invalid credentials |
| `FORBIDDEN` | 403 | Authenticated but not allowed |
| `NOT_FOUND` | 404 | Resource does not exist |
| `CONFLICT` | 409 | Uniqueness or state conflict |
| `VERSION_CONFLICT` | 409 | Optimistic-lock version mismatch |
| `STATE_CONFLICT` | 409 | Concurrent state change (ADR golang-013) |
| `INVALID_STATE_TRANSITION` | 422 | Transition not allowed (ADR golang-013) |
| `PRECONDITION_REQUIRED` | 428 | `If-Match`/version required but missing |
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | `Idempotency-Key` header missing on an endpoint that requires it |
| `IDEMPOTENCY_KEY_MISMATCH` | 422 | Same key reused with a different payload |
| `IDEMPOTENCY_REQUEST_IN_PROGRESS` | 409 | Original request with this key still running (`Retry-After`) |
| `RATE_LIMITED` | 429 | Rate limit exceeded (`Retry-After`) |
| `TIMEOUT` | 503 | Our own deadline exceeded (ADR golang-007) |
| `UNAVAILABLE` | 503 | Dependency unavailable |
| `INTERNAL_ERROR` | 500 | Anything unmapped |

**Propagating errors**

- Wrap with context at each layer that adds information: `fmt.Errorf("get profile %s: %w", id, err)`.
  Do not wrap with the same message twice; do not use `%v` when the cause must remain inspectable.
- Use `errors.Join` to aggregate independent errors (e.g. closing several resources, batch
  validation).
- Translate infrastructure errors at the boundary that understands them: repositories turn
  `sql.ErrNoRows` into domain `ErrNotFound`; API adapters turn vendor `404` into domain errors.
- Do not log and return. The boundary that handles the error logs it once
  ([ADR golang-048](048-logging-errors.md)).
- Library-specific rules for sentinel wrapping (e.g. retry abort) follow
  [ADR golang-064](064-wrapping-errors.md).

**Transport mapping**

- Only the transport layer (HTTP handler middleware, gRPC interceptor) maps errors to status
  codes and response bodies. Domain errors do not know their HTTP status.
- HTTP error bodies use the canonical envelope ([ADR backend-025](../backend/025-json-response.md)):
  `{"data": null, "error": {"code", "message", "details"}, "meta": {"requestId"}}` with
  `camelCase` fields.
- Unknown errors map to `500 INTERNAL_ERROR` with a generic message; internal details never leak
  to clients.
- User-facing localization, if needed, is done by the transport layer from the error code; domain
  errors carry no translated text.
- Stack traces are not captured on every error. Panics are recovered by middleware and logged with
  a stack; for hard-to-trace errors, add context via wrapping rather than stack capture.

### Defining errors in a domain package

```go
package user

var (
	ErrNotFound      = fmt.Errorf("user: not found: %w", apperr.ErrNotFound)
	ErrAlreadyExists = fmt.Errorf("user: already exists: %w", apperr.ErrConflict)
	ErrDeactivated   = fmt.Errorf("user: deactivated: %w", apperr.ErrForbidden)
)
```

```go
package apperr

// Category sentinels. No HTTP, no logging.
var (
	ErrNotFound     = errors.New("not found")
	ErrConflict     = errors.New("conflict")
	ErrValidation   = errors.New("validation failed")
	ErrUnauthorized = errors.New("unauthorized")
	ErrForbidden    = errors.New("forbidden")
	ErrUnavailable  = errors.New("unavailable")
	ErrRateLimited  = errors.New("rate limited")
)

type Code string

// Error is a coded error. Namespace is for logs only (error_namespace), never sent to clients.
type Error struct {
	Code      Code
	Message   string
	Namespace string
	Kind      error // category sentinel, e.g. ErrNotFound
}

func New(code Code, msg string, kind error) *Error { return &Error{Code: code, Message: msg, Kind: kind} }

func (e *Error) Error() string { return string(e.Code) + ": " + e.Message }
func (e *Error) Unwrap() error { return e.Kind }

// Is matches another *Error by code, so a namespaced copy still matches its sentinel.
func (e *Error) Is(target error) bool {
	t, ok := target.(*Error)
	return ok && t.Code == e.Code
}

// In returns a copy with the namespace set; the receiver is not modified.
func (e *Error) In(ns string) *Error { c := *e; c.Namespace = ns; return &c }

// FieldError and ValidationError carry per-field details (see ADR golang-066).
type FieldError struct {
	Field   string `json:"field"`
	Code    string `json:"code"`
	Message string `json:"message"`
}

type ValidationError struct{ Fields []FieldError }

func (e *ValidationError) Error() string { return fmt.Sprintf("validation failed: %d field(s)", len(e.Fields)) }
func (e *ValidationError) Unwrap() error { return ErrValidation }
```

### Translating infrastructure errors

```go
func (r *UserRepository) GetByID(ctx context.Context, id string) (*user.User, error) {
	var u user.User
	err := r.conn(ctx).QueryRowContext(ctx, `SELECT id, email FROM users WHERE id = $1`, id).Scan(&u.ID, &u.Email)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, fmt.Errorf("%w: id=%s", user.ErrNotFound, id)
	}
	if err != nil {
		return nil, fmt.Errorf("get user %s: %w", id, err)
	}
	return &u, nil
}
```

### Transport mapping (single place)

```go
type errorBody struct {
	Data  any       `json:"data"`
	Error *apiError `json:"error"`
	Meta  meta      `json:"meta"`
}

type apiError struct {
	Code    string `json:"code"`
	Message string `json:"message"`
	Details any    `json:"details,omitempty"`
}

type meta struct {
	RequestID string `json:"requestId"`
}

func toHTTP(err error) (int, apiError) {
	var ve *apperr.ValidationError
	switch {
	case errors.As(err, &ve):
		return http.StatusUnprocessableEntity, apiError{Code: "VALIDATION_ERROR", Message: "request is invalid", Details: ve.Fields}
	case errors.Is(err, apperr.ErrNotFound):
		return http.StatusNotFound, apiError{Code: "NOT_FOUND", Message: "resource not found"}
	case errors.Is(err, apperr.ErrConflict):
		return http.StatusConflict, apiError{Code: "CONFLICT", Message: "resource conflict"}
	case errors.Is(err, apperr.ErrUnauthorized):
		return http.StatusUnauthorized, apiError{Code: "UNAUTHORIZED", Message: "authentication required"}
	case errors.Is(err, apperr.ErrForbidden):
		return http.StatusForbidden, apiError{Code: "FORBIDDEN", Message: "not allowed"}
	case errors.Is(err, apperr.ErrRateLimited):
		return http.StatusTooManyRequests, apiError{Code: "RATE_LIMITED", Message: "too many requests"}
	case errors.Is(err, apperr.ErrUnavailable), errors.Is(err, context.DeadlineExceeded):
		return http.StatusServiceUnavailable, apiError{Code: "UNAVAILABLE", Message: "try again later"}
	default:
		return http.StatusInternalServerError, apiError{Code: "INTERNAL_ERROR", Message: "internal error"}
	}
}

func WriteError(w http.ResponseWriter, r *http.Request, logger *slog.Logger, err error) {
	status, body := toHTTP(err)
	level := slog.LevelWarn
	if status >= 500 {
		level = slog.LevelError
	}
	attrs := []any{"error", err, "status", status, "code", body.Code}
	var ae *apperr.Error
	if errors.As(err, &ae) && ae.Namespace != "" {
		attrs = append(attrs, "error_namespace", ae.Namespace) // logs only
	}
	logger.Log(r.Context(), level, "request failed", attrs...)

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(errorBody{Error: &body, Meta: meta{RequestID: requestid.From(r.Context())}})
}
```

More specific domain codes (e.g. `USER_DEACTIVATED`) can be added by checking domain sentinels
before the category cases.

### Testing

Tests assert with `errors.Is` / `errors.As`, never on message strings:

```go
func TestCreateUser_Duplicate(t *testing.T) {
	_, err := svc.CreateUser(ctx, req)
	require.ErrorIs(t, err, user.ErrAlreadyExists)
	require.ErrorIs(t, err, apperr.ErrConflict)
}

func TestCreateUser_Invalid(t *testing.T) {
	_, err := svc.CreateUser(ctx, CreateUserRequest{Email: "nope"})
	var ve *apperr.ValidationError
	require.ErrorAs(t, err, &ve)
	assert.Equal(t, "email", ve.Fields[0].Field)
}
```

### Migration from centralized errors

1. Move each error from the central package to the domain package that returns it.
2. Wrap a category sentinel where the transport layer needs one.
3. Replace `err == X`, type assertions and string matching with `errors.Is/As`.
4. Delete HTTP status, logging and translation fields from error types; move them to the
   transport mapper.
5. Delete the central package.

## Consequences

### Positive
- Errors carry domain meaning and context, and packages stay decoupled (no import cycles).
- A single mapping function makes API error responses consistent with the envelope.
- `errors.Is/As` keeps checks robust to added wrapping.
- No shared mutable error state; safe under concurrency.

### Negative / Trade-offs
- Some duplication of similar sentinels across packages.
- Developers must remember to wrap category sentinels for errors that need a specific status.
- No automatic stack traces; context comes from wrap messages and request IDs.

## Alternatives Considered
- **Central errors package with rich error struct** (original golang-018) — couples all
  packages, mixes transport concerns into the domain, and invites mutation of shared sentinels.
  Rejected.
- **Error codes only (no sentinels)** — loses `errors.Is` composability.
- **Third-party error libraries with stack traces** (`pkg/errors`) — superseded by standard-library
  wrapping.

## References
- [Working with errors in Go 1.13](https://go.dev/blog/go1.13-errors)
- [errors package](https://pkg.go.dev/errors)
- Dave Cheney, [Don't just check errors, handle them gracefully](https://dave.cheney.net/2016/04/27/dont-just-check-errors-handle-them-gracefully)
