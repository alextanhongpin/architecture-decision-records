# ADR architecture-007: System Flow

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-007](../backend/007-system-flow.md) (documenting flows), [ADR architecture-001](001-step-driven-development.md), [ADR architecture-019](019-reusable-architecture.md), [ADR architecture-002](002-event-driven.md)

## Context

A *system flow* is the orchestration of one business operation inside our system: validate, read,
decide, write, trigger side effects. It is essentially the use case layer, but "use case" usually
describes interactions with external actors and does not capture internal orchestration —
transaction boundaries, calls to other modules or external services, compensation and observability.

Without a clear model, orchestration code mixes business rules with error handling and rollback
logic, side effects are fired best-effort ("don't fail the flow if publishing fails"), and long
flows cannot resume after a crash.

This is the primary ADR for how flows are *implemented*. How flows are *documented* before coding
(main/alternative flows, pre/postconditions) is defined in
[ADR backend-007](../backend/007-system-flow.md); how a flow is split into testable steps is defined
in [ADR architecture-001](001-step-driven-development.md).

## Decision

Each business operation is implemented as **one flow** — the `Exec` method of an Action
([ADR architecture-019](019-reusable-architecture.md)) — that reads as the documented system flow,
one step per line. Flows follow these rules:

1. **Typed input and output.** Flows are concrete types with typed request/response; no
   untyped `any` plumbing (and casts) between steps.
2. **One local transaction per flow.** All writes to our own database happen in a single
   transaction through the flow's gateway. Side effects (emails, events, webhooks) are recorded in
   the same transaction via the outbox/job queue ([ADR architecture-002](002-event-driven.md),
   [ADR architecture-003](003-background-job.md)) — never fired best-effort after commit.
3. **External calls before or after, never inside, the transaction.** Calls to third parties
   (payment, shipping) must not hold a database transaction open.
4. **Compensation for multi-system flows.** When a flow changes state in more than one system
   (e.g. reserve inventory → charge payment → create shipment), it is a saga: each step declares a
   compensating action, executed in reverse order on failure. Compensation failures are logged and
   enqueued for retry/manual follow-up, never silently dropped.
5. **Long-running flows are persisted.** Flows that wait on humans or external callbacks persist
   their state (a state machine row, see [ADR architecture-015](015-storing-state.md)) and continue
   via jobs; they are not kept in memory.
6. **Parallelism with deadlines.** Independent reads MAY run concurrently with `errgroup` and a
   shared context deadline; the first error cancels the rest.
7. **Instrumentation at the edge.** Each flow is wrapped with a decorator that records duration and
   outcome (RED metrics, [ADR backend-026](../backend/026-red-monitoring.md)) and logs once with
   `flow`, `request_id` and `error`. Inputs/outputs are not logged wholesale (PII).
8. **Composition over frameworks.** Flows call steps directly in code. Generic combinators
   (pipelines, conditional flows) are only used where they genuinely simplify; plain `if` statements
   are preferred for branching.

### Example: flow with compensation

```go
type PlaceOrderFlow struct {
	inventory InventoryClient
	payments  PaymentClient
	gateway   placeOrderGateway // writes order + outbox event in one tx
}

func (f *PlaceOrderFlow) Exec(ctx context.Context, in PlaceOrderInput) (PlaceOrderOutput, error) {
	if err := validatePlaceOrder(in); err != nil {
		return PlaceOrderOutput{}, err
	}

	var comp compensations
	defer comp.runOnFailure(ctx) // if the flow failed, undo completed steps in reverse order

	res, err := f.inventory.Reserve(ctx, in.Items)
	if err != nil {
		return PlaceOrderOutput{}, comp.fail(fmt.Errorf("reserve inventory: %w", err))
	}
	comp.add("release reservation", func(ctx context.Context) error {
		return f.inventory.Release(ctx, res.ID)
	})

	pay, err := f.payments.Charge(ctx, in.Payment, in.IdempotencyKey)
	if err != nil {
		return PlaceOrderOutput{}, comp.fail(fmt.Errorf("charge payment: %w", err))
	}
	comp.add("refund payment", func(ctx context.Context) error {
		return f.payments.Refund(ctx, pay.ID)
	})

	order := newOrder(in, res.ID, pay.ID) // pure step
	// Order row + "order.placed" outbox event (shipping is triggered by the event).
	if err := f.gateway.SaveOrder(ctx, order); err != nil {
		return PlaceOrderOutput{}, comp.fail(fmt.Errorf("save order: %w", err))
	}
	comp.succeed()
	return PlaceOrderOutput{OrderID: order.ID, Status: order.Status}, nil
}
```

```go
type compensation struct {
	name string
	fn   func(context.Context) error
}

type compensations struct {
	steps  []compensation
	failed bool
}

func (c *compensations) add(name string, fn func(context.Context) error) {
	c.steps = append(c.steps, compensation{name, fn})
}
func (c *compensations) fail(err error) error { c.failed = true; return err }
func (c *compensations) succeed()             { c.failed = false }

func (c *compensations) runOnFailure(ctx context.Context) {
	if !c.failed {
		return
	}
	// Use a fresh context: the request context may already be cancelled.
	ctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 30*time.Second)
	defer cancel()
	for i := len(c.steps) - 1; i >= 0; i-- {
		if err := c.steps[i].fn(ctx); err != nil {
			slog.ErrorContext(ctx, "compensation failed", "step", c.steps[i].name, "error", err)
			// enqueue for retry / manual follow-up
		}
	}
}
```

### Example: instrumentation decorator

```go
type Flow[In, Out any] interface {
	Exec(ctx context.Context, in In) (Out, error)
}

type instrumented[In, Out any] struct {
	name    string
	next    Flow[In, Out]
	metrics FlowMetrics
}

func (i instrumented[In, Out]) Exec(ctx context.Context, in In) (Out, error) {
	start := time.Now()
	out, err := i.next.Exec(ctx, in)
	i.metrics.Observe(i.name, time.Since(start), err)
	if err != nil {
		slog.ErrorContext(ctx, "flow failed", "flow", i.name, "error", err)
	}
	return out, err
}
```

### Example: parallel independent reads

```go
g, ctx := errgroup.WithContext(ctx)
var user User
var cart Cart
g.Go(func() (err error) { user, err = f.users.Get(ctx, in.UserID); return })
g.Go(func() (err error) { cart, err = f.carts.Get(ctx, in.CartID); return })
if err := g.Wait(); err != nil {
	return Output{}, fmt.Errorf("load context: %w", err)
}
```

### Testing

Steps are tested individually; the flow is tested for the success path and for compensation
ordering (see [ADR architecture-001](001-step-driven-development.md)). Table-driven tests with real
Postgres via testcontainers for the gateway.

## Consequences

### Positive

- Each business operation is readable top to bottom and matches its documented flow.
- Side effects are reliable (outbox) and multi-system failures are compensated explicitly.
- Uniform metrics and logging for every flow.

### Negative / Trade-offs

- Sagas are eventually consistent; intermediate states are visible to other readers.
- Compensations must be designed (and tested) for every external step.
- Persisting long-running flow state adds tables and jobs.

### Anti-patterns

- God flows that orchestrate unrelated operations.
- Ignoring publish/side-effect failures after commit.
- Holding a DB transaction across network calls.
- Generic `any`-typed flow pipelines that hide types and require casts.
