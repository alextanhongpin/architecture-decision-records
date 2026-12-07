# ADR golang-012: Constants and Enums

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-002](002-data-types-and-package-organization.md), [ADR golang-013](013-state-machine.md), [ADR golang-033](033-custom-types.md), [ADR golang-018](018-errors-management.md)

## Context

Magic numbers and strings (`if status == "actv"`, `time.Sleep(30 * time.Second)`) scatter
meaning across the code, and untyped string constants allow any string where only a few values
are valid. Generic `constants.go` files collect unrelated values and become coupling hubs.

The original ADR had several conflicts: it redefined HTTP status codes in a custom `http`
package (shadowing `net/http`), mapped error codes to HTTP statuses inside an `errors` package
(contradicting "map to HTTP at the transport layer only"), defined timeout and rate-limit
constants (owned by config and by [ADR golang-007](007-timeouts.md) /
[ADR backend-004](../backend/004-use-rate-limiting.md)), used `X-RateLimit-*` headers (canonical is
`RateLimit-*`), and hard-coded per-environment database and campaign settings as Go functions
instead of configuration.

## Decision

Constants live in the package of the domain that owns them, enumerations are typed, and anything
an operator may want to change is configuration, not a constant.

Rules:

- No `constants`/`const` packages or files that collect unrelated values. Declare constants next
  to the code that uses them (e.g. `user/status.go`).
- Use the standard library's constants (`http.StatusNotFound`, `http.MethodPost`,
  `time.Second`); never redefine them.
- Enumerations MUST be typed: `type Status string` with typed constants. Prefer **string-backed**
  enums for values that are persisted or cross an API (stable, readable, safe to reorder).
  Integer `iota` enums are allowed for in-memory-only values; start at `iota + 1` so the zero value
  means "unset".
- Every enum provides `Parse<T>(string) (T, error)` returning a sentinel such as
  `ErrInvalidStatus`, and `Valid() bool`. Integer enums also implement `String()` (generate with
  `stringer`) and `encoding.TextMarshaler`/`TextUnmarshaler` so JSON/DB use the string form.
- Enum constants are prefixed with the type name (`OrderStatusPending`) unless the package name
  already disambiguates (`order.StatusPending` is preferred).
- Behavior that depends on the value (e.g. `RequiresVerification()`) MAY be a method on the
  enum; state transitions belong to the state machine ([ADR golang-013](013-state-machine.md)).
- Error codes are `SCREAMING_SNAKE_CASE` typed constants owned by the error package of the domain
  ([ADR golang-018](018-errors-management.md)); HTTP mapping happens in the transport layer.
- Environment-dependent values (pool sizes, timeouts, limits, campaign dates, feature-flag
  defaults) are configuration parsed at startup ([ADR backend-010](../backend/010-config.md)). Code
  MAY hold a documented `Default…` constant used when config omits a value.
- Exported constants use MixedCaps, never `ALL_CAPS`.
- Fixed business limits that are part of the domain contract (e.g. `MaxUsernameLength = 50`)
  are constants in the domain package and are referenced by validation and migrations.

### String-backed enum

```go
package order

var ErrInvalidStatus = errors.New("order: invalid status")

type Status string

const (
	StatusPending   Status = "pending"
	StatusConfirmed Status = "confirmed"
	StatusShipped   Status = "shipped"
	StatusCancelled Status = "cancelled"
)

func (s Status) Valid() bool {
	switch s {
	case StatusPending, StatusConfirmed, StatusShipped, StatusCancelled:
		return true
	}
	return false
}

func ParseStatus(s string) (Status, error) {
	if st := Status(s); st.Valid() {
		return st, nil
	}
	return "", fmt.Errorf("%w: %q", ErrInvalidStatus, s)
}

// UnmarshalText rejects unknown values when decoding JSON or query params.
func (s *Status) UnmarshalText(b []byte) error {
	st, err := ParseStatus(string(b))
	if err != nil {
		return err
	}
	*s = st
	return nil
}
```

### Integer enum (in-memory)

```go
//go:generate stringer -type=Priority -linecomment
type Priority int

const (
	PriorityLow    Priority = iota + 1 // low
	PriorityNormal                     // normal
	PriorityHigh                       // high
)
```

### Domain limits and defaults

```go
package user

const (
	MinUsernameLength = 3
	MaxUsernameLength = 50
)

package retry

// DefaultAttempts is used when Options.Attempts is zero.
const DefaultAttempts = 3
```

### Anti-patterns

```go
// Bad: magic values, untyped strings, shadowing net/http, environment values as code.
if amount > 10000 { ... }
const StatusActive = "active"
package http; const StatusOK = 200
func ProductionDBConfig() DatabaseConfig { return DatabaseConfig{MaxOpenConns: 25} }

// Good
if amount.Minor > limits.MaxPaymentMinor { ... }
type Status string; const StatusActive Status = "active"
w.WriteHeader(http.StatusOK)
db.SetMaxOpenConns(cfg.DB.MaxOpenConns)
```

## Consequences

### Positive
- Compile-time type safety and a single place to find valid values.
- String enums are stable in databases and APIs; unknown values are rejected at the edge.
- Operational values can change without a deploy.

### Negative / Trade-offs
- Boilerplate (`Parse`, `Valid`, marshaling) per enum; `stringer` and small generics help.
- Go has no exhaustive `switch` checking; we rely on the `exhaustive` linter.

## Alternatives Considered
- **Central constants package** — easy to find, but couples everything. Rejected.
- **Integer enums everywhere** — compact, but reordering breaks persisted data. Restricted to
  in-memory use.

## References
- [stringer](https://pkg.go.dev/golang.org/x/tools/cmd/stringer)
- [exhaustive linter](https://github.com/nishanths/exhaustive)
