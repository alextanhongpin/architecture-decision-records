# ADR golang-066: Validation Errors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-018](018-errors-management.md), [ADR backend-025](../backend/025-json-response.md) (response envelope), [ADR backend-021](../backend/021-validator.md), [ADR golang-071](071-errors-passing-data.md), [ADR golang-088](088-working-with-forms.md)

## Context

Request and form validation must produce messages that clients can show next to the failing
field. Earlier attempts in the original note tried several approaches: a map of field to
message, assertion structs, generic `Required`/`Optional` helpers, and nested result objects.
They kept tying field names to validation logic, which meant duplicating the same rule for
every field. The note also left nested objects and arrays as an open to-do, and switched between
`map[string]string` and `map[string][]string` without deciding.

## Decision

Validation produces a **flat map from field path to messages**. Rules are plain functions
that return a message string, or `""` when the value is valid. The caller decides the field
names and structure. We don't build a validation framework or a sentinel per rule.

Rules:

- Validators MUST return messages (strings), not errors. Validation failures need no
  programmatic handling beyond being reported, so there is no `ErrMinLength` and similar.
  Sentinels are for errors callers act on (ADR golang-018).
- There are three building blocks:
  - `Assert(cond, msg)`, a single rule;
  - `Required(value, rules...)`, which fails with `"required"` on the zero value and otherwise
    applies its rules;
  - `Optional(value, rules...)`, which skips its rules on the zero value.
- Field paths are **flattened** and use the request's JSON field names (`camelCase`, see
  [ADR backend-001](../backend/001-use-camel-case-for-rest-response.md)). Nested fields use dots and arrays use
  indexes: `address.postalCode`, `items[3].quantity`. Flattening avoids gaps when only some
  array elements are invalid.
- Empty results are filtered out. A valid request yields an empty map.
- At the transport boundary, a non-empty map becomes `400` with error code `VALIDATION_ERROR`.
  The map is placed in `error.details.validationErrors` of the standard envelope
  (ADR backend-025), as `map[string][]string`.
- Messages describe the rule that failed ("must be 13 or older"). They MUST NOT echo internal
  computed values or other users' data (ADR golang-071).

```go
package validate

type Errors map[string][]string

func Assert(valid bool, msg string) string {
	if valid {
		return ""
	}
	return msg
}

func Required[T comparable](v T, rules ...string) []string {
	var zero T
	if v == zero {
		return []string{"required"}
	}
	return compact(rules)
}

func Optional[T comparable](v T, rules ...string) []string {
	var zero T
	if v == zero {
		return nil
	}
	return compact(rules)
}

func compact(msgs []string) []string {
	out := msgs[:0:0]
	for _, m := range msgs {
		if m != "" {
			out = append(out, m)
		}
	}
	return out
}

// Add records messages for a field path; empty messages are ignored.
func (e Errors) Add(field string, msgs []string) {
	if len(msgs) > 0 {
		e[field] = append(e[field], msgs...)
	}
}

func (e Errors) Err() error {
	if len(e) == 0 {
		return nil
	}
	return &ValidationError{Fields: e}
}
```

```go
func (r CreateOrderRequest) Validate() error {
	errs := validate.Errors{}
	errs.Add("email", validate.Required(r.Email, validate.Assert(isEmail(r.Email), "must be a valid email")))
	errs.Add("age", validate.Required(r.Age, validate.Assert(r.Age >= 13, "must be 13 or older")))
	errs.Add("coupon", validate.Optional(r.Coupon, validate.Assert(len(r.Coupon) == 8, "must be 8 characters")))
	for i, it := range r.Items {
		errs.Add(fmt.Sprintf("items[%d].quantity", i), validate.Required(it.Quantity, validate.Assert(it.Quantity > 0, "must be positive")))
	}
	return errs.Err()
}
```

`ValidationError` is the typed error from ADR golang-018 that the transport layer maps to
`400 VALIDATION_ERROR`. Because Go evaluates arguments eagerly, a rule that would panic on the
zero value (e.g. dereferencing a nil pointer) must be guarded inside the rule itself.

Response:

```json
{
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "request validation failed",
    "details": { "validationErrors": { "age": ["must be 13 or older"], "items[3].quantity": ["required"] } }
  },
  "meta": { "requestId": "..." }
}
```

## Consequences

### Positive
- Rules are reusable across fields because they don't know field names.
- Clients get a predictable flat structure that is easy to bind to form inputs.
- The approach needs no reflection or struct tags, and validators are trivially unit tested.

### Negative / Trade-offs
- Field paths are strings and can drift from JSON tags. Handler tests that assert on
  response bodies catch this.
- Eager evaluation means every rule runs, even after an earlier rule for the same field
  fails. Rules must be cheap and nil-safe.

## Alternatives Considered
- **Nested error objects mirroring the request:** leave gaps for valid array elements and are
  harder to consume.
- **Tag-based reflection validators:** slower, stringly typed, and harder to customize.
  [ADR backend-021](../backend/021-validator.md) covers the shared typed validator; this ADR
  defines the output shape both must produce.
- **One sentinel error per rule:** adds no value, because callers never branch on them.
