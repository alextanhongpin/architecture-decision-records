# ADR test-004: Testing the API Layer

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-001](001-use-test-snapshot.md), [ADR golang-014](../golang/014-http-snapshot-testing.md), [ADR backend-025](../backend/025-json-response.md)

## Context

Testing the API layer means asserting the request and response: that marshaling and
unmarshaling work, that requests are validated, that authorization errors are returned, and
that status codes, headers (and trailers, for gRPC) are correct. Business logic is not the
concern of these tests.

There are two perspectives:

- **Server side:** we wrote the handlers and control their dependencies; we want to ensure
  serialization works and that response changes are visible and documented.
- **Client side:** we want to know that payloads are serialized and validated correctly, and
  responses deserialized correctly.

## Decision

Handlers are tested in-process (Go `httptest`) with the use case replaced by a stub, and
request/response pairs are verified with **snapshot tests** ([ADR test-001](001-use-test-snapshot.md),
[ADR golang-014](../golang/014-http-snapshot-testing.md)). A small black-box API suite runs
against a deployed instance for regression.

What we test:

- **Request:** body, path and query parsing; headers read; malformed input rejected.
- **Response:** status code, headers, body in the standard envelope with `camelCase` fields
  ([ADR backend-025](../backend/025-json-response.md)), error codes.
- **Validation:** valid input passes; each invalid field produces the documented error
  `details`.
- **Authorization:** missing/invalid credentials → `401`, insufficient permissions → `403`.
- **Middleware:** executed in order and correct (e.g. `X-Request-ID` generated/propagated,
  rate-limit headers).

Snapshot specifics:

- Snapshots are `.http` files containing the request and response, so they can be read and
  replayed with tools such as `httpyac`.
- Dynamic values (dates, IDs, `X-Request-ID`) are ignored in comparison but type-checked;
  secrets are masked.

Black-box integration suite:

- A set of API calls that hit a running server (staging or an ephemeral environment) and check
  that the main flows succeed. It makes regression checks much simpler, and combined with
  snapshots it also catches payload differences.

## Consequences

### Positive

- Contracts are explicit and changes visible in review.
- Handler tests stay fast and independent of business logic.

### Negative / Trade-offs

- Snapshot diffs must be reviewed carefully.
- The black-box suite needs a deployed environment and test data management.
