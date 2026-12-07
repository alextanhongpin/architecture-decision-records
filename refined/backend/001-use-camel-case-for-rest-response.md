# ADR backend-001: Use camelCase for REST Request and Response Fields

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-025](025-json-response.md) (response envelope), [ADR backend-013](013-logging.md) (log keys)

## Context

Our REST APIs are consumed mostly by JavaScript/TypeScript clients and sit next to GraphQL APIs
that already use camelCase. Mixing `snake_case` and `camelCase` forces every client to maintain
conversion layers, causes subtle bugs (`user_id` vs `userId` both present), and makes contracts
inconsistent between services.

Other naming domains have their own established conventions (SQL columns, environment variables,
structured log keys) and should not be forced into the API convention.

## Decision

All field names that cross the REST API boundary use **`camelCase`**. This is the canonical casing
for every service.

Rules:

- JSON response bodies MUST use `camelCase` keys, including the envelope fields defined in
  [ADR backend-025](025-json-response.md) (`data`, `error`, `meta.requestId`,
  `pagination.nextCursor`, `pagination.hasNextPage`).
- JSON request bodies MUST use `camelCase` keys.
- Query string parameters MUST use `camelCase` (`?pageSize=20&sortBy=createdAt`).
- Path parameter *placeholders* in specs/routers SHOULD use `camelCase` (`/users/{userId}`);
  path *segments* stay lowercase kebab-case (`/payment-methods/{paymentMethodId}`).
- Acronyms are treated as words: `userId`, `apiKey`, `htmlUrl` (not `userID`, `APIKey`).
- Error codes are not field names; they stay `SCREAMING_SNAKE_CASE` (`VALIDATION_ERROR`).

Exceptions (each has its own convention):

| Domain | Convention |
|---|---|
| Database columns | `snake_case` |
| Environment variables | `UPPER_SNAKE_CASE` |
| Structured log keys | `snake_case` ([ADR backend-013](013-logging.md)) |
| Proxied third-party payloads | Keep the third party's casing, isolated in a dedicated DTO |

### Go example

Struct tags are explicit; we never rely on Go's default field-name serialization.

```go
type User struct {
    ID        int64     `json:"id"`
    FirstName string    `json:"firstName"`
    LastName  string    `json:"lastName"`
    Email     string    `json:"email"`
    CreatedAt time.Time `json:"createdAt"`
}

type CreateUserRequest struct {
    FirstName string `json:"firstName" validate:"required"`
    LastName  string `json:"lastName"  validate:"required"`
    Email     string `json:"email"     validate:"required,email"`
}

type ListUsersQuery struct {
    PageSize int    `form:"pageSize" validate:"min=1,max=100"`
    Cursor   string `form:"cursor"`
    SortBy   string `form:"sortBy"`
}
```

Response (envelope per [ADR backend-025](025-json-response.md)):

```json
{
  "data": {
    "id": 123,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "createdAt": "2026-12-01T10:30:00Z"
  },
  "meta": { "requestId": "2f1c6c1e-3a4b-4c43-9f0e-6f1d2b7a9c10" }
}
```

### Enforcement

- `tagliatelle` in `golangci-lint` enforces `json: camel` on all API DTO packages:

  ```yaml
  linters-settings:
    tagliatelle:
      case:
        use-field-name: false
        rules:
          json: camel
  ```

- API contract tests assert the absence of `snake_case` keys for new endpoints.
- OpenAPI specs are linted (e.g. Spectral casing rule) in CI.

### Migrating existing snake_case APIs

1. New endpoints use `camelCase` immediately.
2. Existing endpoints migrate through a **new API version**; we do not emit both casings in the
   same payload (doubling fields makes contracts ambiguous).
3. The old version is deprecated with a published timeline (`Deprecation`/`Sunset` headers).

## Consequences

### Positive

- One casing across REST and GraphQL; clients use payloads directly without mapping.
- Fewer conversion bugs and less mapping code on both sides.
- Lint-enforceable, so drift is caught in CI.

### Negative / Trade-offs

- Explicit mapping between `snake_case` DB columns and `camelCase` DTOs (we already keep DTOs
  separate from persistence models).
- Migrating legacy APIs requires a version bump and a deprecation window.

## Alternatives Considered

- **snake_case everywhere**: matches SQL and Python, but conflicts with our main consumers and
  GraphQL.
- **Client-side conversion libraries**: hide the inconsistency instead of removing it and cost
  CPU on every request.
- **Emitting both casings during migration**: rejected; ambiguous contracts and larger payloads.
