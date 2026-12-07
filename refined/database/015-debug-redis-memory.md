# ADR database-015: Debugging and Controlling Redis Memory

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-035](../backend/035-redis-naming.md) and [ADR database-012](012-redis-convention.md) (key naming, TTL rule), [ADR database-013](013-logging.md), [ADR database-018](018-rate-limit.md)

## Context

Redis keeps everything in memory, so memory problems turn directly into evictions, latency
spikes, OOM kills or refused writes. The usual causes:

| Issue | Symptom | Typical root cause |
|---|---|---|
| Leak | Steady growth of `used_memory` | Keys without TTL, abandoned sessions, unbounded key generation |
| Large keys | Latency spikes, slow `DEL`, blocked event loop | Big JSON blobs, unbounded lists/sets/hashes |
| Key explosion | Sudden growth in key count | Per-request or per-timestamp keys |
| Fragmentation | `used_memory_rss` far above `used_memory` | Churn of variable-sized values |
| Wrong eviction policy | Important keys evicted, or writes fail with OOM | `maxmemory-policy` not chosen for the workload |

The original draft proposed an in-app monitor that ran a full `SCAN` plus `MEMORY USAGE` on every
key every 30 seconds in each instance. It also proposed "defragmenting" by copying keys to a
temp key and renaming them, which is not atomic, loses concurrent writes and reverses lists. It
proposed deleting "expired" keys found by `SCAN` (Redis never returns them, so this does nothing),
changing server config with `CONFIG SET` from application code, and running a non-existent
`MEMORY USAGE-BYTES` command. It also grouped keys by their first segment, which under our naming
convention is just the environment. This version keeps the intent (prevent, monitor, diagnose,
fix) and drops the unsafe parts.

## Decision

We control Redis memory with four measures: **prevention rules** enforced in code review and
configuration, **continuous metrics from `redis_exporter`** with alerts, a **runbook of read-only
diagnostics**, preferably run against a replica, and an **on-demand sampled key analyzer** that
groups usage by key pattern. Server configuration is managed as code. Applications never
change it at runtime.

### Prevention (MUST)

- Every key MUST follow `<env>:<service>:<entity>:<id>[:<attr>]` and MUST have a TTL unless the
  exception is documented next to the key definition ([ADR backend-035](../backend/035-redis-naming.md)).
- Each instance MUST set `maxmemory` explicitly and choose `maxmemory-policy` per workload:
  - `allkeys-lru` (or `allkeys-lfu`) for pure caches;
  - `volatile-lru` or `noeviction` for instances that hold locks, rate-limit state or other
    data that must not disappear silently. Such instances need memory alerts with headroom.
- Values SHOULD stay below 100 KB. Keys above 1 MB are defects to fix. Collections that can
  grow without bound (lists, sets, sorted sets, streams) MUST be capped (`LTRIM`, `XADD MAXLEN`,
  `ZREMRANGEBYRANK`) or sharded by a bounded sub-key.
- Small objects SHOULD be stored as hashes, which use the compact listpack encoding, rather than
  as many tiny string keys or large JSON strings.
- Deleting large keys MUST use `UNLINK` (non-blocking), not `DEL`. We enable
  `lazyfree-lazy-eviction`, `lazyfree-lazy-expire` and `lazyfree-lazy-server-del`.
- `KEYS` MUST NOT be used outside local development. Use `SCAN` with `COUNT`.
- Active defragmentation (`activedefrag yes`, `active-defrag-ignore-bytes 100mb`,
  `active-defrag-threshold-lower 10`) is set in the server configuration/parameter group under
  version control, not with `CONFIG SET` from services.

### Monitoring and alerts

We scrape every instance with `redis_exporter` and alert on:

| Alert | Condition (for 10m) |
|---|---|
| `RedisMemoryHigh` | `redis_memory_used_bytes / redis_memory_max_bytes > 0.85` |
| `RedisFragmentationHigh` | `redis_mem_fragmentation_ratio > 1.5` **and** `redis_memory_used_bytes > 100MB` (ratio is meaningless for tiny datasets) |
| `RedisEvictions` | `rate(redis_evicted_keys_total[5m]) > 0` on instances with a non-evicting role |
| `RedisKeyGrowth` | `deriv(redis_db_keys[1h])` above the service's expected growth |
| `RedisLatency` | `redis_commands_duration_seconds_total` p99 or `LATENCY LATEST` events above 100 ms |

`latency-monitor-threshold 100` and `slowlog-log-slower-than 10000` (10 ms) are part of the
server configuration so the runbook has data to read.

### Diagnostics runbook (read-only)

Run against a replica when one exists. Authenticate through `REDISCLI_AUTH`, never `-a` on the
command line, where it would show up in process lists and shell history.

```bash
#!/usr/bin/env bash
# redis-memory-report.sh — read-only memory diagnostics
set -euo pipefail
: "${REDIS_HOST:=localhost}" "${REDIS_PORT:=6379}"   # REDISCLI_AUTH read from env if set
cli() { redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" "$@"; }

echo "== memory overview";   cli INFO memory | grep -E '^(used_memory|used_memory_rss|used_memory_peak|maxmemory|maxmemory_policy|mem_fragmentation_ratio):'
echo "== keyspace";          cli INFO keyspace
echo "== evictions/expiry";  cli INFO stats | grep -E '^(evicted_keys|expired_keys|keyspace_hits|keyspace_misses):'
echo "== memory doctor";     cli MEMORY DOCTOR
echo "== memory stats";      cli MEMORY STATS
echo "== biggest keys";      cli --bigkeys -i 0.01      # -i sleeps between SCAN batches
echo "== biggest by memory"; cli --memkeys -i 0.01
echo "== top patterns (sample of 10k keys, <env>:<service>:<entity>)"
cli --scan --count 1000 | head -10000 | awk -F: '{print $1":"$2":"$3}' | sort | uniq -c | sort -nr | head -20
echo "== slowlog";           cli SLOWLOG GET 10
echo "== latency";           cli LATENCY DOCTOR
```

### Sampled key analyzer

For questions the runbook cannot answer ("which entity type owns the memory?", "which keys
have no TTL?"), we run an analyzer as a **CLI or one-off job**, not as a loop inside every
service instance. It samples keys and throttles itself.

```go
package redismem

import (
	"context"
	"fmt"
	"strings"
	"time"

	"github.com/redis/go-redis/v9"
)

type PatternStats struct {
	Pattern     string
	Keys        int64
	Bytes       int64
	NoTTL       int64
	LargestKey  string
	LargestSize int64
}

// Analyze samples up to maxKeys keys and aggregates memory by <env>:<service>:<entity>.
func Analyze(ctx context.Context, rdb *redis.Client, maxKeys int, pause time.Duration) (map[string]*PatternStats, error) {
	stats := make(map[string]*PatternStats)
	iter := rdb.Scan(ctx, 0, "*", 500).Iterator()
	seen := 0
	for iter.Next(ctx) && seen < maxKeys {
		key := iter.Val()
		seen++

		pipe := rdb.Pipeline()
		size := pipe.MemoryUsage(ctx, key, 5) // SAMPLES 5 bounds the cost on big collections
		ttl := pipe.PTTL(ctx, key)
		if _, err := pipe.Exec(ctx); err != nil && err != redis.Nil {
			return nil, fmt.Errorf("inspect key: %w", err)
		}

		p := pattern(key)
		s, ok := stats[p]
		if !ok {
			s = &PatternStats{Pattern: p}
			stats[p] = s
		}
		s.Keys++
		s.Bytes += size.Val()
		if ttl.Val() == -1 { // PTTL -1: key exists without expiry
			s.NoTTL++
		}
		if size.Val() > s.LargestSize {
			s.LargestSize, s.LargestKey = size.Val(), key
		}
		if seen%500 == 0 {
			select {
			case <-ctx.Done():
				return nil, ctx.Err()
			case <-time.After(pause):
			}
		}
	}
	if err := iter.Err(); err != nil {
		return nil, fmt.Errorf("scan: %w", err)
	}
	return stats, nil
}

func pattern(key string) string {
	parts := strings.SplitN(key, ":", 4)
	if len(parts) < 3 {
		return "nonconforming:" + parts[0] // violates backend-035; worth a ticket by itself
	}
	return strings.Join(parts[:3], ":")
}
```

Results go into the incident or capacity ticket. Keys are logged only by pattern, never with
full key names that might contain user identifiers.

### Remediation playbook

| Finding | Action |
|---|---|
| Pattern with many `NoTTL` keys | Fix the writer to set a TTL. Backfill TTLs with a throttled `SCAN` + `EXPIRE` script |
| Key > 1 MB | Split it (hash buckets, paging), compress the value, or move it to Postgres/object storage |
| Unbounded collection | Cap it (`LTRIM`, `MAXLEN`) or shard it by time bucket with a TTL |
| Fragmentation > 1.5 with large dataset | Make sure `activedefrag` is on. If it persists, fail over to a freshly started replica during low traffic |
| Evictions on a non-cache instance | Raise `maxmemory`, split workloads onto separate instances, or fix the leak |

## Consequences

### Positive

- Problems are prevented by rules (TTL, caps, size limits) instead of found in production.
- Continuous monitoring costs almost nothing, because the exporter reads `INFO`. Heavier analysis
  happens only on demand and is throttled.
- Diagnostics are read-only and safe to run during an incident.
- Usage is attributed to services and entities through the shared key convention.

### Negative / Trade-offs

- Sampling can miss rare large keys. `--bigkeys` / `--memkeys` complement it.
- Separate instances per workload (cache vs. locks/limits) cost more than one shared instance.
- Server configuration changes need a config/infra change rather than a quick `CONFIG SET`.

## Alternatives Considered

- **Continuous full-keyspace scanning from every app instance:** a large constant load on
  Redis that grows with key count. Rejected.
- **Application-level "defragmentation" by key rewrite:** unsafe (non-atomic, loses writes,
  reorders lists) and redundant with active defrag. Rejected.
- **Relying only on eviction:** hides leaks and silently drops non-cache data. Rejected.
