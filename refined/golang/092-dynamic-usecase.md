# ADR golang-092: Naming Use-Case Methods

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-089](089-grouping.md), [ADR golang-060](060-context.md)

## Context

Grouped use cases (ADR golang-089) expose several methods instead of a single `Do`. We need a
consistent naming and parameter convention so methods read naturally and stay predictable.
The original note proposed "verb, noun with config", e.g. `SearchUser(ctx, query, limit)`, and
plain "verb, noun" when no configuration is needed, e.g. `OpenPage(ctx, url)`.

## Decision

Use-case methods are named **verb + noun** (`CreateUser`, `OpenPage`, `SearchUsers`). The
subject comes first in the parameters, followed by its configuration.

Rules:

- The name starts with an imperative verb followed by the domain noun: `SearchUsers`,
  `CancelOrder`. Don't use generic names (`Do`, `Handle`, `Process`) on grouped structs.
- `ctx context.Context` comes first when the method does I/O (ADR golang-060). Then the
  subject (`query`, `url`, `id`), then the configuration.
- With **up to two** simple configuration values, pass them positionally:
  `SearchUsers(ctx, query, limit)`. With more, or with optional values, use a request struct:
  `SearchUsers(ctx, SearchUsersRequest{Query: q, Limit: 20, Cursor: c})`.
- With no configuration, use just verb + noun: `OpenPage(ctx, url)`.
- Use plural nouns for operations that return collections (`ListOrders`, `SearchUsers`) and
  singular for single entities (`GetOrder`).

## Consequences

### Positive
- Call sites read like sentences, and similar operations look alike across features.
- There is a clear threshold for when to introduce a request struct.

### Negative / Trade-offs
- Changing from positional parameters to a request struct is a signature change.
  Choose a request struct early for APIs likely to grow.
