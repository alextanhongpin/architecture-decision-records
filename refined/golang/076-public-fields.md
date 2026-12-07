# ADR golang-076: Public Fields

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges golang-084 (public vs private fields). Related: [ADR golang-063](063-functional-option.md), [ADR golang-035](035-constructor.md), [ADR golang-086](086-remove-constructor.md), [ADR golang-085](085-container.md), [ADR golang-072](072-dependency-injection.md)

## Context

Go controls visibility by capitalization. Structs with many settings or dependencies end up
with long positional constructors (order matters, which is error-prone), or with getters and
setters that add nothing. Two original ADRs covered this:

- golang-076, a short note: prefer public fields, assign defaults in the constructor, use
  interfaces to restrict which methods consumers can call, and keep constructors only for
  mandatory fields, sane defaults and atomic multi-field updates.
- golang-084, a long version with examples. It contradicted itself in places: an unexported
  `userService` with exported fields, returned as an interface, then type-asserted back in
  tests; a four-argument constructor even though the fields were public; a builder whose
  `WithTLS` panicked. It also used `interface{}` loggers and snake_case JSON/YAML tags on
  config structs.

They are merged here.

## Decision

Structs that hold **configuration, data or dependencies** use **exported fields**, set with
named struct literals. **Behavior is restricted by interfaces** at the consumer, not by hiding
fields. **Private fields** are kept for internal state with invariants. Constructors exist
only when they add something.

### Use public fields for
- **Options/config structs.** Validate them with a `Validate() error` method (ADR golang-063).
- **DTOs, requests/responses and entities' plain data.**
- **Dependencies of services, use cases, repositories and handlers** (`Repo`, `Clock`,
  `Logger`). The container sets them, and tests replace them by assignment (ADR golang-085).

### Use private fields for
- Mutable internal state guarded by a mutex or atomics (counters, caches, buffers).
- Values with invariants that must change together, or derived values.
- Implementation details that may change without notice.

### Rules
- Consumers depend on **interfaces** that expose only the methods they need. Exported fields
  are therefore not reachable through the interface, and we don't need to make fields private
  to prevent misuse.
- After construction, code MUST NOT mutate a shared component's dependency or option fields.
  Configure first, then use. Tests may swap fields on their own instances.
- A **constructor** is written only when it does one of the following:
  - enforces mandatory values;
  - initializes non-zero internals (maps, channels, mutex-guarded state);
  - validates.
  Otherwise use a struct literal (ADR golang-086). Constructors MUST NOT just copy every
  argument into a matching public field.
- If changing one setting must update several fields consistently, provide a method that
  performs the change atomically, rather than asking callers to set fields individually.
- Do not add getters/setters for public data. A read-only accessor is fine for private state
  (`Counter.Value()`).
- Config structs loaded from env use `env` tags (ADR backend-010). API DTOs use `camelCase`
  JSON tags (ADR backend-001).

```go
// Dependencies: public fields, interfaces owned by the consumer.
type RegisterUser struct {
	Users interface {
		Create(ctx context.Context, u *User) error
	}
	Events interface {
		Publish(ctx context.Context, e any) error
	}
	Now func() time.Time
}

func (uc *RegisterUser) Do(ctx context.Context, req RegisterRequest) (*User, error) {
	u := &User{ID: uuid.NewString(), Email: strings.ToLower(req.Email), CreatedAt: uc.Now()}
	if err := uc.Users.Create(ctx, u); err != nil {
		return nil, fmt.Errorf("creating user: %w", err)
	}
	return u, nil
}

// Wiring (container) and tests use the same struct literal.
uc := &usecase.RegisterUser{Users: repo, Events: outbox, Now: time.Now}
ucTest := &usecase.RegisterUser{Users: &fakeUsers{}, Events: &fakeEvents{}, Now: fixedClock}
```

```go
// Private state with invariants: constructor plus methods.
type Counter struct {
	value    atomic.Int64
	lastSeen atomic.Int64 // unix seconds
}

func (c *Counter) Inc(now time.Time) int64 {
	c.lastSeen.Store(now.Unix())
	return c.value.Add(1)
}

func (c *Counter) Value() int64 { return c.value.Load() }
```

## Consequences

### Positive
- No long positional constructors, and named fields document themselves.
- Tests substitute dependencies by assignment, with no mocks-through-constructors gymnastics.
- One wiring style shared by the container and the tests.

### Negative / Trade-offs
- Public fields become part of the API. Renaming them is a breaking change for library
  packages.
- Nothing stops a caller from mutating fields after construction. We rely on convention and
  interfaces.
- Mandatory dependencies left nil are only detected at runtime. Container tests that build
  the full graph catch this.

## Alternatives Considered
- **Private fields + positional constructors:** order-sensitive, and verbose as structs grow.
- **Functional options for dependencies:** rejected in ADR golang-063.
- **Builders with fluent setters** (from golang-084): extra type and mutable intermediate state.
  A struct literal does the same.
