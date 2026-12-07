# ADR golang-016: Saga Orchestration

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-008](008-unit-of-work.md), [ADR golang-022](022-outbox-pattern.md), [ADR golang-013](013-state-machine.md), [ADR golang-020](020-idempotency.md), [ADR golang-027](027-retry-mechanism.md), [ADR database-024](../database/024-postgres-job-queue.md), [ADR database-006](../database/006-migration.md)

## Context

Some business processes span several services or external systems — reserve inventory, charge
payment, create shipment — and cannot share one database transaction. When step 3 fails, steps 1
and 2 must be undone by compensating actions. The process may take seconds to days, survive
restarts, and run on any replica.

The original ADR used an orchestrator with persisted state, which we keep, but it also took a
distributed lock *and* a version column for the same purpose, ignored errors from status updates,
never incremented the version, created its table on application start (contradicting our
migration policy), passed `map[string]interface{}` between steps, and its retry logic marked a
step "pending for retry" and then started compensation anyway.

## Decision

We use **orchestrated sagas**: a saga definition is an ordered list of steps, each with an
`Execute` and a `Compensate` action. Saga instances and step states are persisted in Postgres;
execution is driven by the Postgres job queue ([ADR database-024](../database/024-postgres-job-queue.md))
so any replica can resume a saga after a crash.

Rules:

- **Orchestration over choreography** for workflows with more than two steps or any compensation;
  simple "react to an event" flows use outbox events ([ADR golang-022](022-outbox-pattern.md)).
- **State machine:** saga status `pending → running → completed` or
  `running → compensating → compensated | failed` (failed = compensation exhausted, needs a human);
  modeled per [ADR golang-013](013-state-machine.md).
- **Persistence:** `sagas` and `saga_steps` tables are created by versioned SQL migrations
  ([ADR database-006](../database/006-migration.md)), never at startup. Each state change is
  committed (with optimistic locking on `version`) *before* the next action is taken.
- **Concurrency:** a saga instance is advanced by one worker at a time because work items are
  claimed with `FOR UPDATE SKIP LOCKED`; no separate distributed lock.
- **Idempotency:** every `Execute` and `Compensate` MUST be idempotent. The orchestrator passes a
  deterministic key `<saga_id>:<step>:<action>` which steps send to downstream services as
  `Idempotency-Key` ([ADR golang-020](020-idempotency.md)).
- **Retries:** transient step errors are retried with backoff per
  [ADR golang-027](027-retry-mechanism.md) by rescheduling the job (`run_at`); only a permanent
  error or exhausted retries triggers compensation. Compensations are retried until they succeed
  or exceed their limit, then the saga becomes `failed` and alerts.
- **Typed data:** each saga has a typed, JSON-serialized state struct (stored as `jsonb`) that
  steps read and update; no `map[string]any` contracts.
- **Pivot step:** steps after the point of no return (e.g. shipment dispatched) must be
  retryable-until-success rather than compensatable; the definition marks the pivot explicitly.
- **Timeouts:** each step has a context deadline ([ADR golang-007](007-timeouts.md)); the saga
  has an overall deadline after which it compensates.
- **Observability:** log and emit metrics per transition with `saga_id`, `saga_type`, `step`;
  saga status changes are also published via the outbox.

### Definition

```go
package saga

type Step[S any] struct {
	Name       string
	Execute    func(ctx context.Context, idemKey string, state *S) error
	Compensate func(ctx context.Context, idemKey string, state *S) error // nil after the pivot
	MaxRetries int
}

type Definition[S any] struct {
	Type  string
	Steps []Step[S]
}

// Permanent marks an error that must not be retried.
type Permanent struct{ Err error }

func (p Permanent) Error() string { return p.Err.Error() }
func (p Permanent) Unwrap() error { return p.Err }
```

```go
type OrderState struct {
	OrderID       string
	ReservationID string
	PaymentID     string
}

var PlaceOrder = saga.Definition[OrderState]{
	Type: "place_order",
	Steps: []saga.Step[OrderState]{
		{Name: "reserve_inventory", Execute: reserve, Compensate: release, MaxRetries: 5},
		{Name: "charge_payment", Execute: charge, Compensate: refund, MaxRetries: 5},
		{Name: "create_shipment", Execute: ship, MaxRetries: 20}, // pivot: retry until success
	},
}
```

### Advancing a saga (one job = one action)

```go
func (r *Runner[S]) Advance(ctx context.Context, id string) error {
	inst, err := r.Store.Load(ctx, id) // includes version, status, current step, attempts, state
	if err != nil {
		return err
	}
	switch inst.Status {
	case StatusRunning, StatusPending:
		step := r.Def.Steps[inst.Current]
		err := step.Execute(ctx, inst.Key("execute"), &inst.State)
		switch {
		case err == nil:
			inst.MarkStepDone() // next step, or completed
		case isPermanent(err) || inst.Attempts >= step.MaxRetries:
			inst.StartCompensation(err)
		default:
			return r.Store.RescheduleWithBackoff(ctx, inst, err) // transient: retry later
		}
	case StatusCompensating:
		step := r.Def.Steps[inst.Current]
		if step.Compensate != nil {
			if err := step.Compensate(ctx, inst.Key("compensate"), &inst.State); err != nil {
				if inst.Attempts >= step.MaxRetries {
					inst.MarkFailed(err) // alert; manual intervention
				} else {
					return r.Store.RescheduleWithBackoff(ctx, inst, err)
				}
			}
		}
		inst.MarkStepCompensated() // previous step, or compensated
	default:
		return nil // terminal
	}
	// Persist state (version check) and enqueue the next job in one transaction.
	return r.Store.SaveAndEnqueueNext(ctx, inst)
}
```

### Schema (migration)

```sql
CREATE TABLE sagas (
    id          uuid PRIMARY KEY,
    type        text        NOT NULL,
    status      text        NOT NULL,
    current     int         NOT NULL DEFAULT 0,
    attempts    int         NOT NULL DEFAULT 0,
    state       jsonb       NOT NULL,
    last_error  text,
    version     bigint      NOT NULL DEFAULT 1,
    created_at  timestamptz NOT NULL DEFAULT now(),
    updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX sagas_status_idx ON sagas (status) WHERE status IN ('pending', 'running', 'compensating');
```

### Testing

Each saga definition is tested with fakes per step: happy path, failure at every step (asserting
compensations run in reverse order exactly once), transient failure then success, compensation
failure leading to `failed`, and re-running `Advance` on the same state (idempotency).

## Consequences

### Positive
- Cross-service consistency without distributed transactions, with explicit, auditable state.
- Crash-safe: any replica resumes from the last committed transition.
- Reuses the existing Postgres job queue; no new infrastructure.

### Negative / Trade-offs
- Eventual consistency; intermediate states are visible to users.
- Every step needs an idempotent compensation (or must be after the pivot), which takes design
  effort with partners.
- Long-running sagas require operational tooling to inspect and repair `failed` instances.

## Alternatives Considered
- **Choreography only** — fine for 1–2 reactions, but the flow becomes implicit and hard to
  compensate.
- **Two-phase commit / XA** — not supported by our services and partners. Rejected.
- **Workflow engines (Temporal)** — powerful; worth revisiting if many long-running workflows
  emerge, but heavy for current needs.

## References
- [Saga pattern (microservices.io)](https://microservices.io/patterns/data/saga.html)
- Garcia-Molina & Salem, *Sagas* (1987)
