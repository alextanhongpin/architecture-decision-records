# ADR python-001: Repository Pattern in Python

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-006](../golang/006-repository-pattern.md), [ADR test-003](../test/003-test-repository.md)

## Context

Business code that queries the database directly is hard to test and hard to change when the
data source changes. The Repository pattern (Fowler, *Patterns of Enterprise Application
Architecture*) abstracts data access behind a collection-like interface, so business code does
not care how data is stored or retrieved. The original document was written as an RFC; this
ADR records the decision in our standard format and fixes the example code (untyped `List`,
the built-in `id` shadowed, no generic entity type).

## Decision

Python services access persistence through **repositories** defined as typed interfaces
(`typing.Protocol`) and implemented per data source. Business functions depend on the
interface, never on a concrete database client.

Rules:

- One repository per aggregate/entity, with collection-like methods: `get_all`, `get`, `add`,
  `remove` (plus specific query methods as needed).
- Interfaces use `typing.Protocol` with generics so implementations need not inherit; `abc.ABC`
  is acceptable where runtime enforcement is wanted.
- `get` returns `None` when not found (or raises a domain `NotFoundError` where the use case
  requires the entity); repositories never leak driver exceptions.
- Concrete repositories are tested against a real database ([ADR test-003](../test/003-test-repository.md));
  business code is tested with the in-memory implementation.

```python
from dataclasses import dataclass
from typing import Generic, Protocol, TypeVar

T = TypeVar("T")
ID = TypeVar("ID", contravariant=True)


class Repository(Protocol, Generic[T, ID]):
    def get_all(self) -> list[T]: ...
    def get(self, entity_id: ID) -> T | None: ...
    def add(self, entity: T) -> None: ...
    def remove(self, entity_id: ID) -> None: ...


@dataclass
class User:
    id: int
    email: str


class InMemoryUserRepository:
    def __init__(self) -> None:
        self._data: dict[int, User] = {}

    def get_all(self) -> list[User]:
        return list(self._data.values())

    def get(self, entity_id: int) -> User | None:
        return self._data.get(entity_id)

    def add(self, entity: User) -> None:
        self._data[entity.id] = entity

    def remove(self, entity_id: int) -> None:
        self._data.pop(entity_id, None)


def count_users(repo: Repository[User, int]) -> int:
    return len(repo.get_all())
```

## Consequences

### Positive

- Clear separation between business and data access logic; easy to swap data sources or add
  caching.
- Business code is testable with an in-memory repository.

### Negative / Trade-offs

- An extra layer of indirection; trivial CRUD services may not need it.
- Complex queries can be awkward to express through a collection-like interface.

## Alternatives Considered

- **Using the ORM session directly in business code:** less code, but couples business logic to
  the ORM and the database.

## References

- Martin Fowler, *Patterns of Enterprise Application Architecture*, "Repository".
