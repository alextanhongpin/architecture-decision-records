# ADR golang-034: Handler Interface

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-049](049-semaphore-bulkhead.md), [ADR golang-050](050-singleflight.md)

## Context

Libraries we write (retry, bulkhead, singleflight, background workers, event publishers) all accept a
*handler*: a piece of caller-supplied behavior passed as a first-class value, usually invoked as a
callback.

A handler can be designed either as an interface (`Exec(ctx, T) error`) or as a plain function type.
In the past we mixed both, and each library invented its own shape (`Run`, `Handle`, `Do`, `Exec`,
with or without `context.Context`, with or without a result). This made middleware (decorators for
logging, tracing, retry, timeouts) hard to reuse across libraries.

Forces:

- **Middleware** are decorators: they add behavior without modifying the wrapped handler. They are
  only reusable if handlers share one shape.
- **Hooks** (callbacks into a component's lifecycle) tend to leak internals and are hard to compose.
- Go generics let one definition serve many request/response types, but a generic *interface* has to
  be instantiated (implemented) once per type ("closed" generics), while a generic *function*
  accepts any type at the call site ("open" generics).
- The standard library already shows the adapter trick: `http.HandlerFunc` turns a function into an
  `http.Handler`.

## Decision

Handlers are **function types**, take `context.Context` as the first argument, and follow one naming
rule. Interfaces are only introduced when a caller genuinely needs to carry state, and they are
always paired with a function adapter.

Rules:

1. Handlers MUST be expressed as function types; the canonical shape is the service function:

   ```go
   // Service is the single handler shape shared by our libraries.
   type Service[Req, Res any] func(ctx context.Context, req Req) (Res, error)
   ```

   A handler with no meaningful response returns an empty type (e.g. `struct{}`) or a small status
   value rather than introducing a second shape.
2. `ctx context.Context` MUST be the first parameter. It carries deadlines
   ([ADR golang-007](007-use-timeout.md)), cancellation and request-scoped values, and it lets the
   signature evolve without breaking callers.
3. Naming MUST be consistent: `Do` for operations that return a value and an error, `Exec` for
   operations that return only an error, `Send` for fire-and-forget publishing.
4. Library entry points SHOULD use open generics (generic functions) instead of generic interfaces
   that need one implementation per type:

   ```go
   // Retry works for any result type without a per-type implementation.
   func Retry[T any](ctx context.Context, r Retrier, fn func(context.Context) (T, error)) (T, error) {
       var v T
       err := r.Do(ctx, func(ctx context.Context) error {
           var err error
           v, err = fn(ctx)
           return err
       })
       return v, err
   }
   ```

5. When an interface is needed (e.g. the implementation must carry dependencies), it MUST have a
   function adapter so plain functions still satisfy it:

   ```go
   type Execer[T any] interface {
       Exec(ctx context.Context, v T) error
   }

   type ExecFunc[T any] func(ctx context.Context, v T) error

   func (f ExecFunc[T]) Exec(ctx context.Context, v T) error { return f(ctx, v) }
   ```

6. Cross-cutting behavior (logging, tracing, metrics, retry, timeouts) MUST be added as middleware
   that wraps the function, not by adding hooks to the library:

   ```go
   type Middleware[Req, Res any] func(Service[Req, Res]) Service[Req, Res]

   func WithTimeout[Req, Res any](d time.Duration) Middleware[Req, Res] {
       return func(next Service[Req, Res]) Service[Req, Res] {
           return func(ctx context.Context, req Req) (Res, error) {
               ctx, cancel := context.WithTimeout(ctx, d)
               defer cancel()
               return next(ctx, req)
           }
       }
   }
   ```

7. Lifecycle hooks SHOULD NOT be exposed by application components. To publish internal state
   changes, use an event publisher instead.
8. Type assertions on handler arguments (switching on concrete types inside a generic handler) SHOULD
   be avoided; they couple the handler to specific types. Accept `any` only at true boundaries.

## Consequences

### Positive

- One handler shape means one set of middleware reusable across all libraries.
- Any function, closure or method value can be passed directly; no boilerplate types.
- Open generics avoid writing one implementation per request type.

### Negative / Trade-offs

- Function types cannot carry extra methods; callers that need introspection must use the
  interface + adapter form.
- Stack traces through several middleware layers are deeper and less obvious.
- Returning an empty response type for "command" handlers is slightly unusual for newcomers.

## Alternatives Considered

- **Interface-first handlers** (`command`, `requestReply`, `publisher` interfaces): rejected as the
  default; they force a type per implementation and fragment middleware.
- **Hooks for cross-cutting concerns:** rejected; middleware composes better and keeps the library
  free of observability dependencies.
- **`sync.OnceFunc`/`OnceValue`/`OnceValues`-style shapes** (Go 1.21) without context: used as
  inspiration for limiting generics to at most two type parameters, but we keep `ctx` first.

## References

- [`net/http.HandlerFunc`](https://pkg.go.dev/net/http#HandlerFunc)
- [`sync.OnceValues`](https://pkg.go.dev/sync#OnceValues)
