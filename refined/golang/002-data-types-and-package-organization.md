# ADR golang-002: Data Types and Package Organization

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-012](012-constants-and-enums.md), [ADR golang-033](033-custom-types.md)

## Context

Go services accumulate reusable data structures (sets, queues, date ranges) and small helper
functions. Without a rule, these land in packages named `utils`, `common`, `helper` or
`constant`, which become dumping grounds: responsibilities blur, discoverability drops, import
cycles appear, and the names violate Go's guidance that a package name should say what it
provides.

Since Go 1.21 the standard library also ships generic `slices`, `maps` and `cmp` packages,
which cover most of what hand-written "slice utils" used to do.

## Decision

Reusable types and helpers live in small, single-purpose packages whose name describes what
they provide. We prefer the standard library over home-grown helpers.

Rules:

- Package names MUST be short, lowercase, single words that describe the content
  (`set`, `queue`, `stringcase`, `timeutil`, `money`).
- Packages named `utils`, `util`, `common`, `helper(s)`, `misc`, `base` or `constant(s)` MUST NOT
  be created. Constants live with the domain that owns them (see
  [ADR golang-012](012-constants-and-enums.md)).
- Names MUST NOT use underscores or mixed case, version suffixes (`strings2`), `go` prefixes, or
  shadow standard-library packages that are commonly imported alongside them (`errors`, `http`,
  `time`).
- An `-util` / `-ext` suffix is allowed only when the package extends a specific standard-library
  package (`timeutil`, `httputil`-style), mirroring the standard library's own convention.
- Role-suffixed compounds (`userservice`, `ordermanager`) SHOULD be avoided; use the domain name
  (`user`, `order`) and let the type carry the role (`user.Service`).
- Before writing a generic helper, use `slices`, `maps`, `strings`, `cmp` or `iter` from the
  standard library (e.g. `slices.Contains`, `slices.IndexFunc`, `slices.Chunk`, `maps.Keys`).
  Write a helper only for what the standard library does not provide.
- Generic data structures SHOULD use type parameters and `any`/`comparable` constraints.
- Every helper package MUST have table-driven tests and a package doc comment with a usage
  example.

Layout:

```
internal/
  types/
    set/          # generic data structures
    queue/
    stringcase/   # string case conversion
    timeutil/     # time helpers not in package time
  domain/         # business types (see ADR golang-010)
  adapters/       # external service adapters
```

Example data structure:

```go
// Package set provides a generic set.
package set

type Set[T comparable] struct{ items map[T]struct{} }

func New[T comparable](items ...T) *Set[T] {
	s := &Set[T]{items: make(map[T]struct{}, len(items))}
	for _, it := range items {
		s.Add(it)
	}
	return s
}

func (s *Set[T]) Add(item T)           { s.items[item] = struct{}{} }
func (s *Set[T]) Contains(item T) bool { _, ok := s.items[item]; return ok }
func (s *Set[T]) Len() int             { return len(s.items) }
```

Example helper package that extends the standard library:

```go
// Package timeutil provides date helpers not covered by package time.
package timeutil

import "time"

// StartOfDay returns midnight of t's day in loc.
func StartOfDay(t time.Time, loc *time.Location) time.Time {
	t = t.In(loc)
	return time.Date(t.Year(), t.Month(), t.Day(), 0, 0, 0, 0, loc)
}

// Range is a closed time interval [Start, End].
type Range struct{ Start, End time.Time }

func (r Range) Contains(t time.Time) bool { return !t.Before(r.Start) && !t.After(r.End) }
```

Anti-pattern versus preferred:

```go
// Bad: unrelated helpers in one bucket.
package utils
func StringToCamel(s string) string
func FormatDate(t time.Time) string
func ValidateEmail(email string) bool

// Good: focused packages, standard library first.
stringcase.ToCamel(s)
timeutil.StartOfDay(t, loc)
slices.Contains(ids, id) // instead of a custom sliceutil.Contains
```

Tests are table-driven and use the module import path:

```go
package stringcase_test

import (
	"testing"

	"example.com/app/internal/types/stringcase"
)

func TestToCamel(t *testing.T) {
	tests := []struct{ in, want string }{
		{"hello_world", "helloWorld"},
		{"user-name", "userName"},
		{"", ""},
	}
	for _, tt := range tests {
		t.Run(tt.in, func(t *testing.T) {
			if got := stringcase.ToCamel(tt.in); got != tt.want {
				t.Errorf("ToCamel(%q) = %q, want %q", tt.in, got, tt.want)
			}
		})
	}
}
```

Migration: create the focused package, move the helpers, update imports, then delete the old
bucket package. Replace helpers that duplicate the standard library during the move.

## Consequences

### Positive
- Package names tell readers what they get; code is easy to find.
- Focused packages have few dependencies, avoid import cycles and test in isolation.
- Leaning on `slices`/`maps` removes code we would otherwise maintain.

### Negative / Trade-offs
- More, smaller packages and slightly longer import lists.
- Existing bucket packages need a one-off migration.

## Alternatives Considered
- **A shared `utils` package** — convenient at first, but becomes a coupling hub and a naming
  anti-pattern. Rejected.
- **Third-party helper libraries (lo, funk)** — useful, but mostly superseded by the generic
  standard library; adding a dependency for one-liners is not worth it.

## References
- [Effective Go — Package names](https://go.dev/doc/effective_go#package-names)
- [Go Blog — Package names](https://go.dev/blog/package-names)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments#package-names)
