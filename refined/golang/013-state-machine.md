# ADR golang-013: State Machines for Entity Lifecycles

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-010](../database/010-state-machine.md), [ADR golang-012](012-constants-and-enums.md), [ADR database-007](../database/007-optimistic-locking.md), [ADR golang-022](022-outbox-pattern.md), [ADR golang-016](016-saga.md)

## Context

Orders, payments, onboarding and approvals move through lifecycles spread over many API calls
and background jobs. Without an explicit model, transitions are checked ad hoc (or not at all),
concurrent requests race, and nobody can tell why an entity is in its current state.

The original ADR combined a distributed lock *and* optimistic locking for every transition
(redundant), published events to a bus after the database write (a dual write that loses events
on crash), claimed "event sourcing" where it only needed a transition history, and declared a
generic `StateMachine[T State]` constraint that does not compile (a non-interface type cannot be a
constraint).

## Decision

Each stateful aggregate declares its states as a string enum
([ADR golang-012](012-constants-and-enums.md)) and an explicit transition table in its domain
package. Transitions go through a single domain method that validates the move, and the
application service persists it with optimistic locking, a history row and an outbox event in one
transaction.

Rules:

- States are typed string constants; terminal states are marked explicitly.
- The allowed transitions are a package-level `map[State][]State` (or a `switch`) — the single
  source of truth, also used to render documentation/diagrams.
- Only the aggregate's transition method may change the state field; it returns a typed
  `*TransitionError` (wrapping `ErrInvalidTransition`) for disallowed moves.
- Business guards that need only aggregate data run inside the transition method; guards needing
  I/O (inventory, payment status) run in the application service *before* calling it.
- Concurrency control is a **conditional status update**
  (`UPDATE ... SET status = $to, version = version + 1 WHERE id = $id AND status = $from AND version = $v`,
  see [ADR database-007](../database/007-optimistic-locking.md)); zero affected rows returns
  `ErrConcurrentUpdate` and the caller may reload and retry. The conditional update is the
  correctness guarantee; a distributed lock is optional and never a substitute.
- Transport error codes: disallowed transition → `422 INVALID_STATE_TRANSITION`; concurrent
  modification → `409 STATE_CONFLICT` (mapped per [ADR golang-018](018-errors-management.md)).
- Every transition writes a row to `<entity>_status_history` (from, to, reason, actor, at) and an
  outbox event ([ADR golang-022](022-outbox-pattern.md)) in the same transaction.
- Transitions are idempotent: requesting the current state again is a no-op, not an error, when
  the request carries the same idempotency key.
- Side effects of a transition (emails, shipping) are triggered by consuming the event, never
  inline. Multi-service workflows with compensation use a saga ([ADR golang-016](016-saga.md)).
- The database MAY additionally enforce valid states with a `CHECK` constraint or enum type
  ([ADR database-010](../database/010-state-machine.md)); triggers are not required.
- Progress through a fixed set of independent steps MAY be tracked as a bitmask using
  `math/bits` (`bits.OnesCount64`) when steps are ≤ 64 and persisted as an integer.

### Domain

```go
package order

var (
	ErrInvalidTransition = errors.New("order: invalid transition")
	ErrConcurrentUpdate  = errors.New("order: concurrent update")
)

type Status string

const (
	StatusPending    Status = "pending"
	StatusProcessing Status = "processing"
	StatusShipped    Status = "shipped"
	StatusDelivered  Status = "delivered"
	StatusCancelled  Status = "cancelled" // terminal
	StatusRefunded   Status = "refunded"  // terminal
)

var transitions = map[Status][]Status{
	StatusPending:    {StatusProcessing, StatusCancelled},
	StatusProcessing: {StatusShipped, StatusCancelled},
	StatusShipped:    {StatusDelivered, StatusRefunded},
	StatusDelivered:  {StatusRefunded},
}

type TransitionError struct{ From, To Status }

func (e *TransitionError) Error() string { return fmt.Sprintf("order: cannot go from %s to %s", e.From, e.To) }
func (e *TransitionError) Unwrap() error { return ErrInvalidTransition }

func (s Status) CanTransitionTo(to Status) bool { return slices.Contains(transitions[s], to) }

type StatusChanged struct {
	OrderID  string
	From, To Status
	Reason   string
	At       time.Time
}

func (o *Order) TransitionTo(to Status, reason string, now time.Time) error {
	if o.status == to {
		return nil // idempotent
	}
	if !o.status.CanTransitionTo(to) {
		return &TransitionError{From: o.status, To: to}
	}
	if to == StatusCancelled && o.paidAmount > 0 {
		return fmt.Errorf("%w: refund before cancelling a paid order", ErrInvalidTransition)
	}
	o.events = append(o.events, StatusChanged{OrderID: o.id, From: o.status, To: to, Reason: reason, At: now})
	o.status = to
	o.version++
	return nil
}
```

### Application service

```go
func (s *OrderApp) Ship(ctx context.Context, id, reason string) error {
	if err := s.Payments.EnsureCaptured(ctx, id); err != nil { // I/O guard
		return err
	}
	return s.UoW.Do(ctx, func(ctx context.Context) error {
		o, err := s.Orders.Get(ctx, id)
		if err != nil {
			return err
		}
		if err := o.TransitionTo(order.StatusShipped, reason, s.Clock.Now()); err != nil {
			return err
		}
		// UPDATE ... SET status=$to, version=version+1 WHERE id=$id AND status=$from AND version=$v
		// + INSERT INTO order_status_history; returns ErrConcurrentUpdate on 0 rows.
		if err := s.Orders.Save(ctx, o); err != nil {
			return err
		}
		return s.Outbox.Add(ctx, o.Events()...)
	})
}
```

### Testing

The transition table is tested exhaustively with a table-driven test over all `(from, to)`
pairs, asserting `errors.Is(err, order.ErrInvalidTransition)` for disallowed pairs. Persistence
and the version conflict path are tested against a real database.

## Consequences

### Positive
- Invalid transitions are impossible through the domain API and easy to test exhaustively.
- Optimistic locking handles concurrency without extra infrastructure.
- History table and outbox events give a reliable audit trail and downstream notifications.

### Negative / Trade-offs
- Extra history table and event per transition.
- Conflicts surface to callers, who must retry or report.
- I/O guards outside the transaction can become stale; critical invariants must also be checked
  in the database (constraints) or under the transaction.

## Alternatives Considered
- **Distributed lock per transition** — redundant with optimistic locking and adds a dependency.
- **Database triggers as the only enforcement** — hides rules from application code and tests;
  allowed only as an extra safety net.
- **Generic FSM library** — little benefit over a typed map for our lifecycles.

## References
- [Finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine)
- [math/bits](https://pkg.go.dev/math/bits)
