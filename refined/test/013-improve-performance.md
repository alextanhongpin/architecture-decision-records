# ADR test-013: Measuring Performance Improvements

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-009](009-covermode-count.md), [ADR infra-006](../infra/006-chaos-monkey.md)

## Context

"We made it faster" needs evidence. This applies not just to tests but to anything we measure
(service metrics, KPIs). Performance improvement can mean:

- more work (cycles, operations) in the same amount of time;
- less CPU/memory for the same workload;
- more requests at the same latency.

To answer "is A better than B?" we must compare like for like.

## Decision

Performance claims are backed by a **controlled A/B comparison**: the same workload and
environment, with one variable changed, measured repeatedly and compared statistically.

Rules:

- Fix all variables except the one under test (hardware, input size, concurrency, data,
  versions).
- Define the metric and its direction up front: **lower is better** for latency, CPU, memory
  and allocations per operation; **higher is better** for throughput (ops/s, requests/s at a
  given latency).
- Repeat measurements and compare distributions, not single runs.
- Report the change as a relative difference: `(new - old) / old * 100%`.

Go micro-benchmarks:

```bash
go test -run='^$' -bench=. -benchmem -count=10 ./... > old.txt
# apply change
go test -run='^$' -bench=. -benchmem -count=10 ./... > new.txt
benchstat old.txt new.txt   # reports deltas and statistical significance
```

Service-level changes use load tests with identical traffic profiles and compare RED metrics
(throughput at a fixed p99 latency) ([ADR infra-006](../infra/006-chaos-monkey.md)).

## Consequences

### Positive

- Optimizations are justified by data; regressions are detected.

### Negative / Trade-offs

- Controlled measurements take time and stable environments (noisy CI runners distort results).
