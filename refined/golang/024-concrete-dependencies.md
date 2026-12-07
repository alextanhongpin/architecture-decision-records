# ADR golang-024: Concrete Dependencies for External Services

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-006](006-repository-pattern.md), [ADR golang-015](015-external-api-clients.md), [ADR golang-086](086-remove-constructor.md), [ADR database-004](../database/004-dockertest.md), [ADR backend-035](../backend/035-redis-naming.md)

## Context

A common Go habit is to wrap every client — `*http.Client`, `*redis.Client`, `*sql.DB` — in a
hand-written interface purely so it can be mocked. These interfaces mirror large APIs, drift from
the real behavior, and the mocks verify call sequences rather than outcomes. Meanwhile the Go
ecosystem offers real or high-fidelity test doubles:

- `net/http/httptest` for HTTP servers and clients;
- `miniredis` (and a real Redis in CI) for Redis;
- dockertest/testcontainers for Postgres and other databases ([ADR database-004](../database/004-dockertest.md)).

The original ADR made this point well but had inconsistencies: constructors created their own
`*http.Client` and `*redis.Client` (hidden dependencies, contradicting
[ADR golang-086](086-remove-constructor.md)), the Redis key prefix was `prefix:key` instead of our
naming convention, tests matched error strings, used the deprecated `postgres.RunContainer`, a
5-second container startup timeout, and `interface{}`.

## Decision

Depend on concrete client types for infrastructure that has good test tooling, and test against
real or high-fidelity doubles. Use interfaces at **domain boundaries** — declared by the consumer
and kept small — where multiple implementations exist or a fake is genuinely simpler.

Rules:

- Infrastructure adapters (repositories, caches, API clients) hold concrete clients as exported
  fields: `*http.Client`, `*redis.Client`, `*sql.DB`. These are built once in the composition root
  and injected; adapters never construct their own clients.
- Do not define interfaces that merely mirror a client library's API for mocking.
- Interfaces are declared by the consumer (application/domain service) and contain only the methods
  it uses ([ADR golang-006](006-repository-pattern.md)). Use them for: business capabilities with
  multiple implementations (payment providers), vendors without good test tooling, and to unit-test
  use cases with simple fakes.
- Tests for adapters use: `httptest.NewServer` for HTTP; `miniredis.RunT` for Redis unit tests and a
  real Redis in integration tests (miniredis does not implement everything, e.g. some Lua and
  cluster behaviors); dockertest/testcontainers with migrations applied for databases.
- Tests assert outcomes and errors with `errors.Is/As`, not error strings.
- Redis keys follow `<env>:<service>:<entity>:<id>` with a TTL ([ADR backend-035](../backend/035-redis-naming.md)).

### HTTP adapter and test

```go
type UserAPI struct {
	HTTP    *http.Client // injected; timeouts configured in main (ADR golang-007)
	BaseURL string
	APIKey  string
}

func (a *UserAPI) GetUser(ctx context.Context, id string) (*User, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, a.BaseURL+"/users/"+url.PathEscape(id), nil)
	if err != nil {
		return nil, fmt.Errorf("get user: %w", err)
	}
	req.Header.Set("Authorization", "Bearer "+a.APIKey)
	resp, err := a.HTTP.Do(req)
	if err != nil {
		return nil, fmt.Errorf("get user %s: %w", id, err)
	}
	defer resp.Body.Close()
	if resp.StatusCode == http.StatusNotFound {
		return nil, fmt.Errorf("%w: %s", ErrUserNotFound, id)
	}
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("get user %s: unexpected status %d", id, resp.StatusCode)
	}
	var u User
	if err := json.NewDecoder(resp.Body).Decode(&u); err != nil {
		return nil, fmt.Errorf("get user %s: decode: %w", id, err)
	}
	return &u, nil
}

func TestUserAPI_GetUser(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		assert.Equal(t, "/users/123", r.URL.Path)
		assert.Equal(t, "Bearer test-key", r.Header.Get("Authorization"))
		if r.URL.Path == "/users/404" {
			w.WriteHeader(http.StatusNotFound)
			return
		}
		_ = json.NewEncoder(w).Encode(User{ID: "123", Name: "John"})
	}))
	t.Cleanup(srv.Close)

	api := &UserAPI{HTTP: srv.Client(), BaseURL: srv.URL, APIKey: "test-key"}
	u, err := api.GetUser(t.Context(), "123")
	require.NoError(t, err)
	assert.Equal(t, "John", u.Name)
}
```

### Redis cache and test

```go
type UserCache struct {
	Redis  *redis.Client // go-redis v9, injected
	Prefix string        // "<env>:<service>"
	TTL    time.Duration
}

func (c *UserCache) key(id string) string { return c.Prefix + ":user:" + id }

func (c *UserCache) Get(ctx context.Context, id string) (*User, error) {
	b, err := c.Redis.Get(ctx, c.key(id)).Bytes()
	if errors.Is(err, redis.Nil) {
		return nil, ErrCacheMiss
	}
	if err != nil {
		return nil, fmt.Errorf("cache get %s: %w", id, err)
	}
	var u User
	if err := json.Unmarshal(b, &u); err != nil {
		return nil, fmt.Errorf("cache decode %s: %w", id, err)
	}
	return &u, nil
}

func TestUserCache_Expiry(t *testing.T) {
	mr := miniredis.RunT(t)
	c := &UserCache{Redis: redis.NewClient(&redis.Options{Addr: mr.Addr()}), Prefix: "test:users", TTL: time.Minute}
	require.NoError(t, c.Set(t.Context(), &User{ID: "1"}))

	mr.FastForward(2 * time.Minute)
	_, err := c.Get(t.Context(), "1")
	assert.ErrorIs(t, err, ErrCacheMiss)
}
```

### Database

Repositories take `*sql.DB` and are tested against Postgres started with dockertest/testcontainers
(`postgres.Run(ctx, "postgres:17-alpine", ...)`, wait strategy with a ≥ 60s timeout), migrations
applied once per package in `TestMain` ([ADR database-004](../database/004-dockertest.md)).

### Interface at the domain boundary

```go
// Declared by the order service; two real implementations exist.
type PaymentProcessor interface {
	Charge(ctx context.Context, p Payment, idemKey string) (*Receipt, error)
}

type OrderService struct {
	Payments PaymentProcessor        // interface: several providers, fakeable
	Orders   *postgres.OrderRepository // concrete: tested against a real DB
}
```

## Consequences

### Positive
- Less code: no mirror interfaces or generated mocks for infrastructure.
- Tests exercise real protocols and catch serialization, query and status-code bugs.
- Better navigation and IDE support with concrete types.

### Negative / Trade-offs
- Integration tests are slower and need Docker in CI.
- Swapping an infrastructure implementation requires touching the adapter (acceptable; adapters
  are small).
- miniredis gaps require some tests against real Redis.

## Alternatives Considered
- **Interface + mock for every dependency** — fast unit tests, but brittle and low-fidelity.
  Rejected for infrastructure.
- **Only end-to-end tests** — high fidelity, but slow and hard to diagnose.

## References
- [httptest](https://pkg.go.dev/net/http/httptest)
- [miniredis](https://github.com/alicebob/miniredis)
- [Testcontainers for Go](https://golang.testcontainers.org/)
