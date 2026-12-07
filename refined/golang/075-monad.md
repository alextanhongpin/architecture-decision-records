# ADR golang-075: Result and Option Types (Monadic Helpers)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-068](068-pipeline.md), [ADR golang-018](018-errors-management.md), [ADR backend-010](../backend/010-config.md)

## Context

The original ADR proposed monadic patterns (`Monad`, `Result`, `Option`, `Async`, pipelines)
for error handling, optional values and async composition across the codebase. Problems:

- It defined two near-identical types (`Monad[T]` and `Result[T]`).
- Go methods can't take type parameters, so `Map` could only map `T → T`, and
  cross-type chaining needed free functions anyway.
- `Filter` called `fmt.Errorf(errMsg)` with a non-constant format string.
- `Async` ignored the caller's context and created its own 30 s timeout.
- Its `Option`-based config loader silently defaulted missing env vars, which conflicts with
  ADR backend-010.
- Using chains as the general error-handling style contradicts golang-018, which uses explicit
  `if err != nil` with `%w` wrapping.

Some of the idea is still useful: a value-plus-error type is the natural element of a
concurrent pipeline (ADR golang-068), and an explicit optional type helps where the zero value
is a valid value.

## Decision

We provide a **minimal `Result[T]`** for passing value-and-error pairs **as data** (pipeline
items, batch results, promises) and a **minimal `Option[T]`** for "maybe absent" values where
the zero value is meaningful. We do **not** use monadic chaining as a general error-handling
style.

Rules:

- Ordinary control flow MUST use idiomatic `v, err := f(); if err != nil { return …%w… }`
  (ADR golang-018). `Map`/`AndThen` chains are not used for business logic.
- `Result[T]` has exported fields `Value T` and `Err error`, plus the helper `result.Of(v, err)`.
  It is used when an error must travel through a channel or slice. `Unwrap()` returns
  `(T, error)`, so the consumer goes back to idiomatic Go immediately.
- `Option[T]` is used only when the zero value is a legitimate value (e.g. an optional
  `0` discount) and a pointer would be awkward. Otherwise a pointer or a `(T, bool)` return is
  preferred. Its JSON form is the value or `null`.
- Cross-type transformations are free functions (`func Map[T, U any](Result[T], func(T) (U, error)) Result[U]`),
  because methods can't introduce type parameters. They are added only when there is a
  concrete use.
- No `Async`/future type: concurrency uses goroutines + `errgroup`, or pipeline stages, and
  always takes the caller's context.
- Config MUST NOT use `Option` defaults to hide missing required values (ADR backend-010).

```go
package result

type Result[T any] struct {
	Value T
	Err   error
}

func Of[T any](v T, err error) Result[T] { return Result[T]{Value: v, Err: err} }
func Ok[T any](v T) Result[T]            { return Result[T]{Value: v} }
func Fail[T any](err error) Result[T]    { return Result[T]{Err: err} }

func (r Result[T]) Unwrap() (T, error) { return r.Value, r.Err }

func Map[T, U any](r Result[T], fn func(T) (U, error)) Result[U] {
	if r.Err != nil {
		return Fail[U](r.Err)
	}
	return Of(fn(r.Value))
}
```

```go
package option

type Option[T any] struct {
	value T
	ok    bool
}

func Some[T any](v T) Option[T] { return Option[T]{value: v, ok: true} }
func None[T any]() Option[T]    { return Option[T]{} }

func (o Option[T]) Get() (T, bool) { return o.value, o.ok }
func (o Option[T]) Or(def T) T {
	if o.ok {
		return o.value
	}
	return def
}
```

In pipelines, a stage returns `Result[T]` and the sink calls `Unwrap()` (see the example in
ADR golang-068).

## Consequences

### Positive
- Errors can travel through channels and batches without parallel slices or ad-hoc structs.
- The codebase keeps idiomatic Go error handling. The helpers are tiny and easy to read.
- Optional values are explicit where zero is meaningful.

### Negative / Trade-offs
- No fluent chaining. Multi-step logic stays as explicit statements, which is more verbose
  but easier to debug.
- `Option[T]` competes with pointers. Use it sparingly, following the rule above.

## Alternatives Considered
- **Full monadic toolkit** (the original ADR): fights the language and duplicates the error
  model.
- **Third-party FP libraries:** a large API surface and an unfamiliar style for the team.
