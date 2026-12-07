# ADR frameworks-003: Measuring Package Quality

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR frameworks-002](002-package.md)

## Context

Most code is written to fulfil a use case: as long as it works, it ships. Unit and
integration tests catch functional regressions, but nobody notices when a change makes a
package slower, more memory-hungry, harder to integrate or heavier in dependencies. Beyond
correctness, shared packages ([ADR frameworks-002](002-package.md)) should offer a good
developer experience, easy integration, little code, few dependencies, easy maintenance
and testability — and we want to measure that, not just assert it.

## Decision

Every shared package runs a **quality report in CI on each pull request** that measures
change size, performance, coverage, resource usage and dependencies, compares them with
the previous baseline and the best result ever recorded, and flags regressions beyond
**±10%**. Benchmark history is stored so trends are visible.

### Measures

| Measure | How | Regression flag |
|---|---|---|
| Lines of code changed | `git diff --shortstat` against the base branch | Informational; very large diffs require a split or justification |
| Execution time | `go test -bench=. -count=10 -benchmem`, compared with `benchstat` | > 10% slower (statistically significant per benchstat) |
| Memory / allocations | `-benchmem` (B/op, allocs/op) | > 10% more |
| CPU / memory profile summary | `-cpuprofile` / `-memprofile` top entries for key benchmarks | Informational |
| Code coverage | `go test -coverprofile`, percent of statements | Drop > 1 percentage point, or below the package minimum (default 80%) |
| Dependencies | `go list -m all` count and the list of added/removed modules | Any new direct dependency requires review |

Improvements beyond 10% are also highlighted, so good changes are visible.

### Rules

- Each package **MUST** have benchmarks for its main operations and run them in CI on a
  dedicated, stable runner type (benchmarks on noisy shared runners are not comparable).
- The CI job stores results for the **last 100 runs on the main branch** plus the **best
  (lowest) result ever recorded** per benchmark.
- A pull request is compared with (1) the latest main-branch result and (2) the best
  recorded result; the report shows both diffs.
- Regressions beyond the thresholds fail the check unless the author adds a justification
  label approved by the package owner (e.g. a deliberate trade-off for correctness).
- The report is posted as a pull-request comment in a fixed format (below).
- Developer-experience signals are reviewed per release: size of the public API
  (exported identifiers), lines needed for the canonical usage example, and open issues
  about integration.

### Report format

```text
Package: circuitbreaker            Base: main@4f2c1a9
Lines changed: +120 / -45 (5 files)
Benchmarks (vs main / vs best):
  BenchmarkDoClosed   182 ns/op   +2.1% / +4.0%     0 allocs/op  (=)
  BenchmarkDoOpen      21 ns/op   -8.7% / -1.2%     0 allocs/op  (=)
Coverage: 87.4% (-0.3 pp)
Dependencies: 3 modules (=), no new direct dependencies
Result: PASS
```

### CI sketch

```bash
#!/usr/bin/env bash
set -euo pipefail
go test ./... -run '^$' -bench . -benchmem -count 10 > new.txt
go test ./... -coverprofile cover.out > /dev/null
go tool cover -func cover.out | tail -1
go list -m all | wc -l
benchstat baseline-main.txt new.txt > vs-main.txt
benchstat baseline-best.txt new.txt > vs-best.txt
# a small tool parses vs-*.txt, applies thresholds, posts the PR comment and,
# on main, appends new.txt to history (keeping 100 runs) and updates the best baseline
```

## Consequences

### Positive

- Performance, coverage and dependency regressions are caught at review time.
- History shows long-term trends instead of anecdotes.
- Authors get objective feedback on the quality of their change.

### Negative / Trade-offs

- Benchmarks need stable runners and take CI time.
- Thresholds can produce false positives for very fast benchmarks; benchstat's
  significance test and repeated runs mitigate this.
- Storing history requires a small amount of infrastructure.

## Alternatives Considered

- **Tests only:** catches functional regressions but not performance or dependency creep.
- **Periodic manual reviews:** regressions are found late and attribution is hard.
