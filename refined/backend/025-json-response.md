# ADR backend-025: JSON Response Envelope

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Owner of the "API response body" canonical decision. Related: [ADR backend-001](001-use-camel-case-for-rest-response.md) (field casing), [ADR backend-002](002-correlation-id.md) (request ID), [ADR backend-021](021-validator.md) (validation errors), [ADR backend-028](028-url-query.md) (filtering and pagination parameters), [ADR golang-018](../golang/018-errors-management.md) (Go errors), [ADR database-011](../database/011-idempotency.md) (idempotency errors)

## Context

Clients of our REST APIs (web, mobile, other services) need one predictable shape for every
response so they can write a single decoder, a single error handler and a single paginator.
Without a standard, each endpoint invents its own error format, pagination metadata is ad hoc,
and strongly typed clients have to special-case every route.

The original ADR proposed an envelope but had loose ends: the request ID was regenerated inside
the response builder (breaking correlation), errors were compared with `==` instead of
`errors.Is`, `chi` was used without being imported, and sibling ADRs (028, 031, 032, 033) still
returned ad-hoc bodies such as `{"error": "..."}` or snake_case pagination fields. This revision
is the single authoritative definition.

## Decision

Every JSON response body from a public or internal REST API uses one envelope with four
top-level members: `data`, `error`, `meta` and (for collections) `pagination`. All field names are
`camelCase` (ADR backend-001). Cursor pagination is the default.

```json5
{
  "data": { /* resource, array of resources, or null on error */ },
  "error": {                  // omitted (or null) on success
    "code": "USER_NOT_FOUND", // SCREAMING_SNAKE_CASE, stable, machine-readable
    "message": "User not found", // human-readable, safe to show, no internals
    "details": {}             // optional, code-specific structured context
  },
  "meta": {
    "requestId": "0b6c1f5e-6c1e-4f43-9a55-2f0f3b5c9e1d", // same value as X-Request-ID
    "timestamp": "2026-12-06T10:30:45Z"                  // RFC 3339, UTC
  },
  "pagination": {             // only on collection endpoints
    "nextCursor": "eyJpZCI6Mn0",
    "hasNextPage": true,
    "prevCursor": "",         // optional
    "hasPrevPage": false,     // optional
    "totalCount": 50          // optional, only when cheap to compute
  }
}
```

### Rules

1. **Shape**
   - `data` MUST be present. It is the resource (object), the collection (array) or `null` on error.
   - `error` MUST be omitted (or `null`) on success and MUST be present on every non-2xx response.
   - `meta.requestId` MUST equal the request's `X-Request-ID` taken from `context.Context`
     (ADR backend-002). The response layer never generates its own ID.
   - `meta` MAY carry additional keys (for example `apiVersion`, `deprecation`); clients MUST ignore
     unknown keys.
   - `pagination` MUST be present on collection endpoints and absent elsewhere.
2. **Errors**
   - `error.code` is `SCREAMING_SNAKE_CASE` and part of the API contract; never change the meaning of
     an existing code. Domain errors are mapped to codes and HTTP statuses **only in the transport
     layer** using `errors.Is` / `errors.As` (ADR golang-018).
   - `error.message` MUST NOT contain stack traces, SQL, internal hostnames or secrets. Unexpected
     errors are logged once with `request_id` (ADR backend-013) and returned as `INTERNAL_ERROR`.
   - The HTTP status code is authoritative; `error.code` refines it.
3. **Validation errors** use code `VALIDATION_ERROR`, status `400`, and
   `details.validationErrors`: an object mapping each field name (as it appears in the request,
   `camelCase`) to a list of messages. This is the shape produced by
   [ADR backend-021](021-validator.md).
4. **Pagination**
   - Default is cursor pagination: request `?cursor=<opaque>&limit=<n>` (ADR backend-028),
     response `pagination.nextCursor` + `pagination.hasNextPage`.
   - Cursors are opaque, URL-safe base64; clients MUST NOT parse them.
   - `totalCount` is optional and SHOULD be omitted when it requires a full count on a large table.
   - Offset pagination (`page`, `limit`) is allowed only for small, bounded admin datasets; it
     uses the same `pagination` object plus `page` and `limit` fields.
5. **Not enveloped:** `204 No Content`, file downloads/streams, health probes
   (`/livez`, `/readyz`, ADR backend-005), Prometheus `/metrics`, and payloads whose format is
   defined by an external standard (for example outbound webhook events, ADR backend-033).
6. **Content type** is `application/json; charset=utf-8`.

### Error code registry (baseline)

| Code | HTTP | Meaning |
|---|---|---|
| `BAD_REQUEST` | 400 | Malformed request (invalid JSON, wrong types) |
| `VALIDATION_ERROR` | 400 | Well-formed request failed validation |
| `UNAUTHORIZED` | 401 | Missing/invalid credentials |
| `TOKEN_EXPIRED` | 401 | Access token expired; client should refresh (ADR backend-034) |
| `FORBIDDEN` | 403 | Authenticated but not allowed |
| `NOT_FOUND` | 404 | Resource does not exist (or is hidden) |
| `CONFLICT` | 409 | State conflict, e.g. unique violation |
| `IDEMPOTENCY_KEY_MISMATCH` | 422 | Same `Idempotency-Key`, different payload (ADR database-011) |
| `RATE_LIMITED` | 429 | Rate limit exceeded; `Retry-After` and `RateLimit-*` headers set (ADR backend-004) |
| `INTERNAL_ERROR` | 500 | Unexpected failure |
| `SERVICE_UNAVAILABLE` | 503 | Dependency down / load shedding |
| `TIMEOUT` | 504 | Upstream deadline exceeded |

Services add domain codes (`USER_NOT_FOUND`, `EMAIL_ALREADY_EXISTS`, `INSUFFICIENT_FUNDS`) that map
to one of the statuses above.

### Go implementation

```go
package response

import (
	"encoding/json"
	"log/slog"
	"net/http"
	"time"

	"example.com/platform/requestid"
)

type Envelope struct {
	Data       any         `json:"data"`
	Error      *Error      `json:"error,omitempty"`
	Meta       Meta        `json:"meta"`
	Pagination *Pagination `json:"pagination,omitempty"`
}

type Error struct {
	Code    string `json:"code"`
	Message string `json:"message"`
	Details any    `json:"details,omitempty"`
}

type Meta struct {
	RequestID string `json:"requestId"`
	Timestamp string `json:"timestamp"`
}

type Pagination struct {
	NextCursor  string `json:"nextCursor,omitempty"`
	HasNextPage bool   `json:"hasNextPage"`
	PrevCursor  string `json:"prevCursor,omitempty"`
	HasPrevPage bool   `json:"hasPrevPage,omitempty"`
	TotalCount  *int64 `json:"totalCount,omitempty"`
}

func meta(r *http.Request) Meta {
	id, _ := requestid.FromContext(r.Context())
	return Meta{RequestID: id, Timestamp: time.Now().UTC().Format(time.RFC3339)}
}

func write(w http.ResponseWriter, r *http.Request, status int, env Envelope) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(env); err != nil {
		slog.ErrorContext(r.Context(), "encode response", "error", err)
	}
}

func OK(w http.ResponseWriter, r *http.Request, status int, data any) {
	write(w, r, status, Envelope{Data: data, Meta: meta(r)})
}

func List(w http.ResponseWriter, r *http.Request, data any, p Pagination) {
	write(w, r, http.StatusOK, Envelope{Data: data, Meta: meta(r), Pagination: &p})
}

func Fail(w http.ResponseWriter, r *http.Request, status int, code, msg string, details any) {
	write(w, r, status, Envelope{
		Data:  nil,
		Error: &Error{Code: code, Message: msg, Details: details},
		Meta:  meta(r),
	})
}

func ValidationFailed(w http.ResponseWriter, r *http.Request, fields map[string][]string) {
	Fail(w, r, http.StatusBadRequest, "VALIDATION_ERROR", "Request validation failed",
		map[string]any{"validationErrors": fields})
}
```

Mapping domain errors in the handler (transport layer only):

```go
func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
	user, err := h.users.Get(r.Context(), r.PathValue("id"))
	switch {
	case err == nil:
		response.OK(w, r, http.StatusOK, user)
	case errors.Is(err, domain.ErrUserNotFound):
		response.Fail(w, r, http.StatusNotFound, "USER_NOT_FOUND", "User not found", nil)
	default:
		slog.ErrorContext(r.Context(), "get user", "error", err)
		response.Fail(w, r, http.StatusInternalServerError, "INTERNAL_ERROR",
			"An internal error occurred", nil)
	}
}
```

### Examples

Success:

```json
{
  "data": { "id": "u_123", "name": "John Doe", "email": "john@example.com", "createdAt": "2026-01-15T10:30:00Z" },
  "meta": { "requestId": "550e8400-e29b-41d4-a716-446655440000", "timestamp": "2026-01-15T10:30:45Z" }
}
```

Validation error:

```json
{
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": { "validationErrors": { "name": ["is required"], "email": ["must be a valid email"] } }
  },
  "meta": { "requestId": "550e8400-e29b-41d4-a716-446655440000", "timestamp": "2026-01-15T10:30:45Z" }
}
```

Collection:

```json
{
  "data": [{ "id": "u_1", "name": "John Doe" }, { "id": "u_2", "name": "Jane Smith" }],
  "meta": { "requestId": "550e8400-e29b-41d4-a716-446655440000", "timestamp": "2026-01-15T10:30:45Z" },
  "pagination": { "nextCursor": "eyJpZCI6InVfMiJ9", "hasNextPage": true }
}
```

## Consequences

### Positive

- One decoder, one error handler and one paginator per client, generated clients stay simple.
- Every response carries the request ID, so support can jump straight to logs and traces.
- Stable error codes let clients branch on `error.code` instead of parsing messages.

### Negative / Trade-offs

- A few dozen bytes of overhead per response.
- Changing the envelope is a breaking change for every client; it is versioned with the API.
- Simple endpoints carry structure they do not strictly need.

## Alternatives Considered

- **Bare resources plus RFC 9457 problem details for errors** — standard and light, but gives
  success and error different shapes and no home for pagination/meta. Rejected for consistency
  across our clients.
- **Type-keyed bodies** (`{"type": "user", "user": {...}}`) — needs per-entity handling, harder
  for generic clients. Rejected.
- **Offset pagination by default** — unstable under concurrent writes and slow on deep pages.
  Kept only for small admin datasets.
