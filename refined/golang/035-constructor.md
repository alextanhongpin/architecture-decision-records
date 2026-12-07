# ADR golang-035: Constructors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-086](086-remove-constructor.md), [ADR golang-037](037-anonymous-struct.md), [ADR golang-063](063-functional-option.md)

## Context

Go has no language-level constructors; `NewXxx` functions are a convention. We overused them:

- **Large constructors.** `NewService(db, cache, logger, timeout, retries, ...)` grows with every
  dependency or option. Positional arguments of the same type are easy to swap by mistake, and every
  new field breaks every call site.
- **Constructors that only copy arguments into fields** add no value over a struct literal.
- **Setters and getters** (`SetTimeout`, `Timeout()`) around private fields add boilerplate without
  protecting any invariant, and allow mutation after construction.
- **Functional options** add a lot of indirection (option types, closures, documentation) for what
  is usually a handful of optional fields.

We still need some way to guarantee that a value is valid when it must satisfy invariants or needs
initialized internal state (maps, channels, mutex-protected caches, started goroutines).

## Decision

Write a constructor only when invariants or dependencies require one; otherwise make the zero value
useful and let callers use struct literals with public fields. This is the same stance as
[ADR golang-086](086-remove-constructor.md).

Rules:

1. Structs that are data carriers (DTOs, request/response types, configuration, option structs)
   MUST use public fields and struct literals. No constructor, no setters/getters.
2. Types SHOULD have a useful zero value (`var b bytes.Buffer`, `sync.Mutex`). Lazily initialize
   internal state on first use when that is cheap and safe.
3. A `New` function MAY be written only when it does real work:
   - validating invariants that would otherwise allow an invalid value (return `(T, error)`);
   - initializing unexported internal state (maps, channels, background goroutines);
   - requiring mandatory dependencies that have no sensible default.
4. Mandatory dependencies SHOULD be grouped in a public struct rather than passed positionally once
   there are more than two or three of them. Optional settings and common dependencies (e.g. a
   `*slog.Logger`) are public fields with documented defaults applied when zero.
5. Setters and getters MUST NOT be added for fields that have no invariant; use public fields.
   Restrict *behavior* through consumer-side interfaces, not through hidden fields.
6. Functional options SHOULD be avoided in application code; public option fields are simpler.
   See [ADR golang-063](063-functional-option.md) for the narrow cases (public libraries with a
   stable API) where they are acceptable.

```go
// Data carrier: struct literal, no constructor.
type CreateUserRequest struct {
    Name  string
    Email string
}

// Optional settings with defaults applied when zero.
type Client struct {
    BaseURL string
    Timeout time.Duration // defaults to 5s when zero
    Logger  *slog.Logger  // defaults to slog.Default() when nil
    HTTP    *http.Client  // defaults to a client with Timeout
}

func (c *Client) timeout() time.Duration {
    if c.Timeout == 0 {
        return 5 * time.Second
    }
    return c.Timeout
}

// Constructor justified by an invariant.
type Money struct {
    amount   int64
    currency string
}

func NewMoney(amount int64, currency string) (Money, error) {
    if len(currency) != 3 {
        return Money{}, fmt.Errorf("new money: invalid currency %q: %w", currency, ErrInvalidCurrency)
    }
    return Money{amount: amount, currency: currency}, nil
}
```

## Consequences

### Positive

- Adding an optional field does not break call sites.
- Named fields in struct literals are self-documenting and hard to mix up.
- Fewer trivial functions to write, test and maintain.
- When a constructor exists, it signals that something non-trivial (validation, initialization)
  happens.

### Negative / Trade-offs

- Public fields can be mutated after construction; we rely on convention and consumer-side
  interfaces rather than the compiler.
- Defaults must be applied lazily (or documented), since there is no single place that sets them.
- Forgetting a mandatory dependency in a struct literal is only caught at runtime unless the type has
  a validating constructor.

## Alternatives Considered

- **Constructor for every type:** rejected; mostly boilerplate that copies arguments into fields.
- **Builder pattern:** rejected for the same reasons as functional options.
- **Functional options everywhere:** rejected for application code (see rule 6).
