# ADR golang-046: Packaging Distributed State (`dsync`)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-044](044-local-vs-remote-state.md), [ADR golang-009](009-use-distributed-lock.md), [ADR golang-050](050-singleflight.md)

## Context

Most distributed applications share state between instances: circuit breakers, rate limits, caches,
idempotency records, locks, singleflight. Each of these has a local (in-process) counterpart and a
distributed counterpart, and the distributed one is always tied to a specific store (Redis, Postgres,
Consul, etcd), because its correctness depends on that store's primitives (`SET NX PX`, advisory locks,
leases, compare-and-swap).

Without a convention these implementations end up scattered across services and named
inconsistently, and it is unclear which store a given "lock" relies on.

## Decision

Distributed, store-backed coordination primitives live under a shared `dsync` module, in packages
**prefixed with the store they depend on**; local equivalents live in `syncx` and expose the same
interfaces.

Rules:

1. Distributed implementations MUST live under `dsync/` and each package name MUST start with a
   short store prefix: `r` for Redis, `pg` for Postgres, `etcd`/`consul` spelled out. Examples:

   ```
   dsync/
     rlock/          # Redis lease lock (SET NX PX + token)
     pglock/         # Postgres advisory lock
     rratelimit/     # Redis GCRA/token bucket
     rsingleflight/  # Redis-backed singleflight
     pgidempotency/  # Postgres idempotency store
   syncx/            # local counterparts (named to avoid shadowing the standard library's sync)
     ratelimit/
     breaker/
   ```

2. A local and a distributed implementation of the same concept MUST satisfy the same Go interface
   (declared by the consumer or in a small shared package), so callers can switch between them
   ([ADR golang-044](044-local-vs-remote-state.md)).
3. Each `dsync` package MUST document the guarantees it relies on and does not provide (e.g. a Redis
   lock on a single primary is not safe across failover; use fencing tokens for critical sections,
   [ADR golang-009](009-use-distributed-lock.md)).
4. Each `dsync` package MUST declare its behavior when the store is unavailable (fail open/closed).
5. Store clients are injected (e.g. `redis.UniversalClient`, `*pgxpool.Pool`); `dsync` packages never
   create connections or read configuration themselves.

## Consequences

### Positive

- The store dependency is visible in the import path (`dsync/pglock` vs `dsync/rlock`).
- One place to review, test and harden subtle distributed code.
- Swapping local for distributed implementations is a wiring change.

### Negative / Trade-offs

- Several small packages instead of one; some duplication between stores.
- Store-prefixed names are terse and need a short glossary in the module README.
