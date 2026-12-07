# ADR golang-063: Configuration Options and Functional Options

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-090](090-with-options.md) (derived instances via `WithOptions`), [ADR golang-076](076-public-fields.md) (public fields), [ADR golang-096](096-package.md) (package design), [ADR golang-035](035-constructor.md), [ADR golang-086](086-remove-constructor.md)

## Context

Components such as HTTP clients, retry handlers, caches and DB wrappers have a few required
dependencies and many optional settings. The original ADR said to use functional options
(`New(opts ...Option)`) for every such component and showed long examples (HTTP client, server,
DB, cache). Several sibling ADRs disagree. ADR golang-096 (package design) says functional
options in constructors are usually a bad idea. ADR golang-035 says to avoid them. ADR golang-076
says to prefer public fields, and ADR golang-090 says to create a valid instance with `New()`
and derive configured copies with `WithOptions`.

Functional options do have real strengths: callers can add new options without breaking
changes, defaults stay in one place, and they work well for per-call overrides. They also have
costs. Each setting needs an extra exported function, defaults are hidden from the caller,
and options that mutate the target object directly can leave it half-configured.

This ADR gives the single team rule for how components are configured.

## Decision

We configure optional settings with a plain **`Options` struct with public fields**.
Functional options (`type Option func(*Options)`) are reserved for **per-call overrides on
methods** and for **published libraries** with many evolving optional settings. Even then,
they only modify an `Options` struct, never the component itself.

Rules, in order of preference:

1. **Required dependencies** MUST be explicit: constructor parameters, or public fields that
   the container sets (see ADR golang-076 and [ADR golang-085](085-container.md)). They MUST
   NOT be functional options.
2. **Optional configuration** SHOULD be an `Options` struct with public, named fields:
   - Its zero value MUST mean "use the default", or the package MUST provide
     `DefaultOptions()`.
   - The constructor fills defaults and validates. It returns an error when a value is invalid.
3. **Functional options** MAY be used:
   - on **methods**, to override part of the policy for one call
     (`r.Do(ctx, fn, retry.WithAttempts(3))`);
   - in **published library constructors** where options are many and expected to grow.
   They MUST NOT be the default style for application-internal constructors.
4. **Configured variants** of an existing, valid instance use `WithOptions` (see
   ADR golang-090).
5. **Naming:** the struct is `Options` (it holds all options). A functional option is
   `Option func(*Options)` (it changes one option). Option constructors use the `With` prefix
   plus the field name (`WithAttempts`, `WithTLSConfig`).
6. Options MUST NOT do I/O or panic. Validation happens once, after all options are applied.

### Example: options struct (default style)

```go
package retry

import (
	"context"
	"errors"
	"time"
)

type Options struct {
	Attempts int           // 0 means default (3)
	Backoff  time.Duration // 0 means default (100ms)
	Abort    []error       // stop retrying when errors.Is matches any of these
}

func DefaultOptions() Options { return Options{Attempts: 3, Backoff: 100 * time.Millisecond} }

func (o Options) withDefaults() Options {
	d := DefaultOptions()
	if o.Attempts == 0 {
		o.Attempts = d.Attempts
	}
	if o.Backoff == 0 {
		o.Backoff = d.Backoff
	}
	return o
}

func (o Options) Validate() error {
	if o.Attempts < 1 {
		return errors.New("retry: attempts must be >= 1")
	}
	return nil
}

type Retry struct{ opts Options }

func New(opts Options) (*Retry, error) {
	opts = opts.withDefaults()
	if err := opts.Validate(); err != nil {
		return nil, err
	}
	return &Retry{opts: opts}, nil
}

// Usage
r, err := retry.New(retry.Options{Attempts: 10})
```

### Example: functional options for per-call overrides

```go
type Option func(*Options)

func WithAttempts(n int) Option     { return func(o *Options) { o.Attempts = n } }
func WithAbort(errs ...error) Option { return func(o *Options) { o.Abort = append(o.Abort, errs...) } }

func (r *Retry) Do(ctx context.Context, fn func(context.Context) error, overrides ...Option) error {
	opts := r.opts // copy; the receiver is never mutated
	opts.Abort = append([]error(nil), r.opts.Abort...)
	for _, o := range overrides {
		o(&opts)
	}
	if err := opts.Validate(); err != nil {
		return err
	}
	return run(ctx, opts, fn)
}

// Same policy, but only 3 attempts, and stop immediately if the circuit is open.
err := r.Do(ctx, call, retry.WithAttempts(3), retry.WithAbort(ErrCircuitOpen))
```

If a method gathers many overrides, it SHOULD be split instead. Declare a second configured
instance (`r.WithOptions(...)`, ADR golang-090) or wrap the method.

### Testing

Options are plain data, so we test them with table-driven tests on `Options`/`Validate`
and on the resulting behavior. There is no need to inspect private fields.

## Consequences

### Positive
- One consistent style. Callers see all settings and defaults in one struct literal, which is
  easy to construct from typed config.
- The constructor validates once, and components are never half-configured.
- Per-call overrides stay possible without a second API.

### Negative / Trade-offs
- If a field's zero value is a meaningful setting (e.g. `Attempts: 0` meaning "no retry"),
  zero-means-default can't express it. Use a pointer field or a distinct sentinel there and
  document it.
- Published libraries using functional options will look different from internal code. That
  is intended, and limited by rule 3.

## Alternatives Considered
- **Functional options everywhere** (the original ADR): rejected as the default. It adds
  boilerplate and hides defaults, and the examples mutated the target object directly.
- **Builder pattern:** more types and mutable intermediate state for no gain over a struct literal.
- **Long positional constructors:** argument order matters, which is error-prone. Rejected.

## References
- Dave Cheney, "Functional options for friendly APIs"
- Rob Pike, "Self-referential functions and the design of options"
