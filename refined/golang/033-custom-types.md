# ADR golang-033: Custom Types

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-010](010-domain-layer.md), [ADR golang-012](012-constants-and-enums.md), [ADR golang-003](003-constructors-and-factories.md), [ADR golang-066](066-validation-errors.md)

## Context

Primitive obsession — passing `string` for emails, IDs, currencies and tokens — lets values of
different meaning be mixed up silently (`Transfer(toID, fromID)` compiles either way) and scatters
validation and formatting logic. Go's *type definitions* (`type Email string`, as opposed to type
aliases `type Email = string`) create distinct types that can carry methods.

The original draft established conventions (`Parse…`, `Format`, lazy validation) but conflicted
with sibling ADRs: it used a `Make` prefix for value constructors (ADR golang-003 does not), named
the error-returning validator `Valid` and the boolean one `IsValid` (ADR golang-012 uses
`Valid() bool`), and its `NewAccessToken` example did not compile.

## Decision

Prefer custom types over primitives for domain values. Each custom type follows a fixed vocabulary
for converting from and to primitives and for validation.

Rules:

- **Definition:** use type definitions (`type Email string`, `type UserID string`,
  `type Cents int64`), never aliases, for domain values. Structs are used for multi-field values
  (`Money{Minor, Currency}`).
- **Parsing (primitive → custom):** `Parse<Type>(s string) (Type, error)` validates and normalizes.
  It MAY accept a layout (`ParseDate(layout, s)`) like `time.Parse`. This is the normal entry point
  at system boundaries (HTTP, DB scan, config), so values created there are valid.
- **Formatting (custom → primitive):** a `Format(...)` method (optionally taking a layout) returns
  the canonical human-readable form. `String()` is reserved for `fmt.Stringer` and MAY redact
  (secrets, tokens), so it is not used for serialization.
- **Serialization:** implement `encoding.TextMarshaler`/`TextUnmarshaler` (and
  `sql.Scanner`/`driver.Valuer` when needed) by delegating to `Parse`/`Format`, so JSON, query
  params and DB columns are validated automatically.
- **Construction:** no constructor when the zero value or a conversion (`Email(s)`) is enough.
  Use `New<Type>` only when construction derives values (generates an ID, computes expiry) —
  consistent with [ADR golang-003](003-constructors-and-factories.md). No `Make` prefix.
- **Validation:** Go cannot prevent `var e Email` or `Email("junk")`, so strict "always valid"
  cannot be guaranteed. Every custom type therefore provides:
  - `Validate() error` — returns a wrapped sentinel (e.g. `ErrInvalidEmail`) for use in validation
    error aggregation ([ADR golang-066](066-validation-errors.md));
  - `Valid() bool` — convenience boolean, consistent with enums in ADR golang-012.
  Composite types validate their fields lazily in their own `Validate()` (using `errors.Join`),
  avoiding deeply nested constructors.
- **External validation** that needs I/O or dynamic rules (uniqueness, existence) is a separate
  function or service method, `Validate<Type>(ctx, v) error`, never a method on the type.
- **Behavior** that belongs to the value (e.g. `Email.Domain()`, `Money.Add`) lives on the type.

### Example

```go
package user

var ErrInvalidEmail = errors.New("user: invalid email")

type Email string

func ParseEmail(s string) (Email, error) {
	e := Email(strings.ToLower(strings.TrimSpace(s)))
	if err := e.Validate(); err != nil {
		return "", err
	}
	return e, nil
}

func (e Email) Validate() error {
	if _, err := mail.ParseAddress(string(e)); err != nil || strings.ContainsAny(string(e), " <>") {
		return fmt.Errorf("%w: %q", ErrInvalidEmail, string(e))
	}
	return nil
}

func (e Email) Valid() bool      { return e.Validate() == nil }
func (e Email) Format() string   { return string(e) }
func (e Email) Domain() string   { _, d, _ := strings.Cut(string(e), "@"); return d }

func (e Email) MarshalText() ([]byte, error) { return []byte(e.Format()), nil }
func (e *Email) UnmarshalText(b []byte) error {
	v, err := ParseEmail(string(b))
	if err != nil {
		return err
	}
	*e = v
	return nil
}
```

Constructor that derives values:

```go
type AccessToken struct {
	Subject   string
	ExpiresAt time.Time
}

func NewAccessToken(subject string, now time.Time) AccessToken {
	return AccessToken{Subject: subject, ExpiresAt: now.Add(time.Hour)}
}

// String redacts; never log the raw token.
func (t AccessToken) String() string { return "AccessToken{subject=" + t.Subject + ", ...}" }
```

Composite validation:

```go
type Contact struct {
	Email Email
	Phone Phone
}

func (c Contact) Validate() error {
	return errors.Join(c.Email.Validate(), c.Phone.Validate())
}
```

## Consequences

### Positive
- The compiler prevents mixing values of different meaning.
- Parsing, formatting and validation live with the type and are reused everywhere.
- Boundary decoding validates automatically via `TextUnmarshaler`.

### Negative / Trade-offs
- More types and small methods to write; conversions at boundaries (`string(e)`).
- Zero values can still be invalid; code must call `Validate` where values are built manually.

## Alternatives Considered
- **Primitives with validator tags only** — less code, but no type safety between fields.
- **Strict always-valid structs with unexported fields** — stronger guarantee, but verbose and hard
  to compose in Go; reserved for aggregates with real invariants ([ADR golang-010](010-domain-layer.md)).
