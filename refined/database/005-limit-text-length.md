# ADR database-005: Limit Text Length

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-003](../database/003-migrating-sql.md), [ADR backend-021](../backend/021-validator.md), [ADR golang-066](../golang/066-validation-errors.md)

## Context

Unbounded text columns let a single request store megabytes in a "name" field, bloat indexes
(PostgreSQL btree entries are limited to roughly 2.7 KB, so oversized values make inserts fail),
inflate payloads and enable storage-abuse attacks. Engines differ:

- **PostgreSQL**: `text` and `varchar(n)` have identical performance; `varchar(n)` only adds a
  length check, and changing `n` used to require a table rewrite. Lengths are in characters.
- **MySQL**: `VARCHAR(n)` enforces length in characters; non-strict SQL modes silently truncate.

The original ADR mixed both engines, used conflicting limits for the same field (bio minimum 10 vs.
none, content max 65,535 vs. 100,000), two naming schemes for the same domains (`short_text` vs.
`text_short`) and invalid PL/pgSQL (`%s` placeholders). This version defines one set of limits.

## Decision

Every user-supplied text column has an explicit maximum length, **enforced in two places**: the
application validates and returns a field-level validation error; the database enforces the same
limit as a backstop with a named `CHECK` constraint.

Rules:

- PostgreSQL columns **MUST** use `text` with a named `CHECK (char_length(col) <= n)` constraint
  (or a shared domain) rather than `varchar(n)`. Changing a limit is then a constraint swap, done
  `NOT VALID` + `VALIDATE` ([ADR database-003](../database/003-migrating-sql.md)).
- Limits are measured in **characters (runes)**, never bytes: `char_length` in SQL,
  `utf8.RuneCountInString` in Go.
- The application **MUST** validate before writing and return a validation error with code
  `VALIDATION_FAILED` and per-field details ([ADR golang-066](../golang/066-validation-errors.md)).
  A database `check_violation` (SQLSTATE `23514`) reaching the transport layer is a bug, mapped to
  the same error, and logged.
- HTTP servers **MUST** also cap request body size (`http.MaxBytesReader`), so oversized payloads
  are rejected before decoding.
- Validation trims surrounding whitespace before measuring; it **MUST NOT** silently truncate.
- MySQL services **MUST** run with `STRICT_TRANS_TABLES` so that overlong values error instead of
  truncating.

### Standard limits

| Field | Min | Max (chars) | Note |
|---|---|---|---|
| Username | 3 | 50 | `^[a-zA-Z0-9_-]+$` |
| Email | 3 | 254 | RFC 5321 path limit |
| Display name / person name | 1 | 100 | |
| Title | 1 | 200 | |
| URL slug | 3 | 100 | `^[a-z0-9-]+$` |
| Short description / bio | 0 | 500 | Optional |
| Comment | 1 | 1,000 | |
| Long content / body | 1 | 100,000 | Larger documents go to object storage |
| Phone (E.164) | — | 16 | `^\+[1-9]\d{1,14}$` |
| URL | — | 2,048 | |

### Schema (PostgreSQL)

```sql
-- Shared domains, created once per database by a migration.
CREATE DOMAIN username_text AS text
    CHECK (char_length(VALUE) BETWEEN 3 AND 50 AND VALUE ~ '^[a-zA-Z0-9_-]+$');
CREATE DOMAIN email_text AS text
    CHECK (char_length(VALUE) BETWEEN 3 AND 254);
CREATE DOMAIN slug_text AS text
    CHECK (char_length(VALUE) BETWEEN 3 AND 100 AND VALUE ~ '^[a-z0-9-]+$');

CREATE TABLE posts (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    slug       slug_text NOT NULL UNIQUE,
    title      text NOT NULL,
    excerpt    text,
    body       text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT posts_title_length   CHECK (char_length(btrim(title)) BETWEEN 1 AND 200),
    CONSTRAINT posts_excerpt_length CHECK (excerpt IS NULL OR char_length(excerpt) <= 500),
    CONSTRAINT posts_body_length    CHECK (char_length(body) BETWEEN 1 AND 100000)
);
```

Adding a limit to an existing column (two migrations):

```sql
-- 1) find and fix violators first (data fix or backfill job), then:
SET lock_timeout = '5s';
ALTER TABLE users ADD CONSTRAINT users_bio_length
    CHECK (bio IS NULL OR char_length(bio) <= 500) NOT VALID;

-- 2) separate migration
ALTER TABLE users VALIDATE CONSTRAINT users_bio_length;
```

### Application validation (Go)

```go
package validation

import (
	"fmt"
	"regexp"
	"strings"
	"unicode/utf8"
)

type TextRule struct {
	Min, Max int
	Pattern  *regexp.Regexp
}

var (
	Username = TextRule{Min: 3, Max: 50, Pattern: regexp.MustCompile(`^[a-zA-Z0-9_-]+$`)}
	Email    = TextRule{Min: 3, Max: 254}
	Title    = TextRule{Min: 1, Max: 200}
	Bio      = TextRule{Min: 0, Max: 500}
	Comment  = TextRule{Min: 1, Max: 1000}
	Body     = TextRule{Min: 1, Max: 100_000}
)

// FieldError is collected into the VALIDATION_FAILED error details.
type FieldError struct {
	Field   string `json:"field"`
	Code    string `json:"code"`
	Message string `json:"message"`
}

// Text trims value, checks it against rule and returns the normalized value.
func Text(field, value string, rule TextRule) (string, *FieldError) {
	v := strings.TrimSpace(value)
	if !utf8.ValidString(v) {
		return "", &FieldError{Field: field, Code: "INVALID_ENCODING", Message: "must be valid UTF-8"}
	}
	n := utf8.RuneCountInString(v)
	switch {
	case n < rule.Min:
		return "", &FieldError{Field: field, Code: "TOO_SHORT", Message: fmt.Sprintf("must be at least %d characters", rule.Min)}
	case n > rule.Max:
		return "", &FieldError{Field: field, Code: "TOO_LONG", Message: fmt.Sprintf("must be at most %d characters", rule.Max)}
	case rule.Pattern != nil && n > 0 && !rule.Pattern.MatchString(v):
		return "", &FieldError{Field: field, Code: "INVALID_FORMAT", Message: "has an invalid format"}
	}
	return v, nil
}
```

### Indexing long text

- Do not btree-index unbounded text; index a bounded column, an expression such as
  `lower(email)`, or a hash of the value.
- Use `tsvector` + GIN (PostgreSQL) for full-text search over long content.

## Consequences

### Positive

- Predictable storage and index sizes; oversized input cannot reach the database.
- Users get precise field-level errors; the database still protects against bugs and ad-hoc writes.
- Limits can change without table rewrites.

### Negative / Trade-offs

- Limits are duplicated in Go and SQL and must be kept in sync (integration tests catch drift).
- Raising a limit needs a migration; lowering one needs a data clean-up first.
- Some legitimate long values may be rejected; limits are revisited per product need.

## Alternatives Considered

- **`varchar(n)` everywhere** — same enforcement, but historically harder to alter and easy to
  confuse with byte limits in other engines.
- **Application-only validation** — leaves ad-hoc scripts and other services unchecked.
- **Database-only constraints** — users would see generic constraint errors.
