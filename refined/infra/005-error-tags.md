# ADR infra-005: Error Codes and Tags in Logs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-078](../golang/078-error-tags.md), [ADR golang-018](../golang/018-errors-management.md), [ADR backend-013](../backend/013-logging.md), [ADR infra-001](001-logging.md)

## Context

Wrapping errors with free text (`fmt.Errorf("register failed: %w", err)`) adds context but
produces unstructured messages that are hard to filter in the log platform. Adding structured
**tags** makes it easy to filter logs by use case or process step.

Tags are especially useful for stateful processes:

- **External API calls:** log the request status (sent, succeeded, failed) so a call can be
  traced end to end.
- **Reconciliation:** logs are sometimes written *before* the corresponding row is written to
  the database (e.g. the API call succeeded but the process crashed before persisting). Tagged
  logs let a reconciliation job find such gaps.
- **State machines:** tagging each transition shows where an entity got stuck.

Error identity is defined in [ADR golang-018](../golang/018-errors-management.md): stable error
codes in `SCREAMING_SNAKE_CASE`. Tags, per [ADR golang-078](../golang/078-error-tags.md), add
use-case context to an existing error without changing its identity.

## Decision

Logs carry machine-filterable **error codes** and **tags** as structured fields, never encoded
in the message text.

Field conventions (keys are `snake_case`, per [ADR backend-013](../backend/013-logging.md)):

| Field | Format | Example | Purpose |
|---|---|---|---|
| `error.code` | `SCREAMING_SNAKE_CASE`, from the error catalog | `USER_NOT_FOUND` | What went wrong (stable identity) |
| `error.message` | free text | `user does not exist` | Human-readable detail |
| `tags` | array of lowercase, dot-separated identifiers | `["register", "user.lookup"]` | Where / in which use case it happened |
| `step` | lowercase, dot-separated `<operation>.<status>` | `payment.charge.requested` | Progress of a stateful process |
| `state_from`, `state_to` | lowercase state names | `pending` → `paid` | State machine transitions |

Rules:

- Error codes MUST come from the service's error catalog ([ADR golang-018](../golang/018-errors-management.md));
  tags MUST NOT replace or alter the code. A tagged error still matches the original with
  `errors.Is`.
- Each use case declares its tags once, next to the use case, as in
  [ADR golang-078](../golang/078-error-tags.md):

  ```go
  package register

  // RegisterUserNotFound has code USER_NOT_FOUND and the extra tag "register".
  var RegisterUserNotFound = user.ErrNotFound.Tag("register")
  ```

- The error is logged once, at the boundary that handles it; the logger flattens the error's
  code and tags into the fields above.
- Stateful processes log a `step` **before** calling an external system (`.requested`) and
  **after** the result is known (`.succeeded` / `.failed`), including the entity ID and the
  idempotency key, and only then persist the result.
- Reconciliation jobs query for `*.requested` steps without a matching `*.succeeded`/`.failed`
  step or database row within the expected time, and repair or alert.
- Tags and `error.code` are indexed by the log platform ([ADR infra-001](001-logging.md));
  `step` is indexed for services that run stateful workflows.

Example log line:

```json
{"ts":"2026-12-06T10:00:00Z","level":"ERROR","msg":"register user failed","service":"authsvc","env":"prod","request_id":"5f0c...","trace_id":"4bf9...","tags":["register"],"error":{"code":"USER_NOT_FOUND","message":"user does not exist"}}
```

## Consequences

### Positive

- Logs can be filtered precisely by error code, use case and process step across services.
- Reconciliation of external calls and state machines becomes a query, not an investigation.
- Error identity stays stable while context grows.

### Negative / Trade-offs

- Teams must maintain an error catalog and tag declarations.
- More log lines for stateful processes (before/after each external call).

## Alternatives Considered

- **Free-text context in messages:** easy to write, hard to search and aggregate.
- **New error code per use case:** explodes the catalog and breaks `errors.Is` matching.
