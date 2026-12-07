# ADR backend-021: Type-Safe Request Validation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-020](020-business-logic.md) (where validation belongs), [ADR backend-025](025-json-response.md) (`VALIDATION_ERROR` envelope), [ADR backend-028](028-url-query.md) (query parameter validation)

## Context

Every endpoint validates input. Reflection/struct-tag libraries (`validate:"required,min=3"`) are
convenient but the rules are strings: typos compile, custom tags must be registered on the right
validator instance, and errors are hard to map to our response format. We want rules that the
compiler checks, compose freely, produce the `details.validationErrors` shape of backend-025, and
are cheap enough for hot paths.

The original ADR proposed a generic chainable builder, but the design did not compile: `Field()`
and `Rule()` returned `*Validator[T]`, so `String(x).Field("name").Required()` lost the
`StringValidator` methods; `regexp` was used but not imported and patterns were recompiled per call;
the "no reflection" claim was contradicted by `fmt.Sprintf`-based zero checks; `When(false, …)`
still ran its `Then` rules; and map/struct validators iterated maps, so error order was random.
Sibling ADRs meanwhile used `go-playground/validator`.

## Decision

We use a small in-house package `validate` built on generic **rule functions** instead of a
builder chain. A rule is `func(T) string` that returns an empty string when valid and a message
otherwise. `Check` applies rules to one field and collects messages into `validate.Errors`, a
`map[string][]string` that is written verbatim as `details.validationErrors`.

Rules:

1. Request DTOs implement `Validate() validate.Errors`, called by the handler **after**
   normalization (ADR backend-020). A non-empty result is returned as `400 VALIDATION_ERROR`.
2. Field names in errors are the JSON/query names clients send (`camelCase`), with `[i]` for
   slice elements (`tags[2]`).
3. All errors are collected (no fail-fast) so clients can fix every field in one round trip; within
   one field, evaluation stops at the first failing rule (no "is required" + "too short").
4. Regular expressions are compiled once at package level.
5. Validation here is **shape-only** (required, length, format, range, enum). Rules needing stored
   state belong to the service layer (ADR backend-020).
6. Struct-tag reflection validators are not used for new *request* validation. Existing handlers
   may keep them until touched. Startup configuration validation is out of scope and keeps
   `go-playground/validator` tags as decided in [ADR backend-010](010-config.md).

### Package

```go
package validate

import (
	"fmt"
	"net/mail"
	"regexp"
	"slices"
	"strings"
	"time"
	"unicode/utf8"
)

// Rule returns "" if v is valid, otherwise a human-readable message.
type Rule[T any] func(v T) string

// Errors maps field name -> messages. Serialized as details.validationErrors.
type Errors map[string][]string

func (e *Errors) Add(field, msg string) {
	if *e == nil {
		*e = Errors{}
	}
	(*e)[field] = append((*e)[field], msg)
}

func (e Errors) Empty() bool { return len(e) == 0 }

// Check runs rules in order and records the first failure for field.
func Check[T any](errs *Errors, field string, v T, rules ...Rule[T]) {
	for _, rule := range rules {
		if msg := rule(v); msg != "" {
			errs.Add(field, msg)
			return
		}
	}
}

// ---- string rules ----

func Required(s string) string {
	if strings.TrimSpace(s) == "" {
		return "is required"
	}
	return ""
}

func Length(min, max int) Rule[string] {
	return func(s string) string {
		if n := utf8.RuneCountInString(s); n < min || n > max {
			return fmt.Sprintf("must be between %d and %d characters", min, max)
		}
		return ""
	}
}

var identifierRe = regexp.MustCompile(`^[a-z][a-z0-9_]*$`)

func Identifier(s string) string {
	if !identifierRe.MatchString(s) {
		return "must start with a letter and contain only lowercase letters, digits and underscores"
	}
	return ""
}

func Email(s string) string {
	if a, err := mail.ParseAddress(s); err != nil || a.Address != s {
		return "must be a valid email address"
	}
	return ""
}

func Date(s string) string {
	if _, err := time.Parse(time.DateOnly, s); err != nil {
		return "must be a date in YYYY-MM-DD format"
	}
	return ""
}

func OneOf(allowed ...string) Rule[string] {
	return func(s string) string {
		if !slices.Contains(allowed, s) {
			return "must be one of: " + strings.Join(allowed, ", ")
		}
		return ""
	}
}

// Optional skips the wrapped rules when the value is empty.
func Optional(rules ...Rule[string]) Rule[string] {
	return func(s string) string {
		if s == "" {
			return ""
		}
		for _, r := range rules {
			if msg := r(s); msg != "" {
				return msg
			}
		}
		return ""
	}
}

// ---- numeric rules ----

type Number interface {
	~int | ~int32 | ~int64 | ~uint | ~uint32 | ~uint64 | ~float32 | ~float64
}

func Between[N Number](min, max N) Rule[N] {
	return func(n N) string {
		if n < min || n > max {
			return fmt.Sprintf("must be between %v and %v", min, max)
		}
		return ""
	}
}

// ---- slice rules ----

func MaxItems[T any](max int) Rule[[]T] {
	return func(s []T) string {
		if len(s) > max {
			return fmt.Sprintf("must contain at most %d items", max)
		}
		return ""
	}
}

func Unique[T comparable](s []T) string {
	seen := make(map[T]struct{}, len(s))
	for _, v := range s {
		if _, dup := seen[v]; dup {
			return "must not contain duplicates"
		}
		seen[v] = struct{}{}
	}
	return ""
}

// Each validates every element and reports errors as field[i].
func Each[T any](errs *Errors, field string, items []T, rules ...Rule[T]) {
	for i, v := range items {
		Check(errs, fmt.Sprintf("%s[%d]", field, i), v, rules...)
	}
}
```

### Usage

```go
type CreateProductRequest struct {
	Name     string            `json:"name"`
	Price    float64           `json:"price"`
	Category string            `json:"category"`
	Tags     []string          `json:"tags"`
	Website  string            `json:"website"`
}

func (r CreateProductRequest) Validate() validate.Errors {
	var errs validate.Errors
	validate.Check(&errs, "name", r.Name, validate.Required, validate.Length(2, 100))
	validate.Check(&errs, "price", r.Price, validate.Between(0.01, 1_000_000.0))
	validate.Check(&errs, "category", r.Category, validate.Required, validate.OneOf("books", "electronics"))
	validate.Check(&errs, "tags", r.Tags, validate.MaxItems[string](10), validate.Unique[string])
	validate.Each(&errs, "tags", r.Tags, validate.Required, validate.Length(1, 20))
	validate.Check(&errs, "website", r.Website, validate.Optional(validate.URL))
	return errs
}

func (h *ProductHandler) Create(w http.ResponseWriter, r *http.Request) {
	var req CreateProductRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		response.Fail(w, r, http.StatusBadRequest, "BAD_REQUEST", "Invalid JSON body", nil)
		return
	}
	req.Normalize()
	if errs := req.Validate(); !errs.Empty() {
		response.ValidationFailed(w, r, errs) // ADR backend-025
		return
	}
	// ...
}
```

Conditional rules are ordinary Go:

```go
if r.Role == "admin" {
	validate.Check(&errs, "email", r.Email, validate.Suffix("@company.com"))
}
```

`URL` and `Suffix` follow the same pattern (`url.ParseRequestURI` + scheme check, `strings.HasSuffix`).
Custom, domain-specific rules are plain functions living next to the DTO that uses them.

## Consequences

### Positive

- Rules are type-checked; applying a string rule to an `int` field does not compile.
- No registration step, no struct tags, no reflection; trivially unit-testable.
- Output matches the response envelope with no translation layer.
- Regexes compiled once; validation allocates only when there are errors.

### Negative / Trade-offs

- More lines per DTO than struct tags.
- We maintain a small library (rule set grows with needs).
- Rules cannot be introspected to generate OpenAPI constraints; we document constraints in the
  OpenAPI spec manually.

## Alternatives Considered

- **`go-playground/validator` struct tags** — mature and terse, but stringly typed, reflection based,
  and its errors need translation to our format. Allowed in legacy handlers and for startup config
  validation (backend-010), where errors are only logged.
- **Fluent generic builder** (original proposal) — Go generics cannot return the concrete embedding
  type from shared methods without repeating every method per type; the chain broke at compile time.
  Rejected for plain rule functions.
- **JSON Schema validation** — good for config and contracts, heavy for per-endpoint request code.
