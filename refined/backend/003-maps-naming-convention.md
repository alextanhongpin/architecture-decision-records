# ADR backend-003: Name Maps Using the keyToValue Convention

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** —

## Context

Maps (dictionaries, lookup tables, indexes) are everywhere in our code, often nested. Two naming
styles are common:

- `valueByKey` — e.g. `namesByUserID`
- `keyToValue` — e.g. `userIDToName`

Mixing them in one codebase forces readers to work out the direction of each map, and the
`valueByKey` form becomes hard to read when nested (`namesByUserIDByRoomID` reads backwards).

## Decision

We name maps **`keyToValue`**: the key type first, then `To`, then the value. Nested maps chain
left to right in access order.

Rules:

- Map variables, fields and functions returning maps MUST use `keyToValue`
  (`userIDToName`, `roomIDToUserIDToName`).
- Use the singular for the key and singular/plural for the value as it really is
  (`categoryToProducts` holds slices, `emailToUserID` holds one ID).
- Reverse lookups are separate maps with their own name (`emailToUserID` alongside
  `userIDToEmail`); never reuse a map under a name with the opposite direction.
- Sets modelled as `map[K]struct{}` are named for their content (`seenUserIDs`), not `keyToX`.
- Short names (`m`, `idx`) are acceptable only in a scope of a few lines.
- Go identifier casing still applies (`userID`, not `userId`); JSON casing is a separate rule
  ([ADR backend-001](001-use-camel-case-for-rest-response.md)).

### Examples

```go
// Simple lookup
userIDToName := map[int64]string{1: "alice", 2: "bob"}

// Values are collections: plural value name
roleToPermissions := map[string][]string{
    "admin": {"read", "write", "delete"},
    "user":  {"read"},
}

// Nested: read in access order
roomIDToUserIDToName := map[string]map[int64]string{
    "room1": {1: "alice", 2: "bob"},
}
userIDToName = roomIDToUserIDToName["room1"]
name := userIDToName[1] // "alice"

// Reverse mapping is its own map
func buildEmailToUserID(userIDToEmail map[int64]string) map[string]int64 {
    emailToUserID := make(map[string]int64, len(userIDToEmail))
    for userID, email := range userIDToEmail {
        emailToUserID[email] = userID
    }
    return emailToUserID
}

// Index structures follow the same rule
termToDocumentIDs := map[string][]int64{"golang": {1, 3, 7}}
nodeToNeighbors := map[string][]string{"A": {"B", "C"}}
```

Named map types make complex keys self-documenting:

```go
type (
    UserID int64
    RoomID string
)

type RoomIDToUserIDToName map[RoomID]map[UserID]string
```

Small generic helpers are allowed where they remove repetition:

```go
func GetOrDefault[K comparable, V any](m map[K]V, key K, def V) V {
    if v, ok := m[key]; ok {
        return v
    }
    return def
}
```

### Anti-patterns

```go
usersByID := map[int64]User{} // valueByKey: do not use
idToUser  := map[int64]User{} // inconsistent with the line above in the same codebase
utu       := map[int64]string{} // unreadable abbreviation
data      := map[string]string{} // says nothing about key or value
```

### Adoption

- New code uses `keyToValue` immediately; enforced in code review.
- Existing `valueByKey` names are renamed opportunistically when the surrounding code is touched.

## Consequences

### Positive

- The direction of a map is obvious from its name, including nested maps.
- Consistent naming lowers review friction and onboarding time.

### Negative / Trade-offs

- Names get long for deeply nested maps; this is a useful signal that a named type or struct
  would be clearer.
- Not enforceable by a linter; relies on reviews.

## Alternatives Considered

- **`valueByKey`**: reads naturally for one level but inverts the access order when nested.
- **No convention**: leads to both styles in the same package.
