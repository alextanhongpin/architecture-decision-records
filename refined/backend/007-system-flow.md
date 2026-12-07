# ADR backend-007: Write the System Flow Before Implementing a Use Case

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-007](../architecture/007-system-flow.md) (how flows are structured in code), [ADR backend-006](006-document-decision.md) (documentation)

## Context

Bugs in backend features often come from steps nobody wrote down: an unhandled duplicate, a
side effect performed before validation, a missing rollback, an unclear status code. When the
expected behavior lives only in a developer's head, reviewers cannot check it, QA cannot derive
test cases from it, and future maintainers cannot tell intended behavior from accidents.

[ADR architecture-007](../architecture/007-system-flow.md) decides how flows are *implemented*
(the orchestration layer in code). This ADR covers the backend practice that precedes it:
*specifying* the flow, step by step, before writing the handler, and deriving tests from it.

## Decision

Before implementing any non-trivial endpoint, job or event handler, we write a short **system
flow**: a numbered list of steps for the main path, the alternative (error) paths with their
outcomes, the prerequisites and the postconditions. The flow is reviewed with the code and is the
source of the test cases.

Rules:

- A system flow is REQUIRED for use cases that write data, call external services, or have more
  than one failure mode. Simple reads MAY skip it.
- The flow lives **next to the code** (`internal/<feature>/flow.md`) or in the PR description for
  small changes, and is updated in the same PR whenever behavior changes.
- Each step is one verb-first action at the level of business behavior ("check that the email
  is not registered"), not implementation detail.
- Every alternative path states the observable outcome: HTTP status and error code (per
  [ADR backend-025](025-json-response.md)), compensation performed, and whether it is logged or
  alerted.
- Side effects are ordered deliberately: validate first, persist state, then trigger
  side effects; events are published through the transactional outbox, not directly after the
  commit.
- Tests mirror the flow: one test per step's behavior and one per alternative path, plus a
  happy-path end-to-end test.
- Complex branching MAY add a Mermaid diagram; the numbered list remains the reference.

### Template

```markdown
## System Flow: <Use Case>

### Prerequisites
- <required state and inputs>

### Main Flow
1. <validate ...>
2. <check ...>
3. <perform business logic ...>
4. <persist ...>
5. <respond ...>

### Alternative Flows
- <condition>: <outcome — status/code, compensation, logging>

### Postconditions
- <state changes, emitted events, outputs>
```

### Example: register user

```markdown
## System Flow: Register User

### Prerequisites
- Request with email, password and name.

### Main Flow
1. Validate the request (email format, password length ≥ 12, name length 1–100).
2. Check that the email is not already registered.
3. Hash the password (bcrypt, cost 12). Passwords are hashed, never encrypted.
4. Create the user with a generated ID and record a `user.registered` outbox event
   in the same transaction.
5. Issue an access token with the user ID as subject.
6. Respond 201 with the token and user profile.

### Alternative Flows
- Invalid input: 400 `VALIDATION_ERROR` with field details; nothing persisted.
- Email already registered: 409 `EMAIL_ALREADY_EXISTS` (also returned when the unique
  constraint fires in step 4, covering concurrent registrations).
- Database failure: 500 `INTERNAL_ERROR`; error logged once at the handler boundary.
- Token issuing fails: 500; the user exists and can log in normally (no rollback needed,
  token issuing has no side effects).

### Postconditions
- One user row exists for the email.
- `user.registered` event is published by the outbox relay (welcome email is sent asynchronously).
```

Derived tests:

```text
it validates the request            (each invalid field → 400)
it rejects an already registered email → 409
it handles the unique-constraint race → 409
it stores a bcrypt hash, never the plain password
it writes the outbox event in the same transaction
it returns 201 with a token whose subject is the user ID
it returns 500 and logs once when the database fails
```

### Example: place order (abridged)

```markdown
### Main Flow
1. Validate the cart (products exist, quantities > 0).
2. Create the order in `pending` state with the computed total (taxes, shipping).
3. Reserve inventory for each line.
4. Charge the payment with the order ID as idempotency key.
5. Mark the order `confirmed`, record `order.confirmed` in the outbox.
6. Respond 201 with the order ID.

### Alternative Flows
- Unknown product or invalid quantity: 400 `VALIDATION_ERROR`.
- Insufficient inventory: 409 `INSUFFICIENT_INVENTORY` with available quantities; order `cancelled`.
- Payment declined: 402 `PAYMENT_DECLINED`; release reservation; order `payment_failed`.
- Payment outcome unknown (timeout): order stays `pending`; reconciliation job resolves it.
```

Confirmation emails and inventory analytics are consumers of `order.confirmed`, not steps of
this flow.

## Consequences

### Positive

- Edge cases and failure handling are decided before coding, when changes are cheap.
- Reviewers, QA and product share one readable description of behavior.
- Test coverage maps one-to-one to documented behavior.
- Flows double as onboarding material for each feature.

### Negative / Trade-offs

- Upfront time for each use case; mitigated by requiring flows only for non-trivial cases.
- Flows can drift from code if not updated in the same PR; reviewers must check this.

## Alternatives Considered

- **Tickets/user stories only**: describe intent, not the system's step-by-step behavior or
  failure outcomes.
- **Full BDD tooling (Gherkin)**: more ceremony than we need; plain Markdown plus table-driven
  tests gives the same traceability.

## References

- [Event Storming](https://www.eventstorming.com/)
- [Mermaid flowcharts](https://mermaid.js.org/syntax/flowchart.html)
