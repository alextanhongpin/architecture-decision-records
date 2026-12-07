# ADR architecture-015: Storing Workflow State as Integers and Bit Flags

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-007](007-system-flow.md), [ADR architecture-010](010-cron-job.md), [ADR database-010](../database/010-state-machine.md) (state machines)

## Context

Multi-step processes (sagas, onboarding, document processing) need to record how far each entity has
progressed. Tracking each step in its own boolean column (`hotel_booked`, `flight_booked`,
`payment_completed`) makes invalid combinations representable, requires many columns and makes
"everything past step X" queries awkward.

Two compact encodings work well, for two different shapes of process:

- **Sequential steps** (each step requires the previous one): an ordered integer.
- **Independent steps** (can complete in any order): bit flags.

The original draft mixed the two (`100`, `110`, `111` with "≥" comparisons) and its constants did not
match its comments or its three steps; this ADR separates them.

## Decision

1. **Sequential workflows use an ordered integer state** with gaps between values (100, 200, 300…)
   so new intermediate states can be inserted later without renumbering. Progress queries use range
   comparisons (`state >= 200`). Terminal failure states use a separate high range (900+) and are
   excluded explicitly from progress queries.
2. **Independent steps use bit flags** in an integer column (`flags & mask = mask`). Flags are only
   ever added to the end; a bit's meaning is never reused.
3. **Transitions are explicit and guarded.** Allowed transitions are defined in one map; updates in
   the database are conditional (`UPDATE … SET state = $new WHERE id = $id AND state = $expected`) so
   concurrent workers and retried jobs cannot skip or repeat steps.
4. **Readability.** Values are Go constants of a named type with a `String()` method; the meaning of
   every value is documented in the code and the migration. APIs and logs expose names, not numbers.
5. For full state machines with guards, history and side effects, follow [ADR database-010](../database/010-state-machine.md); this
   ADR covers the encoding.

### Sequential: booking saga

```go
//go:generate stringer -type=BookingState
type BookingState int

const (
	BookingCreated      BookingState = 100
	BookingHotelBooked  BookingState = 200
	BookingFlightBooked BookingState = 300
	BookingPaid         BookingState = 400 // completed
	BookingFailed       BookingState = 900 // terminal failure, outside the progress range
)

var bookingTransitions = map[BookingState][]BookingState{
	BookingCreated:      {BookingHotelBooked, BookingFailed},
	BookingHotelBooked:  {BookingFlightBooked, BookingFailed},
	BookingFlightBooked: {BookingPaid, BookingFailed},
}

var ErrInvalidTransition = errors.New("invalid state transition")

func (s BookingState) CanTransitionTo(next BookingState) bool {
	return slices.Contains(bookingTransitions[s], next)
}

func (s BookingState) HotelBooked() bool {
	return s >= BookingHotelBooked && s < BookingFailed
}

func (s BookingState) Completed() bool { return s == BookingPaid }
```

Guarded persistence:

```go
func (g *bookingGateway) Advance(ctx context.Context, id string, from, to BookingState) error {
	if !from.CanTransitionTo(to) {
		return fmt.Errorf("%w: %s -> %s", ErrInvalidTransition, from, to)
	}
	res, err := g.db.ExecContext(ctx,
		`UPDATE bookings SET state = $3, updated_at = now() WHERE id = $1 AND state = $2`,
		id, from, to)
	if err != nil {
		return fmt.Errorf("advance booking: %w", err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return fmt.Errorf("%w: booking %s is no longer %s", ErrInvalidTransition, id, from)
	}
	return nil
}
```

### Independent: processing flags

```go
type ProcessingFlags uint32

const (
	FlagValidated ProcessingFlags = 1 << iota // 1
	FlagApproved                              // 2
	FlagProcessed                             // 4
	FlagNotified                              // 8
)

const FlagsAllDone = FlagValidated | FlagApproved | FlagProcessed | FlagNotified

func (f ProcessingFlags) Has(flag ProcessingFlags) bool { return f&flag == flag }
func (f ProcessingFlags) With(flag ProcessingFlags) ProcessingFlags { return f | flag }
func (f ProcessingFlags) Without(flag ProcessingFlags) ProcessingFlags { return f &^ flag }
```

Setting a flag atomically in SQL: `UPDATE items SET flags = flags | 4 WHERE id = $1`.

### Queries

```sql
-- Bookings that have at least booked the hotel (excluding failures)
SELECT id FROM bookings WHERE state >= 200 AND state < 900;

-- In progress: hotel booked but not yet paid
SELECT id FROM bookings WHERE state >= 200 AND state < 400;

-- Validated and approved, but not yet processed
SELECT id FROM processing_items WHERE flags & 3 = 3 AND flags & 4 = 0;
```

Index the integer column for range queries; for bit flag queries on large tables, add partial
indexes for the specific combinations that are queried frequently (bitwise predicates cannot use a
plain B-tree index).

## Consequences

### Positive

- One compact column; invalid combinations of booleans are unrepresentable for sequential flows.
- Simple, index-friendly progress queries.
- Guarded updates make retries and concurrent workers safe.

### Negative / Trade-offs

- Numbers are less readable in raw SQL; requires documentation and `String()` methods.
- Bit flags hit the integer width limit and cannot express ordering.
- Inserting a state between two adjacent values without a gap requires a data migration.

## Alternatives Considered

- **One boolean column per step** — allows invalid combinations, many columns.
- **Text status enum** — most readable; preferred when there is no need for range queries. Use it
  when steps are not strictly ordered and not independent flags.
- **Event history table** — use when the full transition history is required (see
  [ADR architecture-005](005-event-sourcing.md)).
