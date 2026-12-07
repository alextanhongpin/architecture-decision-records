# ADR golang-045: Even Batch Sizes

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-031](031-dataloader.md), [ADR golang-036](036-batch-idempotency.md)

## Context

When processing items in batches we usually configure a maximum batch size and slice greedily. With a
maximum of 10 and 21 items, greedy slicing produces:

```
batch 1: 10
batch 2: 10
batch 3: 1
```

The last batch is tiny: it pays the full fixed cost of a batch (round trip, transaction, API call) for
one item, and with parallel workers the batches finish unevenly, so total time is driven by the
largest batches while one worker sits idle.

## Decision

When the total number of items is known up front, we split them into the **minimum number of batches
allowed by the maximum size, with sizes as equal as possible** (differing by at most one).

```
batches = ceil(n / max)     = ceil(21 / 10) = 3
size    = n / batches       = 21 / 3        = 7   → 7, 7, 7
```

When `n` is not divisible by `batches`, the first `n % batches` batches get one extra item
(e.g. 23 items, max 10 → 3 batches of 8, 8, 7).

```go
// EvenBatches splits items into the fewest batches of at most max items,
// with sizes differing by at most one.
func EvenBatches[T any](items []T, max int) [][]T {
    if max <= 0 {
        panic("EvenBatches: max must be positive")
    }
    n := len(items)
    if n == 0 {
        return nil
    }
    count := (n + max - 1) / max
    size, extra := n/count, n%count

    out := make([][]T, 0, count)
    for i, start := 0, 0; i < count; i++ {
        end := start + size
        if i < extra {
            end++
        }
        out = append(out, items[start:end])
        start = end
    }
    return out
}
```

Rules:

1. Batch helpers MUST use even splitting when the total is known.
2. Streaming producers, where the total is unknown, keep greedy batching with a size limit plus a
   flush timeout (as in the dataloader, [ADR golang-031](031-dataloader.md)).
3. The configured maximum remains a hard limit (provider limits, SQL parameter limits); even
   splitting never exceeds it.

## Consequences

### Positive

- Fewer tiny batches; per-batch overhead is amortized evenly.
- Parallel workers finish at about the same time.
- Same number of batches as greedy slicing, so no extra round trips.

### Negative / Trade-offs

- Requires knowing the total up front.
- Batch sizes vary between runs as `n` changes, which can make per-batch metrics slightly less
  uniform.
