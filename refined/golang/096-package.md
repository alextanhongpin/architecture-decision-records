# ADR golang-096: Package Design

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Originally numbered golang-063 (duplicate of `063-functional-option`). Related: [ADR golang-063](063-functional-option.md), [ADR golang-090](090-with-options.md), [ADR golang-060](060-context.md), [ADR golang-018](018-errors-management.md), [ADR golang-024](024-use-concrete-dependencies.md)

## Context

We write many small reusable packages (retry, rate limit, cache, batching). The original note
listed what makes a good package: it does one thing well, is easy to test, can be swapped as a
strategy or a mock, separates side effects, has a clean interface, and handles options,
generics, context, metrics, hooks and errors deliberately. Only options and
"function vs struct" were developed. Its advice to avoid functional options in constructors
also contradicted the original golang-063. That conflict is now settled in ADR golang-063.

## Decision

A package does **one thing**, exposes a **small concrete API** (a struct with methods, built
from an `Options` struct), keeps side effects injectable, and leaves policy decisions such as
logging or retrying to the caller.

### Scope and API
- A package MUST have a single responsibility, named for what it provides (`retry`,
  `ratelimit`), not `util` or `common`.
- It SHOULD separate pure computation from side effects. Time, randomness and I/O are injected
  (for example a `Now func() time.Time` field defaulting to `time.Now`), so results are
  deterministic in tests.
- It MUST NOT log, read env vars or keep global mutable state. It returns errors and lets the
  caller decide (see [ADR golang-048](048-logging-errors.md)).

### Options
- Configuration uses an `Options` struct with named fields and good defaults
  (`DefaultOptions()` or zero means default). If a constructor has more than one or two
  primitive arguments, they SHOULD become an `Options` struct.
- Functional options (`Option func(*Options)`) are for per-call overrides on methods only.
  The full rule is in ADR golang-063. Derived variants use `WithOptions` (ADR golang-090).

```go
h, err := retry.New(retry.Options{Attempts: 10})
err = h.Do(ctx, fn)
```

### Function vs struct
- A package-level function (`retry.Do(fn, ...)`) is simple, but it hard-codes the
  implementation at the call site and can't be substituted.
- We SHOULD expose the behavior as a **struct with methods**. Consumers depend on a small
  interface they define themselves, so they can swap in another strategy or a fake:

```go
type Foo struct {
	Retrier interface {
		Do(ctx context.Context, fn func(context.Context) error) error
	}
}

func (f *Foo) Sync(ctx context.Context) error { return f.Retrier.Do(ctx, f.sync) }
```

- Convenience functions MAY wrap a default instance for scripts and tests.

### Generics
- Go methods cannot declare their own type parameters. When an operation needs a type
  parameter that the struct doesn't have, we write a **generic function** that takes the
  struct (`func Load[T any](c *Cache, key string) (T, error)`), not a generic method
  workaround.

### Context
- A function takes `ctx context.Context` as its first parameter **if it does I/O, blocks, or
  may be cancelled**. Pure functions MUST NOT take a context just for uniformity. See
  [ADR golang-060](060-context.md).

### Errors, metrics and hooks
- Errors: export sentinel or typed errors that callers can check with `errors.Is/As`, and wrap
  with `%w` (ADR golang-018 and [ADR golang-064](064-wrapping-errors.md)).
- Metrics and hooks are optional `Options` fields (callbacks or an interface). A package MUST
  NOT depend on a specific metrics backend.

## Consequences

### Positive
- Packages are small, predictable and easy to fake. Consumers own their interfaces.
- Configuration and side-effect injection work the same way across packages.

### Negative / Trade-offs
- A struct plus options means more code than a bare function for trivial helpers. For those,
  a plain function is fine.
- Injecting clocks and hooks adds fields that most callers never set.

## Alternatives Considered
- **Package-level functions only:** simple, but callers can't substitute them.
- **Functional options in every constructor:** see ADR golang-063.
