# ADR golang-037: Anonymous Structs as DTOs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-040](040-mapper-layer.md), [ADR golang-038](038-use-strict-layering.md), [ADR golang-035](035-constructor.md)

## Context

A Data Transfer Object (DTO) is a stateless struct whose only purpose is to carry data from one layer
to another. When every layer declares its own named DTO, callers must import the callee's package
just to build its argument type, which couples layers and can create import cycles. Named DTOs also
tend to accumulate methods, so a "DTO" ends up carrying behavior.

Go's assignability rules offer an alternative: a value of a named struct type is assignable to an
**unnamed (anonymous) struct type** with an identical field list, and vice versa. A type alias
(`type X = struct{...}`) gives the anonymous struct a readable name without making it a new named
type.

## Decision

For DTOs that cross package boundaries (use case inputs/outputs, repository parameters), we MAY
declare them as **type aliases of anonymous structs**. Callers can then pass their own named types
(or literals) with the same fields without importing the callee's package.

Rules:

1. DTO aliases MUST use the alias form `type CreateUserArgs = struct{ ... }`, not a type
   definition.
2. Fields of DTOs that cross packages MUST be exported. Struct types with unexported fields from
   different packages are never identical, so the conversion only works within one package
   otherwise.
3. DTOs MUST stay behavior-free. Converting a value to the anonymous struct strips its methods, which
   is exactly the DTO contract.
4. Field order, names, types and tags must match exactly; a change on either side is a compile
   error, which we accept as an explicit contract check.
5. Use this technique for small, stable shapes. For DTOs whose fields diverge from the domain model
   (renames, computed fields, nested types), write an explicit mapper instead
   ([ADR golang-040](040-mapper-layer.md)).

### Request DTO

```go
package user

// CreateUserArgs is an alias, not a new named type.
type CreateUserArgs = struct {
    Name  string
    Email string
}

func (uc *UseCase) CreateUser(ctx context.Context, args CreateUserArgs) error { /* ... */ }
```

```go
package rest

// The handler declares its own transport type.
type createUserBody struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}

// Struct tags are ignored by conversions (Go 1.8+), so the transport type converts directly.
var body createUserBody
// decode body ...
err := uc.CreateUser(ctx, user.CreateUserArgs(body))
```

Struct tags are part of type identity, so a tagged transport type is not *assignable* to the untagged
alias, but it is *convertible* with an explicit conversion. Keep tags on transport types and pass the
untagged shape inward. (Referencing the alias name here is optional; an anonymous struct literal or
a locally declared identical type works without naming it.)

### Response DTO

Returning an anonymous struct guarantees the caller receives plain data with no methods that could
run business logic or mutate state. The caller may assign it to its own named type to add the
behavior it needs:

```go
type result = struct{ Age int }

func Find() result { return result{Age: 10} }

type Profile struct{ Age int }

func (p Profile) IsAdult() bool { return p.Age >= 18 }

var p Profile = Find() // assignable: identical underlying struct
```

### Same data, different behavior

One data shape can be assigned to different named types that implement different behavior:

```go
type user = struct{ Name string }

type SuperUser struct{ Name string }
func (SuperUser) Sudo() bool { return true }

type RegularUser struct{ Name string }
func (RegularUser) Sudo() bool { return false }

func load() user { return user{Name: "john"} }

var su SuperUser = load()
var u RegularUser = load()
```

## Consequences

### Positive

- Callers do not import the callee's DTO types; layers stay decoupled and import cycles disappear.
- No mapping code for identical shapes.
- DTOs are guaranteed behavior-free.

### Negative / Trade-offs

- Any field change breaks all callers at compile time (by design, but noisy for large structs).
- Anonymous struct literals at the call site are verbose.
- Unfamiliar to some Go developers; godoc shows the alias, not a named type with methods.
- Does not work with unexported fields across packages; differing struct tags require an explicit
  conversion.

## Alternatives Considered

- **Named DTOs in a shared `dto` package:** creates a dependency hub every layer imports.
- **Explicit mappers for every boundary:** still preferred when shapes differ
  ([ADR golang-040](040-mapper-layer.md)).
