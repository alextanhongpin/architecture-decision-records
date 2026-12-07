# ADR golang-026: Dual Types (Typed Names for Untyped Payloads)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-022](022-outbox-pattern.md), [ADR golang-030](030-events-library.md), [ADR golang-033](033-custom-types.md)

## Context

Go generics require type parameters to be known at compile time, but much of our data is
polymorphic at runtime: events arrive as JSON with a `name` field and a payload whose shape depends
on that name; messages flow through `chan any`; template data and context values are stored as
`any`. The usual result is scattered `switch name { case "user_created": var p UserCreated ... }`
blocks and unchecked type assertions, where a typo in an event name or a mismatched payload type is
only discovered at runtime.

## Decision

We pair a runtime identifier with its compile-time payload type in a single generic value — a
**dual type** — such as `type Event[T any] string`. The constant carries the wire name (the string)
and the payload type (the type parameter), so marshaling, unmarshaling and type assertions are
checked by the compiler at each use site.

Rules:

- Declare each dual-typed name once, as a package-level `var`/`const` next to its payload type:
  `var UserCreated = event.Name[UserCreatedPayload]("user.created")`. Names follow the event naming
  of [ADR golang-022](022-outbox-pattern.md).
- Encoding uses an envelope `{"name": ..., "data": ...}` with `camelCase` payload fields.
- Decoding with the wrong name returns a sentinel error (`ErrNameMismatch`) wrapped with both
  names; callers use `errors.Is`.
- For dispatch on an unknown name, peek at the name first (decode into a struct with only `name`),
  then look up a handler in a registry keyed by the string; registration is done with the dual type
  so the handler's parameter type matches the payload.
- The same technique applies to typed context keys (`type Key[T any] struct{ name string }` with
  `Value(ctx) (T, bool)`), typed channel messages and template data.
- Do not use dual types when a plain interface or a single concrete type suffices.

### Event names

```go
package event

var ErrNameMismatch = errors.New("event: name mismatch")

type Name[T any] string

type envelope[T any] struct {
	Name string `json:"name"`
	Data T      `json:"data"`
}

func (n Name[T]) Marshal(v T) ([]byte, error) {
	return json.Marshal(envelope[T]{Name: string(n), Data: v})
}

func (n Name[T]) Unmarshal(b []byte) (T, error) {
	var e envelope[T]
	if err := json.Unmarshal(b, &e); err != nil {
		return e.Data, fmt.Errorf("event %s: decode: %w", n, err)
	}
	if e.Name != string(n) {
		var zero T
		return zero, fmt.Errorf("%w: want %s, got %s", ErrNameMismatch, n, e.Name)
	}
	return e.Data, nil
}
```

```go
package user

type CreatedPayload struct {
	UserID string `json:"userId"`
	Name   string `json:"name"`
}

var Created = event.Name[CreatedPayload]("user.created")

// Producer and consumer share the declaration; payload type mismatches do not compile.
b, _ := user.Created.Marshal(user.CreatedPayload{UserID: "u1", Name: "john"})
p, err := user.Created.Unmarshal(b) // p is user.CreatedPayload
```

### Type-safe dispatch registry

```go
type Router struct{ handlers map[string]func(context.Context, []byte) error }

func Handle[T any](r *Router, n event.Name[T], fn func(context.Context, T) error) {
	if r.handlers == nil {
		r.handlers = map[string]func(context.Context, []byte) error{}
	}
	r.handlers[string(n)] = func(ctx context.Context, b []byte) error {
		v, err := n.Unmarshal(b)
		if err != nil {
			return err
		}
		return fn(ctx, v)
	}
}

func (r *Router) Dispatch(ctx context.Context, b []byte) error {
	var head struct{ Name string `json:"name"` }
	if err := json.Unmarshal(b, &head); err != nil {
		return fmt.Errorf("event: decode name: %w", err)
	}
	h, ok := r.handlers[head.Name]
	if !ok {
		return fmt.Errorf("event: no handler for %q", head.Name)
	}
	return h(ctx, b)
}

// usage
event.Handle(router, user.Created, func(ctx context.Context, p user.CreatedPayload) error { ... })
```

### Typed context key

```go
type Key[T any] struct{ name string }

func NewKey[T any](name string) Key[T] { return Key[T]{name} }

func (k Key[T]) With(ctx context.Context, v T) context.Context { return context.WithValue(ctx, k, v) }

func (k Key[T]) Value(ctx context.Context) (T, bool) {
	v, ok := ctx.Value(k).(T)
	return v, ok
}

var RequestID = NewKey[string]("request_id")
```

## Consequences

### Positive
- Wire names and payload types cannot drift apart; mistakes fail at compile time.
- Removes repetitive switch-and-assert code for polymorphic payloads.
- One declaration documents both the name and the schema.

### Negative / Trade-offs
- Decoding a payload whose name is unknown still needs a runtime registry.
- Generic helper signatures are slightly harder to read for newcomers.

## Alternatives Considered
- **`switch` on name with manual unmarshal** — works, but duplicated and error-prone.
- **Reflection-based registries (`map[string]reflect.Type`)** — loses compile-time checking.
- **Code generation from schemas** — appropriate for cross-language contracts (protobuf/Avro);
  heavier than needed for in-repo events.
