# ADR golang-041: Traffic Simulation with Agents

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-039](039-httpreplay.md), [ADR golang-059](059-flow.md)

## Context

Unit and integration tests exercise one code path at a time with fixed inputs. They do not tell us how
the application behaves under realistic, concurrent, mixed traffic. This gap hurts most during large
changes such as a major database version upgrade, a framework migration, or a rewrite of a core
module: we want to replay "a normal day" against the old and new versions and compare.

Concurrency bugs (races, deadlocks, lock contention, duplicate processing) also only show up when many
actors hit the system at the same time.

## Decision

We build a **simulation harness** made of independent, scenario-focused *agents* that drive the
application through its public API, concurrently, against a disposable environment.

Rules:

1. Each agent MUST own one area of behavior and encode its scenarios end to end, e.g. a *Login
   agent* (sign up, log in, wrong password, lockout, password reset) or a *Checkout agent* (add to
   cart, pay, refund).
2. Agents MUST talk to the application only through its public interfaces (HTTP/gRPC), like real
   clients, and MUST assert the outcome of each scenario (expected status codes, resulting state).
3. The harness runs many agents concurrently with configurable count, duration, think time and
   scenario weights, and uses a fixed random seed so runs are reproducible.
4. Every request carries an `X-Request-ID` identifying agent, scenario and step, so application logs
   and flow data ([ADR golang-059](059-flow.md)) can be correlated and visualized per scenario.
5. The harness produces a report per run: scenarios executed, assertion failures, error rates and
   latency percentiles. Two runs (before/after a migration) MUST be comparable side by side.
6. Simulations run against an isolated environment with seeded data, never against production.
   External providers are replaced by replays ([ADR golang-039](039-httpreplay.md)) or sandboxes.
7. A simulation run SHOULD be part of the release checklist for large migrations; it complements,
   and does not replace, unit and integration tests.

## Consequences

### Positive

- Regression testing for migrations based on realistic, mixed traffic rather than single paths.
- Surfaces concurrency issues that sequential tests cannot.
- Scenario-level reports and correlated logs make behavioral differences visible.

### Negative / Trade-offs

- Agents are code that must be maintained as features change.
- Requires a production-like, disposable environment and seed data.
- Assertions on eventually-consistent behavior need tolerances and retries, which can mask real
  issues if set too loosely.

## Alternatives Considered

- **Generic load-testing tools (k6, Vegeta) with static scripts:** good for throughput, weak at
  asserting multi-step business scenarios; can still be used as the load driver.
- **Replaying captured production traffic:** realistic but raises privacy concerns and cannot assert
  outcomes for mutating requests.
