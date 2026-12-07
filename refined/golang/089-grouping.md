# ADR golang-089: Grouping Structs by Feature

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-092](092-dynamic-usecase.md), [ADR golang-006](006-repository-pattern.md), [ADR golang-076](076-public-fields.md)

## Context

How granular should structs be? One option is a struct per use case, each with a `Do`
method and its own narrow repository dependency:

```go
type CreateUserUseCase struct{ Repo createUserRepository }
func (uc *CreateUserUseCase) Do(ctx context.Context, req CreateUserRequest) error

type UpdateUserUseCase struct{ Repo updateUserRepository }
func (uc *UpdateUserUseCase) Do(ctx context.Context, req UpdateUserRequest) error
```

The other is a single struct with one method per operation:

```go
type UserUseCase struct{ Repo userRepository }
func (uc *UserUseCase) CreateUser(ctx context.Context, req CreateUserRequest) error
func (uc *UserUseCase) UpdateUser(ctx context.Context, req UpdateUserRequest) error
```

(The original grouped example accidentally declared an empty `UpdateUserUseCase` type. That is
removed here.) The granular form needs a struct and a repository interface per use case, and
the shared `Do` name still takes a different request type for each.

## Decision

We **group use cases by feature**, which is neither one struct per operation nor one per
entity. Repositories are **one struct per aggregate**, and access is narrowed with interfaces.

Rules:

- A use-case struct groups operations that share dependencies and change together, e.g.
  `ManageUser` (create/update/delete) and `SearchUser` (search, with different dependencies
  and scaling characteristics).
- Split a group when its methods need disjoint dependencies, or when it exceeds what one
  reader can hold in their head (rough guide: more than ~7 methods or more than ~5
  dependencies).
- Methods are named verb + noun (`CreateUser`), not `Do` (ADR golang-092).
- **Repositories:** one struct per aggregate (`UserRepository`) implementing all its
  persistence. Each use case depends on a small consumer-side interface listing only the
  methods it uses.

## Consequences

### Positive
- There are fewer types and less wiring than one struct per operation, and responsibilities
  stay clear.
- Narrow interfaces keep test fakes small, even with a single repository struct.

### Negative / Trade-offs
- The grouping boundary is a judgment call. Reviewers enforce the split rule.
- A grouped struct can accumulate dependencies that only one method uses. That is a signal
  to split.

## Alternatives Considered
- **One struct per operation:** maximal isolation, but heavy wiring and repeated boilerplate.
- **One struct per entity:** grows unbounded and mixes unrelated dependencies.
