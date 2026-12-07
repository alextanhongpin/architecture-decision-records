# ADR golang-074: Generic Type Registry

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-073](073-generic-handler.md), [ADR golang-030](030-events-library.md)

## Context

Sometimes the concrete type is only known at runtime. Examples are dispatching decoded events
or commands to their handler, and looking up a codec per message type. Type parameters can't
express "a map from type to handler for that type". The original note showed a registry
keyed by the type name (`reflect.TypeOf(v).String()`, with pointers dereferenced) that wraps
typed handlers into `func(any) error` closures. The closures use a fast type assertion, so
reflection is needed only to compute the key.

That prototype had some weaknesses:

- Type names are not unique across packages with the same short path, and `String()` can
  collide.
- The map wasn't safe for concurrent registration.
- A wrong type at call time would panic on the assertion.

## Decision

We use a small registry keyed by **`reflect.Type`**. Typed handlers are registered through a
**generic function** that wraps them in a type-asserting closure. Registration happens at
startup, and lookups are read-only and concurrent.

Rules:

- Keys MUST be `reflect.Type`, obtained with `reflect.TypeFor[T]()` (Go 1.22+). We don't use
  type-name strings. Pointer and value types are normalized to the element type in one place.
- Registration MUST use the generic `Register[T]` helper, so the handler signature is
  type-checked. Registering the same type twice returns an error.
- The wrapper MUST use the two-value assertion (`v, ok := x.(T)`) and return an error instead
  of panicking.
- The registry is populated during startup (in the container) and then only read.
  Use `sync.RWMutex` if late registration is ever needed.
- If a string key is needed (e.g. an event type on the wire), use an explicit, versioned name
  registered alongside the type, never `reflect.Type.String()`.

```go
package registry

import (
	"fmt"
	"reflect"
)

type Handler func(v any) error

type Registry struct{ handlers map[reflect.Type]Handler }

func New() *Registry { return &Registry{handlers: map[reflect.Type]Handler{}} }

func Register[T any](r *Registry, fn func(T) error) error {
	t := reflect.TypeFor[T]()
	if _, dup := r.handlers[t]; dup {
		return fmt.Errorf("registry: handler for %v already registered", t)
	}
	r.handlers[t] = func(v any) error {
		tv, ok := v.(T)
		if !ok {
			return fmt.Errorf("registry: want %v, got %T", t, v)
		}
		return fn(tv)
	}
	return nil
}

func (r *Registry) Dispatch(v any) error {
	t := reflect.TypeOf(v)
	if t != nil && t.Kind() == reflect.Pointer {
		t = t.Elem()
		v = reflect.ValueOf(v).Elem().Interface()
	}
	h, ok := r.handlers[t]
	if !ok {
		return fmt.Errorf("registry: no handler for %v", t)
	}
	return h(v)
}

// Usage
reg := registry.New()
_ = registry.Register(reg, func(u UserCreated) error { return nil })
err := reg.Dispatch(UserCreated{ID: "u_1"})
```

## Consequences

### Positive
- Handlers are type-safe at registration, and dispatch is fast (one map lookup plus one
  assertion).
- No reflection-based calling, and no panics on mismatched types.

### Negative / Trade-offs
- Dispatch errors (missing handler) show up at runtime. A startup check against the known
  message types mitigates this.
- Normalizing pointers copies the value on dispatch.

## Alternatives Considered
- **Type-name string keys** (the original prototype): risk of collisions.
- **Type switch in one big function:** fine for a handful of types, but every new type means
  editing a central switch.
- **Reflection `Call`:** slower and loses compile-time signature checks.
