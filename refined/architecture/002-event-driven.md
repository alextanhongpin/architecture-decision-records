# ADR architecture-002: Event-Driven Architecture

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-003](003-background-job.md), [ADR architecture-004](004-streaming.md), [ADR architecture-005](005-event-sourcing.md), [ADR architecture-006](006-webhook.md), [ADR architecture-011](011-modular-monolith.md), [ADR database-024](../database/024-postgres-job-queue.md)

## Context

Request/reply systems couple the caller to every downstream action. Event-driven architecture lets
producers announce facts ("order created") and lets consumers react independently, which improves
decoupling and resilience at the cost of eventual consistency and harder debugging.

The two styles are not exclusive. We need guidance on *when* to introduce events, *which* event
pattern to use, and how to publish them reliably without adding infrastructure we do not need.

## Decision

We use events to decouple side effects from the main write path, starting **in-process within our
modular monolith** ([ADR architecture-011](011-modular-monolith.md)) and only publishing to an
external broker when another deployable needs the event. Events are always written through a
**transactional outbox** in Postgres (canonical background-jobs decision, owner
[ADR database-024](../database/024-postgres-job-queue.md)); we never "save then publish" with two
independent writes.

### Rules

1. **Default to request/reply** for queries and for operations whose caller needs the result.
   Use events for side effects that may happen later (notifications, projections, integrations).
2. **Outbox is mandatory.** An event MUST be inserted into the outbox table in the same database
   transaction as the state change. A relay (Postgres `FOR UPDATE SKIP LOCKED` worker) delivers it to
   in-process handlers, the job queue, or a broker.
3. **Prefer event notification.** Payloads SHOULD be small: event ID, type, entity IDs, occurrence
   time, and optionally a URL to fetch the current state. Consumers fetch fresh data when they act.
4. **Event-carried state transfer only when justified** — the consumer must not call back (latency,
   availability, read-heavy replica). Accept that the state may be stale by the time it is consumed
   (e.g. an `order.created` payload with `status: pending` for an order already cancelled).
5. **Consumers MUST be idempotent.** Delivery is at-least-once; deduplicate on event ID
   (see [ADR database-011](../database/011-idempotency.md) on idempotency).
6. **Ordering** is only guaranteed per entity: partition/serialize by aggregate ID when order
   matters; never rely on global ordering.
7. **Failures** are retried with exponential backoff and jitter; after the maximum attempts the
   event moves to a dead-letter state for inspection and replay.
8. **Versioning.** Event types are named `<entity>.<past-tense-verb>` (`order.created`) and carry a
   schema version; changes are additive, breaking changes get a new version.
9. **Envelope.** For events that leave our system we use the CloudEvents 1.0 envelope. Internal
   events MAY use the same fields without the spec header.
10. **Batch events** MAY be used for bulk synchronization to reduce per-event overhead; each item
    inside still needs its own ID for idempotency.

### Pattern selection

| Pattern | Use when | Avoid when |
|---|---|---|
| Event notification | Default; consumer may or may not act | Consumer cannot call back |
| Event-carried state transfer | Consumer needs data immediately or is read-heavy | State changes quickly |
| CQRS read models | Read shape differs strongly from write shape | Simple CRUD |
| Event sourcing | Audit/temporal queries are a core requirement — see [ADR architecture-005](005-event-sourcing.md) | Anything else (default is state-based + outbox) |
| Streaming | High-volume, continuous data — see [ADR architecture-004](004-streaming.md) | Business job processing (use the job queue) |
| Webhooks | Notifying third parties — see [ADR architecture-006](006-webhook.md) | Internal module communication |

### Example: write with outbox

```go
func (g *orderGateway) CreateOrder(ctx context.Context, o Order) error {
	tx, err := g.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	if err := insertOrder(ctx, tx, o); err != nil {
		return fmt.Errorf("insert order: %w", err)
	}
	payload, err := json.Marshal(OrderCreated{OrderID: o.ID, CustomerID: o.CustomerID})
	if err != nil {
		return fmt.Errorf("marshal event: %w", err)
	}
	if _, err := tx.ExecContext(ctx,
		`INSERT INTO outbox_events (id, aggregate_id, event_type, payload) VALUES ($1, $2, $3, $4)`,
		uuid.NewString(), o.ID, "order.created", payload); err != nil {
		return fmt.Errorf("insert outbox event: %w", err)
	}
	return tx.Commit()
}
```

### Example: notification payload (CloudEvents)

```json
{
  "specversion": "1.0",
  "type": "com.example.order.created",
  "source": "/orders",
  "id": "7f1c1f0e-8d1e-4a43-9d0b-3a1d2c4b5e6f",
  "time": "2026-01-01T10:00:00Z",
  "datacontenttype": "application/json",
  "data": { "orderId": "12345", "customerId": "67890" }
}
```

## Consequences

### Positive

- Producers do not know about consumers; new consumers are added without touching producers.
- Side effects survive crashes (outbox) and can be retried independently.
- No extra infrastructure until a second deployable actually needs the events.

### Negative / Trade-offs

- Eventual consistency between the write and its side effects.
- Event flows are harder to trace; every event and handler must log `request_id`/`trace_id`.
- Schema evolution must be managed explicitly.

### Anti-patterns

- **Events as RPC** — publishing an event and synchronously waiting for a reply.
- **Dual writes** — committing state, then publishing to a broker in a separate step.
- **Fat notifications** — mixing notification and state-transfer semantics in one event.
- **Shared event libraries across bounded contexts** — each context owns its event schemas.
- **Unversioned events.**

## References

- Ben Morris, *Event-driven architecture and message design anti-patterns and pitfalls*.
- CloudEvents specification 1.0.
- [ADR database-023](../database/023-processing-outbox.md) — outbox processing strategies.
