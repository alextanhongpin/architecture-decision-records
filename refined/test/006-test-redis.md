# ADR test-006: Real or In-Memory Dependencies Instead of Mocks

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-003](003-test-repository.md), [ADR test-002](002-test-usecase.md)

## Context

The traditional advice is to mock dependencies in unit and integration tests. That advice is
largely outdated: developer machines and CI can run real dependencies in Docker, and many
dependencies have faithful in-memory implementations. Testing against real behavior gives more
confidence than mocks that encode our assumptions about the dependency.

## Decision

Tests use **real dependencies or faithful in-memory implementations** rather than mocks.
For Redis, we use **miniredis** (an in-memory Redis server for Go) in unit and use-case tests,
and a real Redis container where miniredis does not support a feature.

```go
func TestCache(t *testing.T) {
	mr := miniredis.RunT(t) // stopped automatically at test end
	client := redis.NewClient(&redis.Options{Addr: mr.Addr()})

	cache := NewCache(client)
	if err := cache.Set(ctx, "dev:usersvc:user:1", "alice", time.Minute); err != nil {
		t.Fatal(err)
	}

	mr.FastForward(2 * time.Minute) // test TTL expiry without sleeping
	if _, err := cache.Get(ctx, "dev:usersvc:user:1"); !errors.Is(err, ErrCacheMiss) {
		t.Fatalf("want ErrCacheMiss, got %v", err)
	}
}
```

Rules:

- Prefer, in order: in-memory implementation (miniredis) → container (dockertest/testcontainers)
  → hand-written fake → mock (last resort, e.g. for third-party HTTP APIs, where recorded
  responses are preferred).
- Features miniredis does not implement (some modules, Lua edge cases, cluster mode) are tested
  against a real Redis container.

## Consequences

### Positive

- Tests run without mocking our dependency and reflect real behavior (TTL, data types,
  transactions).
- Time control (`FastForward`) makes expiry tests fast and deterministic.

### Negative / Trade-offs

- In-memory implementations may differ subtly from the real server.
- Container-based tests are slower and need Docker.
