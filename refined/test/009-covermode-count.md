# ADR test-009: Coverage Profiles with Count Mode

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-008](008-test-steps.md)

## Context

Generating a coverage profile when running tests is good practice. Go's default `set` mode
only records whether each statement ran. Knowing **how often** each line runs gives more
insight: it highlights hot paths worth optimizing and exposes tests that execute the same code
an excessive number of times (e.g. quadratic test setups, see [ADR test-008](008-test-steps.md)).

## Decision

We always generate a coverage profile, using **`-covermode=count`** when the race detector is
off and **`-covermode=atomic`** when running with `-race` (count mode is not safe for
concurrent updates; `-race` defaults to atomic).

```bash
# Without race detection
go test ./... -covermode=count -coverprofile=coverage.out

# With race detection (CI default)
go test ./... -race -covermode=atomic -coverprofile=coverage.out

# Inspect execution counts as a heat map
go tool cover -html=coverage.out
```

## Consequences

### Positive

- Execution counts reveal hot spots and over-executed tests.

### Negative / Trade-offs

- Count/atomic modes are slightly slower than `set`; atomic is the slowest.
