# ADR golang-021: Derived (Computed) Status

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-013](013-state-machine.md), [ADR golang-012](012-constants-and-enums.md), [ADR golang-010](010-domain-layer.md)

## Context

[ADR golang-013](013-state-machine.md) covers entities whose status is an explicit, stored field
changed by commands. Many entities, however, have a status that is really a *summary of facts*:
a fulfillment is "picked" because `picked_at` is set, "in transit" because a shipment with a
tracking number exists, "delivered" because `delivered_at` is set. Storing such a status
separately lets it drift from the facts, and the transition rules get duplicated.

The original ADR mixed these two cases, re-implemented the stored-status machinery of
golang-013, recommended "acquire a lock" for every update, and ended with a `TBD` consequence. It
also raised real problems worth keeping: nested statuses (an order shipment derived from first-
and last-mile fulfillments), status reversal (refunds after payment), and out-of-order events in
distributed flows (admin cancels while the customer pays).

## Decision

Use a **derived status** when status is fully determined by facts the entity already records
(timestamps, child records); use a **stored state machine** (golang-013) when status is a decision
not implied by other data. Never store both as independent sources of truth.

Rules:

- A derived status is computed by a single method, `Status()`, on the entity, from its facts, in an
  explicit precedence order (terminal/failure states first). It returns a typed string enum
  ([ADR golang-012](012-constants-and-enums.md)).
- Commands (`Pick`, `Ship`, `MarkDelivered`, `MarkFailed`) check preconditions via `Status()` and
  only set facts; they never assign a status field. They return a typed transition error
  (`ErrInvalidTransition`) on a disallowed command.
- Facts are recorded with timestamps passed in by the caller (no `time.Now()` in the domain), which
  also gives an audit trail for free.
- **Nested status:** a parent's status is derived from its children's `Status()`; the precedence
  order encodes required sequences (last-mile delivered implies first-mile delivered, otherwise
  the data is invalid and `Status()` returns an explicit `invalid` value that is alerted on).
- **Reversal** (refund after payment, return after delivery) is modeled as a new fact
  (`refunded_at`) with higher precedence, never by clearing an earlier fact.
- **Concurrency / sequence:** updates use a conditional write on the facts the precondition
  depends on, e.g. `UPDATE fulfillments SET shipped_at = $1 WHERE id = $2 AND picked_at IS NOT NULL
  AND shipped_at IS NULL AND failed_at IS NULL`. Zero affected rows means a concurrent change —
  reload and re-evaluate. Races between business actions (cancel vs pay) are resolved by such
  conditional writes plus an explicit rule for which fact wins (here: a captured payment blocks
  cancellation; the admin must refund instead). No distributed lock is required.
- **Querying:** if status must be filtered or indexed in SQL, expose it as a Postgres generated
  column or a `CASE` expression in a view mirroring `Status()`; a test keeps the Go and SQL
  definitions in sync. Do not maintain it by hand.
- **Step progress:** when a process has many independent steps, track completion as facts per
  step; a bitmask (`math/bits`) is acceptable for ≤ 64 fixed steps.

### Example

```go
package fulfillment

var ErrInvalidTransition = errors.New("fulfillment: invalid transition")

type Status string

const (
	StatusPending   Status = "pending"
	StatusPicked    Status = "picked"
	StatusInTransit Status = "in_transit"
	StatusDelivered Status = "delivered"
	StatusFailed    Status = "failed"
)

type Fulfillment struct {
	ID          string
	PickedAt    *time.Time
	TrackingID  string
	ShippedAt   *time.Time
	DeliveredAt *time.Time
	FailedAt    *time.Time
}

// Status derives the status from recorded facts, highest precedence first.
func (f *Fulfillment) Status() Status {
	switch {
	case f.FailedAt != nil:
		return StatusFailed
	case f.DeliveredAt != nil:
		return StatusDelivered
	case f.ShippedAt != nil:
		return StatusInTransit
	case f.PickedAt != nil:
		return StatusPicked
	default:
		return StatusPending
	}
}

func (f *Fulfillment) Ship(trackingID string, at time.Time) error {
	if s := f.Status(); s != StatusPicked {
		return fmt.Errorf("%w: ship from %s", ErrInvalidTransition, s)
	}
	f.TrackingID, f.ShippedAt = trackingID, &at
	return nil
}
```

### Nested status

```go
type ShipmentStatus string

const (
	ShipmentPending            ShipmentStatus = "pending_shipment"
	ShipmentFirstMileDelivered ShipmentStatus = "first_mile_delivered"
	ShipmentLastMileDelivered  ShipmentStatus = "last_mile_delivered"
	ShipmentInvalid            ShipmentStatus = "invalid"
)

type OrderShipment struct {
	FirstMile *fulfillment.Fulfillment
	LastMile  *fulfillment.Fulfillment
}

func delivered(f *fulfillment.Fulfillment) bool {
	return f != nil && f.Status() == fulfillment.StatusDelivered
}

func (s *OrderShipment) Status() ShipmentStatus {
	first, last := delivered(s.FirstMile), delivered(s.LastMile)
	switch {
	case last && !first:
		return ShipmentInvalid // sequence violated; alert
	case last:
		return ShipmentLastMileDelivered
	case first:
		return ShipmentFirstMileDelivered
	default:
		return ShipmentPending
	}
}
```

### Testing

Table-driven tests enumerate fact combinations and assert `Status()`, plus each command's allowed
and rejected starting states with `errors.Is(err, ErrInvalidTransition)`. A database test compares
the SQL generated column with `Status()` for the same fixtures.

## Consequences

### Positive
- Status can never disagree with the facts; no duplicated transition bookkeeping.
- Timestamps double as an audit trail.
- Precedence ordering makes reversals and nested statuses explicit.

### Negative / Trade-offs
- Status is not a plain column unless mirrored by a generated column/view.
- Complex precedence rules need careful tests.
- Not suitable when status reflects a decision with no supporting fact; use golang-013 there.

## Alternatives Considered
- **Stored status updated alongside facts** — drifts from facts under bugs and races. Rejected
  for fact-determined statuses.
- **Lock around every status change** — unnecessary with conditional writes.
