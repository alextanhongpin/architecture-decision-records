# ADR golang-064: Wrapping Errors in Libraries

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-018](018-errors-management.md) (owner of Go error conventions), [ADR golang-027](027-retry-mechanism.md), [ADR golang-096](096-package.md)

## Context

Libraries often let callers control behavior by returning a sentinel error. For example, a
retry helper stops retrying when the callback returns `retry.ErrAborted`. Callers can wrap
that sentinel in several ways:

```go
fmt.Errorf("%w: due to %v", retry.ErrAborted, cause) // single %w
fmt.Errorf("%w: %w", retry.ErrAborted, cause)        // multiple %w (Go 1.20+)
errors.Join(retry.ErrAborted, cause)                 // joined errors
```

(The original note declared `ErrAbort` but used `ErrAborted`, and its first snippet did not
compile. Both are fixed here.) If the library compares with `==`, a type assertion, or the
error string, some of these forms silently stop working. The library also loses the
underlying cause it should report.

## Decision

Libraries **detect** control-flow sentinels with `errors.Is` (and typed errors with `errors.As`)
only. They **preserve** the caller's error when returning it. They **offer a helper** so callers
don't have to choose a wrapping style.

Rules:

- A library MUST check sentinels with `errors.Is(err, ErrX)`, never with `err == ErrX`, a type
  switch on the top-level value, or `strings.Contains(err.Error(), ...)`. `errors.Is` walks
  `%w`, multiple `%w` and `errors.Join` trees, so every wrapping style above works.
- Sentinels MUST be package-level `var ErrX = errors.New("pkg: description")`, with the
  package name as message prefix.
- The library SHOULD provide a constructor that wraps correctly, so the documented usage is
  a single form:

```go
package retry

var ErrAborted = errors.New("retry: aborted")

// Abort marks err as non-retryable while preserving it for errors.Is/As.
func Abort(err error) error {
	if err == nil {
		return ErrAborted
	}
	return fmt.Errorf("%w: %w", ErrAborted, err)
}

func (r *Retry) Do(ctx context.Context, fn func(context.Context) error) error {
	var err error
	for attempt := 0; attempt < r.opts.Attempts; attempt++ {
		if err = fn(ctx); err == nil || errors.Is(err, ErrAborted) {
			return err // return the caller's error as-is; it still matches ErrAborted
		}
		if err := sleep(ctx, r.backoff(attempt)); err != nil {
			return err
		}
	}
	return fmt.Errorf("retry: %d attempts exhausted: %w", r.opts.Attempts, err)
}

// Caller
return retry.Abort(fmt.Errorf("charge declined: %w", ErrCardDeclined))
```

- When the library returns a caller's error, it MUST NOT replace it with its own sentinel.
  It returns it unchanged or wraps it with `%w`, so `errors.Is(err, ErrCardDeclined)` still
  works for the caller.
- Code that inspects an error MUST NOT depend on the order or nesting of joined errors.

## Consequences

### Positive
- Callers can wrap however they like, and detection still works.
- The original cause stays available for logging and for `errors.Is/As` higher up.
- One documented helper (`retry.Abort`) makes the intent explicit at the call site.

### Negative / Trade-offs
- `errors.Is` walks the whole tree, which is slightly slower than `==`. This is negligible
  outside hot loops.
- Error strings get longer when sentinels and causes are combined.

## Alternatives Considered
- **Typed control error** (`type AbortError struct{ Err error }` + `errors.As`): equivalent.
  It is preferred when the abort carries data (e.g. a retry-after hint).
- **Separate return value** (`fn() (stop bool, err error)`): explicit, but it clutters every
  callback signature.
