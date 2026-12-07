# ADR golang-078: Error Tags

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-018](018-errors-management.md) (error model, owner), [ADR golang-080](080-error-namespace.md), [ADR infra-005](../infra/005-error-tags.md) (log tags), [ADR golang-048](048-logging-errors.md)

## Context

Wrapping with `fmt.Errorf("register failed: %w", err)` adds context, but only as free text,
which is hard to grep or filter on in logs. The original note proposed attaching **tags** that
each use case declares, such as `user.ErrNotFound.Tag("register")`, built with a third-party
`causes` package. [ADR infra-005](../infra/005-error-tags.md) asks for tags in logs for the
same reason: filtering by keyword, especially for stateful processes such as state machines,
reconciliation and external API calls.

Tags must not compete with error **codes**. Under golang-018, the code (`SCREAMING_SNAKE_CASE`,
e.g. `USER_NOT_FOUND`) identifies *what* went wrong and drives HTTP mapping. Tags only add
*where/in which flow* it happened.

## Decision

An error can carry a set of lowercase **tags** naming the use case, step or process it passed
through. Tags are added with a standard-library-compatible wrapper. They are collected from
the whole error chain and logged under the key **`tags`**. They never affect `errors.Is/As`,
codes or HTTP status.

Rules:

- Tags are lowercase `snake_case` keywords (`register`, `send_welcome_email`,
  `payment_capture`). They are not sentences and contain no IDs or PII.
- `errs.Tag(err, tags...)` wraps `err` and preserves `errors.Is/As`. It returns `nil` when
  `err` is nil.
- Use cases MAY declare tagged sentinels for their flow:
  `var ErrRegisterUserNotFound = errs.Tag(user.ErrNotFound, "register")`. Then
  `errors.Is(err, user.ErrNotFound)` is still true.
- `errs.Tags(err)` returns the de-duplicated tags of the entire chain (including
  `errors.Join` branches), ordered from outermost to innermost.
- At the logging boundary (ADR golang-048), errors are logged with `"error", err` and
  `"tags", errs.Tags(err)`. The same `tags` key is used for non-error state logs
  (ADR infra-005), so one filter finds both.
- Tags are **not** exposed in API responses.

```go
package errs

import "errors"

type tagged struct {
	err  error
	tags []string
}

func (t *tagged) Error() string { return t.err.Error() }
func (t *tagged) Unwrap() error { return t.err }

func Tag(err error, tags ...string) error {
	if err == nil {
		return nil
	}
	return &tagged{err: err, tags: tags}
}

func Tags(err error) []string {
	seen := map[string]bool{}
	var out []string
	var walk func(error)
	walk = func(e error) {
		for e != nil {
			if t, ok := e.(*tagged); ok {
				for _, tag := range t.tags {
					if !seen[tag] {
						seen[tag] = true
						out = append(out, tag)
					}
				}
			}
			if j, ok := e.(interface{ Unwrap() []error }); ok {
				for _, inner := range j.Unwrap() {
					walk(inner)
				}
				return
			}
			e = errors.Unwrap(e)
		}
	}
	walk(err)
	return out
}
```

```go
// Use case
if err := uc.Mailer.SendWelcome(ctx, u); err != nil {
	return errs.Tag(fmt.Errorf("sending welcome email: %w", err), "register", "send_welcome_email")
}

// Boundary
slog.ErrorContext(ctx, "request failed", "error", err, "tags", errs.Tags(err))
// {"level":"ERROR","msg":"request failed","error":"sending welcome email: ...","tags":["register","send_welcome_email"],"request_id":"..."}
```

## Consequences

### Positive
- Logs can be filtered by flow or step without parsing free-text messages.
- The tagging scheme is shared with infra-005 state logs.
- It is standard-library compatible, with no third-party error package.

### Negative / Trade-offs
- Another concept next to codes and wrap messages. Developers must remember that tags never
  drive behavior.
- Tag vocabularies can drift. We keep tags as constants in the use-case package.

## Alternatives Considered
- **Wrap messages only:** unstructured and inconsistent wording.
- **Encode the flow into the error code** (`REGISTER_USER_NOT_FOUND`): explodes the number of
  codes and breaks HTTP mapping by code.
- **Third-party `causes` library** (from the original note): unnecessary dependency.
