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
| `error` | error string (standard key) | `register: user does not exist` | Human-readable detail with wrap context |
| `code` | `SCREAMING_SNAKE_CASE`, from the error catalog | `USER_NOT_FOUND` | What went wrong (stable identity) |
| `tags` | array of lowercase `snake_case` keywords | `["register", "send_welcome_email"]` | In which use case / step it happened |
| `step` | lowercase `snake_case` operation | `payment_charge` | Stateful process step |
| `step_status` | `requested`, `succeeded`, `failed` | `requested` | Progress of that step |
| `state_from`, `state_to` | lowercase state names | `pending` → `paid` | State machine transitions |

Rules:

- Error codes MUST come from the service's error catalog ([ADR golang-018](../golang/018-errors-management.md));
  tags MUST NOT replace or alter the code. A tagged error still matches the original with
  `errors.Is`.
- Each use case declares its tags once, as constants next to the use case, as in
  [ADR golang-078](../golang/078-error-tags.md):

  ```go
  package register

  // Still errors.Is(err, user.ErrNotFound) == true; code stays USER_NOT_FOUND.
  var ErrRegisterUserNotFound = errs.Tag(user.ErrNotFound, "register")
  ```

- The error is logged once, at the boundary that handles it, with
  `"error", err, "code", code, "tags", errs.Tags(err)`. Tags contain no IDs or PII.
- The same `tags` key is used for non-error state logs, so one filter finds both.
- Stateful processes log a `step` with `step_status=requested` **before** calling an external
  system and `succeeded`/`failed` **after** the result is known, including the entity ID and
  the idempotency key, and only then persist the result.
- Reconciliation jobs query for `requested` steps without a matching `succeeded`/`failed` line
  or database row within the expected time, and repair or alert.
- `code`, `tags` and `step` are indexed by the log platform ([ADR infra-001](001-logging.md)).
- Tags are not exposed in API responses; clients only see the error envelope `code`.

Example log line:

```json
{"ts":"2026-12-06T10:00:00.000Z","level":"ERROR","msg":"request failed","service":"authsvc","env":"production","request_id":"550e8400-e29b-41d4-a716-446655440000","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","code":"USER_NOT_FOUND","tags":["register"],"error":"register: user does not exist"}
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
