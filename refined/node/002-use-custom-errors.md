# ADR node-002: Custom Application Errors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-018](../golang/018-errors-management.md), [ADR backend-025](../backend/025-json-response.md), [ADR node-005](005-use-zod.md)

## Context

Throwing plain `Error`s makes it hard to tell expected domain failures (user not found,
validation failed) from bugs, and hard to map errors consistently to REST or GraphQL
responses. We also do not want HTTP concepts such as `404 Not Found` in the core domain, and
internal error details must never be shown to users.

## Decision

All expected errors extend a common **`AppError`** base class carrying a stable
`SCREAMING_SNAKE_CASE` **code**, a transport-agnostic **kind**, and structured **details**.
The transport layer maps `kind` to HTTP status/GraphQL error and renders the standard error
envelope; anything that is not an `AppError` becomes an internal error.

Rules:

- Domain and use-case code MUST throw subclasses of `AppError`, never HTTP status codes.
- Codes are `SCREAMING_SNAKE_CASE` and stable (e.g. `USER_NOT_FOUND`), consistent with
  [ADR golang-018](../golang/018-errors-management.md).
- Lower-level errors are attached with the standard `cause` option (ES2022), similar to Go's
  `%w` wrapping, so they can be logged without being exposed.
- The transport layer maps `kind` → HTTP status and renders
  `{"data": null, "error": {"code", "message", "details"}}` ([ADR backend-025](../backend/025-json-response.md)).
  Errors that are not `AppError` are logged with their cause chain and rendered as
  `INTERNAL_ERROR` with a generic message.
- Multiple independent errors (e.g. batch validation) are collected in an `AggregateError`
  (notification pattern).
- Validation library errors (e.g. Zod) are wrapped in a dedicated `AppError` subclass, with the
  library's issues in `details` ([ADR node-005](005-use-zod.md)).

Requires `"target"`/`"lib"` of at least `ES2022` in `tsconfig.json` for `ErrorOptions`.

```typescript
export enum ErrorKind {
  BadInput = 'BAD_INPUT',
  NotFound = 'NOT_FOUND',
  Conflict = 'CONFLICT',
  Unauthorized = 'UNAUTHORIZED',
  Forbidden = 'FORBIDDEN',
  Internal = 'INTERNAL',
}

export abstract class AppError<D extends Record<string, unknown> = Record<string, unknown>> extends Error {
  abstract readonly code: string
  abstract readonly kind: ErrorKind

  constructor(message: string, readonly details: D = {} as D, options?: ErrorOptions) {
    super(message, options)
    this.name = new.target.name
  }

  toJSON() {
    return { code: this.code, message: this.message, details: this.details }
  }
}

export class UserNotFoundError extends AppError<{ id: string }> {
  readonly code = 'USER_NOT_FOUND'
  readonly kind = ErrorKind.NotFound

  constructor(id: string, options?: ErrorOptions) {
    super(`user "${id}" not found`, { id }, options)
  }
}

// Repository: wrap the low-level error as the cause.
try {
  await db.query('select ...')
} catch (err) {
  throw new UserNotFoundError('user-abc', { cause: err })
}
```

Transport mapping:

```typescript
const statusByKind: Record<ErrorKind, number> = {
  [ErrorKind.BadInput]: 400,
  [ErrorKind.Unauthorized]: 401,
  [ErrorKind.Forbidden]: 403,
  [ErrorKind.NotFound]: 404,
  [ErrorKind.Conflict]: 409,
  [ErrorKind.Internal]: 500,
}

export function toHttpError(err: unknown) {
  if (err instanceof AppError) {
    return { status: statusByKind[err.kind], body: { data: null, error: err.toJSON() } }
  }
  logger.error({ err }, 'unhandled error') // logged once, at the boundary
  return {
    status: 500,
    body: { data: null, error: { code: 'INTERNAL_ERROR', message: 'internal error', details: {} } },
  }
}
```

Note: wrapping an `AppError` inside a plain `new Error('...', { cause })` hides it from
`instanceof` checks; code that needs to add context should rethrow the `AppError` or walk the
`cause` chain.

## Consequences

### Positive

- Consistent, transport-agnostic error handling and stable codes for clients.
- Internal details are logged, not leaked.

### Negative / Trade-offs

- Every expected failure needs an error class.
- `instanceof` checks do not see through `cause` chains automatically.

## Alternatives Considered

- **Result types (`neverthrow` etc.):** explicit, but unidiomatic for most of our codebase.
- **Plain `Error` with string matching:** brittle.
