# ADR golang-090: Derived Instances With `WithOptions`

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-063](063-functional-option.md) (options style, owner), [ADR golang-076](076-public-fields.md)

## Context

[ADR golang-063](063-functional-option.md) makes an `Options` struct the default way to configure a
component. A common follow-up need is a **variant** of an instance that already works: the
same retry policy with fewer attempts, or the same client with a longer timeout. We don't want
to rebuild it from scratch or mutate a shared instance.

The original note proposed that `New()` always return a valid instance with sensible defaults,
and that a `WithOptions`/`WithConfig` method return a **new** instance with the requested
configuration. It gave no rules for validation, for zero values, or for whether the receiver
changes.

## Decision

A component whose settings all have sensible defaults MAY offer `New()`, which returns a
ready-to-use default instance, and a method `WithOptions(Options) (*T, error)`, which returns
a **new, validated copy**. The receiver never changes.

Rules:

- `New()` MUST return a fully valid instance. No further setup may be required.
- `WithOptions` MUST NOT mutate the receiver. It copies the receiver, overlays the non-zero
  fields of `opts`, validates the result and returns the copy. The receiver can therefore be
  shared safely between goroutines.
- Zero-valued fields in `opts` mean "keep the receiver's value". Fields where zero is a
  meaningful value use pointers (same rule as ADR golang-063).
- Validation errors MUST be returned, never silently clamped. `New(opts)` from ADR golang-063
  is equivalent to `New().WithOptions(opts)`, and packages SHOULD implement one in terms of the
  other.
- The method is named `WithOptions` and takes the package's `Options` struct. We do not add
  per-field `WithX` setter methods on the instance, and we do not use functional options for
  this purpose.

```go
package retry

type Retry struct{ opts Options }

func New() *Retry { return &Retry{opts: DefaultOptions()} }

func (r *Retry) WithOptions(o Options) (*Retry, error) {
	next := r.opts
	if o.Attempts != 0 {
		next.Attempts = o.Attempts
	}
	if o.Backoff != 0 {
		next.Backoff = o.Backoff
	}
	if o.Abort != nil {
		next.Abort = append([]error(nil), o.Abort...)
	}
	if err := next.Validate(); err != nil {
		return nil, err
	}
	return &Retry{opts: next}, nil
}

// Usage
base := retry.New()                                        // sensible defaults
quick, err := base.WithOptions(retry.Options{Attempts: 2}) // variant; base is unchanged
```

## Consequences

### Positive
- Every instance is valid from creation, and the sensible configuration is the easy path.
- Variants are cheap and safe to share, because instances are immutable after construction.
- There are no extra option types or setter methods.

### Negative / Trade-offs
- The caller must handle an error when deriving a variant.
- Each `WithOptions` call allocates a copy. That is negligible for configuration objects.
- The overlay logic (non-zero fields win) must be kept in step with the `Options` struct.

## Alternatives Considered
- **Functional options in the constructor:** see ADR golang-063 for why they are not the default.
- **Mutating setters** (`r.SetAttempts(3)`): instances are no longer safe to share.
- **Passing `*Options` that callers may modify later:** the configuration can change after
  validation.
