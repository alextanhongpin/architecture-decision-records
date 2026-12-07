# ADR architecture-005: Event Sourcing

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-002](002-event-driven.md), [ADR architecture-008](008-domain-driven-design.md), [ADR architecture-009](009-aggregate.md)

## Context

Event sourcing stores an entity as the ordered sequence of events that changed it, rather than only
its current state. It gives a complete audit trail, the ability to rebuild state at any point in
time, and natural integration with event-driven systems. It also brings real costs: schema
evolution of immutable events, projections for every query, eventual consistency between write and
read sides, and an unfamiliar programming model.

Our default persistence is state-based with a transactional outbox for events
([ADR architecture-002](002-event-driven.md), [ADR architecture-009](009-aggregate.md)). We need to
decide when event sourcing is worth it and, when it is, how to do it consistently.

## Decision

Event sourcing is **opt-in per aggregate**, used only when at least one of these is a core
requirement: a legally required, tamper-evident audit trail of every change (ledgers, balances);
temporal queries ("what was the state on date X?"); or rebuilding new read models from full history.
Everything else uses state-based persistence plus outbox.

When we use it, we store events in **Postgres** in an append-only `events` table with optimistic
concurrency on `(aggregate_id, version)`, build read models with projections, and use snapshots for
long streams.

### Rules

1. **Events are immutable facts** in past tense (`MoneyDeposited`), owned by one bounded context,
   containing data only — no behavior.
2. **Optimistic concurrency.** Appends MUST specify the expected version; a unique constraint on
   `(aggregate_id, version)` rejects concurrent writers.
3. **Commands validate, events apply.** Aggregate methods check invariants and *record* events;
   `apply` only mutates state and MUST NOT fail or have side effects, so replay is deterministic.
4. **Publishing** to other contexts goes through the outbox in the same transaction as the append
   (the event store table can itself serve as the outbox).
5. **Projections** are idempotent (track last processed global position) and rebuildable from
   scratch.
6. **Schema evolution.** Events carry a `schema_version`; changes are additive; old versions are
   upcast on read. Never rewrite stored events.
7. **Snapshots** are an optimization only: taken every N events (e.g. 100), always rebuildable from
   events.
8. **Granularity.** One event per meaningful business change, not per field update.
9. **Money** uses a decimal type with an explicit currency carried on every event — never a default
   currency.

### Schema

```sql
CREATE TABLE events (
    global_position BIGSERIAL PRIMARY KEY,
    event_id        UUID        NOT NULL UNIQUE,
    aggregate_type  TEXT        NOT NULL,
    aggregate_id    UUID        NOT NULL,
    version         INT         NOT NULL,
    event_type      TEXT        NOT NULL,
    schema_version  INT         NOT NULL DEFAULT 1,
    payload         JSONB       NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (aggregate_id, version)
);
```

### Aggregate

```go
type AccountStatus string

const (
	AccountStatusActive AccountStatus = "active"
	AccountStatusClosed AccountStatus = "closed"
)

var (
	ErrAccountInactive   = errors.New("account is not active")
	ErrInvalidAmount     = errors.New("amount must be positive")
	ErrInsufficientFunds = errors.New("insufficient funds")
	ErrCurrencyMismatch  = errors.New("currency mismatch")
	ErrConcurrency       = errors.New("concurrency conflict")
)

type Event interface{ EventType() string }

type AccountOpened struct{ OwnerID, Currency string }
type MoneyDeposited struct{ Amount decimal.Decimal }
type MoneyWithdrawn struct{ Amount decimal.Decimal }
type AccountClosed struct{ Reason string }

func (AccountOpened) EventType() string  { return "account.opened" }
func (MoneyDeposited) EventType() string { return "account.money_deposited" }
func (MoneyWithdrawn) EventType() string { return "account.money_withdrawn" }
func (AccountClosed) EventType() string  { return "account.closed" }

type Account struct {
	id       string
	version  int // version of the last persisted event
	currency string
	balance  decimal.Decimal
	status   AccountStatus
	pending  []Event
}

func OpenAccount(id, ownerID, currency string) *Account {
	a := &Account{id: id}
	a.record(AccountOpened{OwnerID: ownerID, Currency: currency})
	return a
}

func (a *Account) Deposit(amount decimal.Decimal, currency string) error {
	switch {
	case a.status != AccountStatusActive:
		return ErrAccountInactive
	case !amount.IsPositive():
		return ErrInvalidAmount
	case currency != a.currency:
		return ErrCurrencyMismatch
	}
	a.record(MoneyDeposited{Amount: amount})
	return nil
}

func (a *Account) Withdraw(amount decimal.Decimal) error {
	switch {
	case a.status != AccountStatusActive:
		return ErrAccountInactive
	case !amount.IsPositive():
		return ErrInvalidAmount
	case a.balance.LessThan(amount):
		return ErrInsufficientFunds
	}
	a.record(MoneyWithdrawn{Amount: amount})
	return nil
}

func (a *Account) record(e Event) { a.apply(e); a.pending = append(a.pending, e) }

// apply mutates state only; it never fails.
func (a *Account) apply(e Event) {
	switch e := e.(type) {
	case AccountOpened:
		a.currency, a.status, a.balance = e.Currency, AccountStatusActive, decimal.Zero
	case MoneyDeposited:
		a.balance = a.balance.Add(e.Amount)
	case MoneyWithdrawn:
		a.balance = a.balance.Sub(e.Amount)
	case AccountClosed:
		a.status = AccountStatusClosed
	}
}

// Rehydrate rebuilds state from history without recording new events.
func Rehydrate(id string, history []Event) *Account {
	a := &Account{id: id}
	for _, e := range history {
		a.apply(e)
		a.version++
	}
	return a
}
```

### Repository

```go
func (r *AccountRepository) Save(ctx context.Context, a *Account) error {
	tx, err := r.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	for i, e := range a.pending {
		payload, err := json.Marshal(e)
		if err != nil {
			return fmt.Errorf("marshal %s: %w", e.EventType(), err)
		}
		_, err = tx.ExecContext(ctx, `
			INSERT INTO events (event_id, aggregate_type, aggregate_id, version, event_type, payload)
			VALUES ($1, 'account', $2, $3, $4, $5)`,
			uuid.NewString(), a.id, a.version+i+1, e.EventType(), payload)
		if isUniqueViolation(err) {
			return ErrConcurrency // another writer appended first; caller reloads and retries
		}
		if err != nil {
			return fmt.Errorf("append event: %w", err)
		}
	}
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("commit: %w", err)
	}
	a.version += len(a.pending)
	a.pending = nil
	return nil
}
```

Projections subscribe to the `events` table (polling by `global_position` with `SKIP LOCKED`, the
same mechanism as the outbox) and upsert read models such as `account_balances`.

## Consequences

### Positive

- Complete, immutable audit trail and point-in-time reconstruction.
- New read models can be built from history at any time.
- Natural source of integration events.

### Negative / Trade-offs

- Higher complexity than CRUD; team needs to learn the model.
- Read models are eventually consistent with the write side.
- Event schema evolution must be managed forever; storage grows without bound (mitigated by
  snapshots and archiving).

### Anti-patterns

- Event sourcing an entire system by default.
- Events that are snapshots of current state ("AccountUpdated" with all fields).
- Side effects (emails, HTTP calls) inside `apply`.
- Sharing event types across bounded contexts.

## Alternatives Considered

- **State-based persistence + outbox + audit table** — our default; sufficient for most audit needs.
- **Dedicated event store (EventStoreDB)** — extra infrastructure; Postgres covers our volume.
