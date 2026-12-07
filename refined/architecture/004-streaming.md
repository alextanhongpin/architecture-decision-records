# ADR architecture-004: Streaming Systems

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-002](002-event-driven.md), [ADR architecture-003](003-background-job.md), [ADR architecture-016](016-pageviews.md)

## Context

Some workloads are continuous rather than discrete: live feeds to clients (chat, notifications,
dashboards), high-volume telemetry/clickstream, and real-time aggregation over time windows. These
need low latency, consumer groups, backpressure and windowing — properties a job queue does not
optimize for.

Streaming adds infrastructure and operational complexity, so we need to be explicit about when it is
warranted and how to build it safely.

## Decision

We use streaming **only for continuous, high-volume or real-time data**. Discrete business tasks go
to the Postgres job queue ([ADR architecture-003](003-background-job.md)) and domain events go
through the outbox ([ADR architecture-002](002-event-driven.md)). When streaming is warranted:

- **Server → client push:** Server-Sent Events (SSE) for one-way updates; WebSockets only when the
  client must also send messages over the same connection.
- **Service-side streams:** Redis Streams with consumer groups as the default (we already run
  Redis); move to Kafka (or a managed equivalent) only when retention, replay or throughput needs
  exceed Redis.
- **Windowed aggregation:** in-process tumbling windows for simple counters; a dedicated stream
  processor only when the logic justifies it.

### Rules

1. **At-least-once + idempotency.** Acknowledge (`XACK`) only after successful processing.
   Consumers MUST be idempotent; assume redelivery.
2. **Pending entry recovery.** Consumers MUST periodically reclaim stale pending messages
   (`XAUTOCLAIM`) from dead consumers and move poison messages to a dead-letter stream after N
   deliveries.
3. **Bounded streams.** Every stream MUST be capped (`MAXLEN ~` / `MINID`) and keys follow the Redis
   naming convention `<env>:<service>:<entity>:<id>` ([ADR backend-035](../backend/035-redis-naming.md)).
4. **Partition by key** when per-entity ordering matters; there is no global ordering across
   partitions.
5. **Backpressure is explicit.** Every buffer is bounded and has a documented overflow policy:
   block (default for data we must not lose), drop-newest, or drop-oldest (for lossy telemetry).
   Dropped messages are counted in metrics.
6. **WebSocket/SSE hygiene.** Validate `Origin` against an allowlist (never `return true`),
   authenticate on connect, write from a single goroutine per connection, set write deadlines,
   send heartbeats, and disconnect slow clients rather than blocking the broadcaster.
7. **Monitor** consumer lag, pending count, throughput, processing errors, dropped messages and
   open connections.

### Example: Redis Streams consumer (go-redis v9)

```go
func (c *Consumer) Run(ctx context.Context) error {
	err := c.rdb.XGroupCreateMkStream(ctx, c.stream, c.group, "$").Err()
	if err != nil && !strings.Contains(err.Error(), "BUSYGROUP") {
		return fmt.Errorf("create group: %w", err)
	}
	for ctx.Err() == nil {
		res, err := c.rdb.XReadGroup(ctx, &redis.XReadGroupArgs{
			Group:    c.group,
			Consumer: c.name,
			Streams:  []string{c.stream, ">"},
			Count:    10,
			Block:    time.Second,
		}).Result()
		if errors.Is(err, redis.Nil) {
			continue // no messages
		}
		if err != nil {
			return fmt.Errorf("read group: %w", err)
		}
		for _, s := range res {
			for _, msg := range s.Messages {
				if err := c.handle(ctx, msg); err != nil {
					// Leave un-acked: it will be reclaimed by XAUTOCLAIM and retried.
					c.log.ErrorContext(ctx, "process message", "message_id", msg.ID, "error", err)
					continue
				}
				if err := c.rdb.XAck(ctx, c.stream, c.group, msg.ID).Err(); err != nil {
					return fmt.Errorf("ack %s: %w", msg.ID, err)
				}
			}
		}
	}
	return ctx.Err()
}
```

### Example: per-connection writer with slow-client eviction

```go
type client struct {
	send chan []byte // bounded
}

func (h *Hub) broadcast(msg []byte) {
	h.mu.RLock()
	defer h.mu.RUnlock()
	for c := range h.clients {
		select {
		case c.send <- msg:
		default:
			h.evict(c) // slow client: close instead of blocking everyone
		}
	}
}
```

### Example: tumbling window key

```go
windowStart := event.Timestamp.UTC().Truncate(windowSize)
key := windowStart.Format(time.RFC3339)
```

Windows are flushed when `windowStart + windowSize + allowedLateness` has passed; late events beyond
that are counted and dropped.

## Consequences

### Positive

- Low-latency delivery and real-time aggregation where it matters.
- Reuses Redis we already operate; clear upgrade path to Kafka.
- Explicit backpressure prevents memory blow-ups.

### Negative / Trade-offs

- More moving parts to operate and monitor (lag, pending lists, connections).
- At-least-once semantics push idempotency onto every consumer.
- Redis Streams retention is memory-bound; not a long-term event store.

## Alternatives Considered

- **Polling the database** — simple, adequate for low-frequency updates; preferred until latency
  requirements rule it out.
- **Kafka from day one** — operational overhead not justified at our current volume.
- **Using streams as the job queue** — rejected; jobs need per-item retry, scheduling and
  transactional enqueue, which the Postgres queue provides.
