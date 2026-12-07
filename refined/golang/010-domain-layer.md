# ADR golang-010: Domain Layer (Pragmatic DDD)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-006](006-repository-pattern.md), [ADR golang-008](008-unit-of-work.md), [ADR golang-018](018-errors-management.md), [ADR golang-033](033-custom-types.md), [ADR golang-022](022-outbox-pattern.md)

## Context

Business rules in our Go services tend to drift into HTTP handlers, SQL and "service" structs that
operate on anemic data bags. The same rule ends up implemented twice, tests need a database to
check a business invariant, and infrastructure changes ripple into business logic.

Domain-Driven Design gives us vocabulary — entities, value objects, aggregates, domain events,
domain services — to keep rules in one place. We want the pragmatic subset that pays off in Go,
not theoretical purity. The original ADR also had problems we fix here: a `Money` type built from
`float64` (`int64(0.29*100) == 28`), SQL inside domain "specifications", a domain service that
depended on an email gateway, string errors checked with `Contains`, and `time.Now()` scattered
through entities.

## Decision

Business rules live in a domain layer made of plain Go packages per aggregate, with no imports of
transport, database or third-party SDK packages. Application services
([ADR golang-008](008-unit-of-work.md)) orchestrate: load aggregates via repositories, call domain
methods, persist, and record events.

Rules:

- **Package per aggregate** under `internal/domain/<aggregate>` (`user`, `order`). Shared value
  objects (e.g. `money`) get their own small package; no `shared/` or `common/` bucket.
- **Domain packages MUST NOT import** `net/http`, `database/sql`, drivers, loggers or SDKs. They
  may import the standard library and other domain packages.
- **Entities / aggregate roots** have identity and enforce invariants. Fields that participate in
  invariants are unexported and changed only through intention-revealing methods
  (`ChangeEmail`, `Deactivate`), never setters. Plain data with no invariants stays exported
  (see [ADR golang-086](086-remove-constructor.md)).
- **Value objects** are immutable, validated on construction, compared by value, and use
  [custom types](033-custom-types.md) (`type Email string`, `type UserID string`) rather than raw
  primitives.
- **Money** is stored as integer minor units plus ISO-4217 currency; it MUST NOT be constructed
  from `float64`.
- **Time** is passed in (`now time.Time`) or obtained from an injected clock; domain code does not
  call `time.Now()`.
- **Domain errors** are package-level sentinels or typed errors
  ([ADR golang-018](018-errors-management.md)), e.g. `user.ErrDeactivated`.
- **Domain events** are recorded on the aggregate (`Events()`), and the application service writes
  them to the outbox in the same transaction ([ADR golang-022](022-outbox-pattern.md)). Events carry
  the aggregate version after the change.
- **Repository interfaces** for an aggregate are declared in the domain package (the domain is the
  consumer); implementations live in infrastructure ([ADR golang-006](006-repository-pattern.md)).
  Query criteria are typed filter structs; SQL never appears in the domain.
- **Domain services** are stateless functions/types for rules spanning several aggregates; they
  take aggregates as arguments and do not perform I/O. Anything needing I/O is an application
  service.
- Simple CRUD-only bounded contexts MAY skip the domain layer; introduce it once real invariants
  appear.

### Value objects

```go
package user

var ErrInvalidEmail = errors.New("user: invalid email")

type Email string

func ParseEmail(s string) (Email, error) {
	s = strings.ToLower(strings.TrimSpace(s))
	if _, err := mail.ParseAddress(s); err != nil {
		return "", fmt.Errorf("%w: %q", ErrInvalidEmail, s)
	}
	return Email(s), nil
}

type UserID string
```

```go
package money

var ErrCurrencyMismatch = errors.New("money: currency mismatch")

// Money is an amount in minor units (e.g. cents) of an ISO-4217 currency.
type Money struct {
	Minor    int64
	Currency string
}

func (m Money) Add(o Money) (Money, error) {
	if m.Currency != o.Currency {
		return Money{}, fmt.Errorf("%w: %s vs %s", ErrCurrencyMismatch, m.Currency, o.Currency)
	}
	return Money{Minor: m.Minor + o.Minor, Currency: m.Currency}, nil
}
```

### Aggregate root

```go
package user

var (
	ErrDeactivated   = errors.New("user: deactivated")
	ErrNotFound      = errors.New("user: not found")
	ErrAlreadyExists = errors.New("user: already exists")
)

type Status string

const (
	StatusActive      Status = "active"
	StatusDeactivated Status = "deactivated"
)

type User struct {
	id      UserID
	email   Email
	status  Status
	version int
	events  []Event
}

func New(id UserID, email Email, now time.Time) *User {
	u := &User{id: id, email: email, status: StatusActive, version: 1}
	u.record(Created{UserID: id, Email: email, At: now})
	return u
}

func (u *User) ChangeEmail(e Email, now time.Time) error {
	if u.status == StatusDeactivated {
		return ErrDeactivated
	}
	if u.email == e {
		return nil
	}
	old := u.email
	u.email = e
	u.version++
	u.record(EmailChanged{UserID: u.id, Old: old, New: e, At: now})
	return nil
}

func (u *User) ID() UserID     { return u.id }
func (u *User) Email() Email   { return u.email }
func (u *User) Status() Status { return u.status }
func (u *User) Version() int   { return u.version }

// Events returns and clears recorded events.
func (u *User) Events() []Event { ev := u.events; u.events = nil; return ev }
func (u *User) record(e Event)  { u.events = append(u.events, e) }

// Rehydrate rebuilds an aggregate from storage without recording events (used by repositories).
func Rehydrate(id UserID, email Email, status Status, version int) *User {
	return &User{id: id, email: email, status: status, version: version}
}
```

### Domain events and repository contract

```go
type Event interface{ EventName() string }

type Created struct {
	UserID UserID
	Email  Email
	At     time.Time
}

func (Created) EventName() string { return "user.created" }

type EmailChanged struct {
	UserID   UserID
	Old, New Email
	At       time.Time
}

func (EmailChanged) EventName() string { return "user.email_changed" }

type Filter struct {
	Status Status
	After  UserID // keyset cursor
	Limit  int
}

type Repository interface {
	Get(ctx context.Context, id UserID) (*User, error)
	Find(ctx context.Context, f Filter) ([]*User, error)
	Save(ctx context.Context, u *User) error // optimistic locking on version
}
```

### Application service orchestration

```go
func (s *UserApp) ChangeEmail(ctx context.Context, id user.UserID, raw string) error {
	email, err := user.ParseEmail(raw)
	if err != nil {
		return err
	}
	return s.UoW.Do(ctx, func(ctx context.Context) error {
		u, err := s.Users.Get(ctx, id)
		if err != nil {
			return err
		}
		if err := u.ChangeEmail(email, s.Clock.Now()); err != nil {
			return err
		}
		if err := s.Users.Save(ctx, u); err != nil {
			return err
		}
		return s.Outbox.Add(ctx, u.Events()...)
	})
}
```

### Testing

Domain tests are pure, fast and table-driven, asserting with `errors.Is`:

```go
func TestChangeEmail_Deactivated(t *testing.T) {
	u := user.Rehydrate("u1", "a@example.com", user.StatusDeactivated, 3)
	err := u.ChangeEmail("b@example.com", time.Unix(0, 0))
	assert.ErrorIs(t, err, user.ErrDeactivated)
	assert.Empty(t, u.Events())
}
```

## Consequences

### Positive
- Business rules are explicit, in one place, and testable without infrastructure.
- Strong types prevent mixing IDs, emails and amounts.
- Events and versions integrate cleanly with the outbox and optimistic locking.

### Negative / Trade-offs
- More types and mapping code (rehydration, DTO mapping) than an anemic model.
- Getters for invariant-bearing fields are boilerplate we accept for aggregates only.
- Requires discipline to keep I/O out of the domain.

## Alternatives Considered
- **Anemic models + transaction scripts** — fine for CRUD, but rules scatter as features grow.
  Allowed only for CRUD-only contexts.
- **Full tactical DDD (specifications, factories, domain event bus in the domain)** — more
  ceremony than value for our services. Rejected.

## References
- Eric Evans, *Domain-Driven Design*
- Vaughn Vernon, *Implementing Domain-Driven Design*
