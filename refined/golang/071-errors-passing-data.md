# ADR golang-071: Do Not Pass Internal Data Back in Errors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-018](018-errors-management.md), [ADR golang-066](066-validation-errors.md), [ADR golang-048](048-logging-errors.md)

## Context

Test assertions report both sides: `want email to be abc, got xyz`. It's tempting to write
error messages the same way, embedding the expected value and sometimes the actual value.
Errors are not assertions, though. The expected value is often computed from internal
state (limits, balances, other users' data, configuration), and echoing it to callers leaks
internals. It also makes error values stateful, so they can't be declared as constants or
sentinels.

## Decision

User-facing error messages state **which invariant failed**, not the internal data behind
it. Details needed for debugging go to **logs**, not to the presentation error.

Rules:

- Presentation errors (API `error.message`, validation messages) MUST describe the violated
  rule: `"xyz is not a valid email"`, `"amount exceeds the allowed limit"`. They MUST NOT
  include computed expected values, internal identifiers or other users' data.
- When the rule is static and part of the public contract (e.g. "must be at least 8
  characters"), stating it is fine, because it is a constant, not internal state.
- Echoing the caller's own input back is allowed when it helps them, but not if it is a
  secret (passwords, tokens) or PII that is not already visible to that caller.
- Invariants SHOULD be expressed as sentinel errors or constants (`ErrLimitExceeded`), so
  the error carries no per-call state and stays comparable with `errors.Is`.
- The actual cause and values MAY be logged once at the handling boundary
  (ADR golang-048), subject to the no-secrets/no-PII logging rule.

```go
var ErrLimitExceeded = errors.New("amount exceeds the allowed limit")

func (a *Account) Withdraw(amount Money) error {
	if amount > a.dailyRemaining() {
		// Don't do this: fmt.Errorf("max is %v, got %v", a.dailyRemaining(), amount)
		return ErrLimitExceeded
	}
	// ...
}

// At the boundary, log the details and return only the invariant.
slog.WarnContext(ctx, "withdraw rejected", "error", err, "account_id", acc.ID, "requested", amount)
```

## Consequences

### Positive
- Errors are stateless, comparable and safe to expose.
- No accidental leaking of limits, balances or other internal state.

### Negative / Trade-offs
- Clients get less detail in the error and may need a separate endpoint to look up their
  limits.
- Debugging relies on logs being correlated by `request_id`.
