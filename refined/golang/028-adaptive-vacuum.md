# ADR golang-028: Adaptive Vacuum for Periodic Cleanup

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-029](029-ttl.md), [ADR golang-042](042-cache-patterns.md)

## Context

In-process structures that accumulate garbage — a local cache with expiring keys, a map of
idempotency/dedup entries, a registry of finished jobs — need periodic cleanup ("vacuum"). The
naive approach runs cleanup on a fixed ticker, and picking the interval is a trade-off with no good
answer:

- **Too long:** memory grows with dead entries, and each cleanup scans a large map while holding
  the lock for a long time (latency spikes).
- **Too short:** we scan constantly even when nothing changed, holding the lock frequently and
  burning CPU.

The load is not constant: bursts of writes need frequent cleanup; idle periods need almost none.
(The original draft was titled "Vacumn"; the file slug is corrected to *vacuum*.)

## Decision

Trigger cleanup adaptively from **both** the number of changes since the last run and the time
elapsed, using a list of `(threshold, interval)` rules — the same model as Redis `save` snapshot
rules. A rule fires when *at least `threshold` changes* have happened *and at least `interval`* has
passed since the last run. Larger thresholds pair with shorter intervals.

Default rules (tunable per use):

| Changes since last run ≥ | Time since last run ≥ |
|---|---|
| 10 000 | 10s |
| 1 000 | 20s |
| 100 | 30s |
| 10 | 60s |
| 1 | 120s |

Rules:

- The structure increments an atomic change counter on every write/expiring insert; the vacuum
  goroutine checks the rules on a cheap ticker (e.g. every second), not by scanning.
- After a run, the counter resets to zero and `lastRun` is set to now.
- With zero changes, no rule fires and no scan happens.
- Cleanup MUST NOT hold the main lock for the whole scan on large maps: collect expired keys under a
  read lock (or scan in bounded batches), then delete in small write-locked batches.
- The vacuum goroutine is owned by the structure's `Run(ctx)` method and stops on context
  cancellation ([ADR golang-005](005-graceful-shutdown.md)); no goroutines started from
  constructors.
- When expiry times are known per key, prefer deadline-driven cleanup ([ADR golang-029](029-ttl.md));
  adaptive vacuum is for cases where garbage is only detectable by scanning.
- Export metrics: runs, entries removed, scan duration.

### Implementation

```go
package vacuum

type Rule struct {
	Threshold int64
	Interval  time.Duration
}

var DefaultRules = []Rule{
	{10_000, 10 * time.Second},
	{1_000, 20 * time.Second},
	{100, 30 * time.Second},
	{10, time.Minute},
	{1, 2 * time.Minute},
}

type Vacuum struct {
	Rules   []Rule
	Clean   func(ctx context.Context) (removed int)
	Tick    time.Duration // how often rules are evaluated; default 1s
	changes atomic.Int64
}

// Touch records a change. Call it on every write.
func (v *Vacuum) Touch() { v.changes.Add(1) }

func (v *Vacuum) due(elapsed time.Duration) bool {
	n := v.changes.Load()
	for _, r := range v.Rules {
		if n >= r.Threshold && elapsed >= r.Interval {
			return true
		}
	}
	return false
}

func (v *Vacuum) Run(ctx context.Context) error {
	tick := cmp.Or(v.Tick, time.Second)
	t := time.NewTicker(tick)
	defer t.Stop()
	last := time.Now()
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case now := <-t.C:
			if !v.due(now.Sub(last)) {
				continue
			}
			v.changes.Store(0)
			last = now
			v.Clean(ctx)
		}
	}
}
```

## Consequences

### Positive
- Cleanup frequency follows load: frequent under write bursts, rare when idle.
- No full scans when nothing changed; lower average CPU and lock contention.
- Simple, explainable configuration borrowed from Redis.

### Negative / Trade-offs
- Dead entries may live up to the longest interval under very low write rates.
- Rules need tuning per structure; defaults may not fit every workload.
- Requires discipline to call `Touch` on every write.

## Alternatives Considered
- **Fixed interval** — simple, but either wasteful or too slow. Rejected as the default.
- **Clean on every write** — bounded memory, but adds latency to the write path.
- **Deadline queue** — best when per-key expiry is known; see ADR golang-029.

## References
- [Redis persistence: snapshotting (`save` rules)](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
