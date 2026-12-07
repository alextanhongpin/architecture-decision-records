# ADR golang-040: Mapper Layer

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges golang-056 (Mapper). Related: [ADR golang-038](038-use-strict-layering.md), [ADR golang-037](037-anonymous-struct.md), [ADR backend-001](../backend/001-use-camel-case-for-rest-response.md), [ADR backend-025](../backend/025-json-response.md)

## Context

In a layered architecture ([ADR golang-038](038-use-strict-layering.md)) the same concept has several
representations:

- **domain** – rich models with invariants and behavior;
- **persistence** – rows optimized for storage (`db` tags, nullable columns, JSON columns);
- **API** – request/response types optimized for serialization (`json` tags, `camelCase`);
- **external services** – third-party payloads with their own names, formats and enums.

Using one struct for all of them couples the layers: domain models get polluted with `json`/`db`
tags, a column rename leaks into the public API, and packages start importing each other in cycles.
The fix is a mapping step at each boundary (also known as the adapter pattern). The questions are
where mapping code lives, what it looks like and how it is named.

## Decision

Each boundary has explicit mapping functions, owned by the **outer** package (adapter or
presentation), never by the domain. Mappers are plain, unexported functions named `toXyz`; we do not
introduce generic mapper interfaces or mapper structs.

Rules:

1. Mapping code MUST live in the package that owns the non-domain representation: `adapter/postgres`
   maps rows ↔ domain, `rest` maps requests/responses ↔ domain, `adapter/stripe` maps provider
   payloads ↔ domain. The domain never imports these representations.
2. Mappers MUST be functions named after their **destination**: `toUser(row userRow) (domain.User,
   error)` and `toUserRow(u domain.User) userRow`. A pair of `toXyz` functions per boundary covers
   both directions; each function maps from exactly one source to one destination.
3. Mapping **inward** (into the domain) MUST go through domain constructors/parsers so invariants are
   enforced, and therefore returns an error. Mapping **outward** from a valid domain value SHOULD NOT
   fail and returns no error.
4. Mappers MUST be pure: no I/O, no clock, no ID generation, no logging. Business decisions (default
   status, timestamps) belong to the domain or application service.
5. Slices use one generic helper rather than hand-written loops per type:

   ```go
   package mapx

   func Slice[From, To any](in []From, f func(From) To) []To {
       out := make([]To, len(in))
       for i, v := range in {
           out[i] = f(v)
       }
       return out
   }

   func SliceErr[From, To any](in []From, f func(From) (To, error)) ([]To, error) {
       out := make([]To, len(in))
       for i, v := range in {
           t, err := f(v)
           if err != nil {
               return nil, fmt.Errorf("map item %d: %w", i, err)
           }
           out[i] = t
       }
       return out, nil
   }
   ```

6. When two representations are identical and stable, an anonymous-struct DTO
   ([ADR golang-037](037-anonymous-struct.md)) MAY replace the mapper.
7. External enums MUST be mapped with an exhaustive `switch` that returns an error for unknown
   values; never cast provider strings directly into domain types.
8. Every mapper pair SHOULD have a round-trip table-driven test.

### Persistence boundary

```go
package postgres

type userRow struct {
    ID        int64     `db:"id"`
    Name      string    `db:"name"`
    Email     string    `db:"email"`
    Status    string    `db:"status"`
    Tags      []string  `db:"tags"` // text[] column, scanned natively by pgx
    CreatedAt time.Time `db:"created_at"`
    UpdatedAt time.Time `db:"updated_at"`
}

func toUserRow(u domain.User) userRow {
    return userRow{
        ID:        u.ID.Int64(),
        Name:      u.Profile.Name,
        Email:     u.Profile.Email,
        Status:    string(u.Status),
        Tags:      u.Tags,
        CreatedAt: u.CreatedAt,
        UpdatedAt: u.UpdatedAt,
    }
}

func toUser(r userRow) (domain.User, error) {
    id, err := domain.NewUserID(r.ID)
    if err != nil {
        return domain.User{}, fmt.Errorf("to user: %w", err)
    }
    profile, err := domain.NewUserProfile(r.Name, r.Email)
    if err != nil {
        return domain.User{}, fmt.Errorf("to user: %w", err)
    }
    status, err := domain.ParseUserStatus(r.Status)
    if err != nil {
        return domain.User{}, fmt.Errorf("to user: %w", err)
    }
    return domain.User{
        ID: id, Profile: profile, Status: status, Tags: r.Tags,
        CreatedAt: r.CreatedAt, UpdatedAt: r.UpdatedAt,
    }, nil
}

func (r *UserRepository) Find(ctx context.Context, id domain.UserID) (domain.User, error) {
    var row userRow
    err := r.db.QueryRowContext(ctx,
        `SELECT id, name, email, status, tags, created_at, updated_at FROM users WHERE id = $1`,
        id.Int64(),
    ).Scan(&row.ID, &row.Name, &row.Email, &row.Status, &row.Tags, &row.CreatedAt, &row.UpdatedAt)
    if errors.Is(err, sql.ErrNoRows) {
        return domain.User{}, domain.ErrUserNotFound
    }
    if err != nil {
        return domain.User{}, fmt.Errorf("find user %d: %w", id.Int64(), err)
    }
    return toUser(row)
}
```

### API boundary

Response fields are `camelCase` ([ADR backend-001](../backend/001-use-camel-case-for-rest-response.md))
and the handler wraps them in the standard envelope ([ADR backend-025](../backend/025-json-response.md)).

```go
package rest

type userResponse struct {
    ID        int64     `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    Status    string    `json:"status"`
    Tags      []string  `json:"tags"`
    CreatedAt time.Time `json:"createdAt"`
    UpdatedAt time.Time `json:"updatedAt"`
}

type createUserRequest struct {
    Name  string   `json:"name"`
    Email string   `json:"email"`
    Tags  []string `json:"tags,omitempty"`
}

func toUserResponse(u domain.User) userResponse {
    return userResponse{
        ID: u.ID.Int64(), Name: u.Profile.Name, Email: u.Profile.Email,
        Status: string(u.Status), Tags: u.Tags,
        CreatedAt: u.CreatedAt, UpdatedAt: u.UpdatedAt,
    }
}

// Inward mapping targets the use case input, not a fully built domain entity;
// the use case decides defaults such as status and timestamps.
func toCreateUserInput(req createUserRequest) application.CreateUserInput {
    return application.CreateUserInput{Name: req.Name, Email: req.Email, Tags: req.Tags}
}
```

### External service boundary

```go
package crm

type crmUser struct {
    UserID      string `json:"user_id"` // provider's casing, not ours
    DisplayName string `json:"display_name"`
    Status      string `json:"user_status"`
}

func toUserStatus(s string) (domain.UserStatus, error) {
    switch s {
    case "ACTIVE":
        return domain.UserStatusActive, nil
    case "INACTIVE":
        return domain.UserStatusInactive, nil
    case "SUSPENDED":
        return domain.UserStatusSuspended, nil
    default:
        return "", fmt.Errorf("to user status: unknown crm status %q", s)
    }
}
```

### Testing

```go
func TestUserRowRoundTrip(t *testing.T) {
    want := fixtureUser(t) // valid domain.User
    got, err := toUser(toUserRow(want))
    if err != nil {
        t.Fatal(err)
    }
    if diff := cmp.Diff(want, got); diff != "" {
        t.Errorf("round trip mismatch (-want +got):\n%s", diff)
    }
}
```

## Consequences

### Positive

- Layers evolve independently: a column rename or API field rename touches one mapper.
- Domain models stay free of serialization tags and infrastructure types.
- Invariants are enforced whenever data enters the domain, including data read from the database.
- Plain functions are trivial to test and need no wiring.

### Negative / Trade-offs

- Boilerplate for near-identical structs; mitigated by `mapx.Slice` and anonymous-struct DTOs.
- Extra allocations and copying, negligible compared with I/O in practice.
- Mapping rules can drift between boundaries if not covered by round-trip tests.

## Alternatives Considered

- **Generic `Mapper[From, To]` interfaces and injected mapper structs:** rejected; they add wiring and
  indirection without enabling anything a function does not.
- **One model with `json` and `db` tags:** rejected; couples API, storage and domain.
- **Reflection-based auto-mappers:** rejected; silent mismatches and no invariant checks.

## References

- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
