# ADR golang-015: External API Client Integration

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-007](007-timeouts.md), [ADR golang-027](027-retry-mechanism.md), [ADR backend-008](../backend/008-use-circuit-breaker.md), [ADR golang-024](024-concrete-dependencies.md), [ADR golang-018](018-errors-management.md), [ADR golang-039](039-httpreplay.md)

## Context

Third-party API integrations (payments, CRM, identity providers) tend to leak into business
logic: vendor field names appear in domain structs, HTTP status codes are checked in use cases,
retries are bolted on inconsistently, and tests hit sandboxes or are skipped.

The original ADR proposed a sensible shape but had issues: it retried `POST` requests without an
idempotency key (risking duplicate charges), relied on the deprecated `net.Error.Temporary()`,
parsed `Retry-After` only as seconds (it may be an HTTP date), put `snake_case` JSON tags on the
domain model, used offset pagination, and hand-rolled a circuit breaker.

## Decision

Each external API gets its own package (`internal/adapters/<vendor>`) containing a typed client
that speaks the vendor's wire format and exposes **domain types and domain errors** to callers.
Resilience (timeouts, retries, rate limiting, circuit breaking) is applied inside the adapter.

Rules:

- **Package boundary:** vendor DTOs (`apiUser` with `email_address`, etc.) are unexported and
  mapped to domain types in the adapter. Domain types carry no vendor JSON tags.
- **Typed methods:** expose `CreateCustomer(ctx, domain.Customer) (domain.CustomerID, error)`,
  not a generic `Do(Request)` to callers. A small internal `do` helper handles encoding, headers,
  auth and decoding.
- **Concrete client:** the adapter is a concrete struct holding an injected `*http.Client`
  ([ADR golang-024](024-concrete-dependencies.md)); the consuming service declares the interface
  it needs.
- **Timeouts:** per-call context deadlines and transport limits per
  [ADR golang-007](007-timeouts.md). Never use `http.DefaultClient`.
- **Retries** follow [ADR golang-027](027-retry-mechanism.md): retry only on network errors,
  `429`, `502`, `503`, `504` (and `500` for idempotent requests); honour `Retry-After` (seconds or
  HTTP date); stay within the caller's deadline. Non-idempotent requests are retried **only** if
  the vendor supports an idempotency key and we send one (`Idempotency-Key` header, stable across
  attempts).
- **Circuit breaker** per vendor/host using a maintained library (e.g. `sony/gobreaker`) per
  [ADR backend-008](../backend/008-use-circuit-breaker.md); open-circuit errors map to a domain
  `ErrUnavailable`.
- **Client-side rate limiting** (`golang.org/x/time/rate`) when the vendor publishes limits.
- **Errors:** the adapter translates responses into domain sentinels/typed errors
  (`ErrNotFound`, `ErrConflict`, `*ValidationError`, `ErrUnavailable`) wrapping an `*HTTPError`
  that keeps status, vendor error code and request ID for logs. Callers use `errors.Is/As` and never
  inspect status codes ([ADR golang-018](018-errors-management.md)).
- Always drain and close response bodies; limit body size with `io.LimitReader`.
- **Pagination:** prefer the vendor's cursor; expose an iterator (`iter.Seq2[T, error]`) if callers
  need all pages.
- **Observability:** propagate `X-Request-ID`/`traceparent`; record latency, status and retry
  metrics per vendor endpoint. Never log credentials or full payloads with PII.
- **Testing:** unit tests use `httptest.Server` with recorded or hand-written responses (or
  replay per [ADR golang-039](039-httpreplay.md)); a small contract test suite runs against the
  vendor sandbox on a schedule, not on every PR.

### Adapter

```go
package crm

type Client struct {
	BaseURL string
	APIKey  string
	HTTP    *http.Client
	Breaker *gobreaker.CircuitBreaker[*http.Response]
	Retry   retry.Policy
}

type apiCustomer struct { // vendor wire format, unexported
	ID        string `json:"id"`
	EmailAddr string `json:"email_address"`
	FullName  string `json:"full_name"`
}

func (c *Client) GetCustomer(ctx context.Context, id string) (*customer.Customer, error) {
	var out apiCustomer
	if err := c.do(ctx, http.MethodGet, "/v1/customers/"+url.PathEscape(id), nil, "", &out); err != nil {
		return nil, fmt.Errorf("crm: get customer %s: %w", id, err)
	}
	return &customer.Customer{ID: out.ID, Email: out.EmailAddr, Name: out.FullName}, nil
}

func (c *Client) CreateCustomer(ctx context.Context, cu customer.Customer, idemKey string) (string, error) {
	in := apiCustomer{EmailAddr: cu.Email, FullName: cu.Name}
	var out apiCustomer
	if err := c.do(ctx, http.MethodPost, "/v1/customers", in, idemKey, &out); err != nil {
		return "", fmt.Errorf("crm: create customer: %w", err)
	}
	return out.ID, nil
}
```

### Error translation

```go
type HTTPError struct {
	Status    int
	Code      string // vendor error code
	RequestID string
}

func (e *HTTPError) Error() string { return fmt.Sprintf("http %d %s (request %s)", e.Status, e.Code, e.RequestID) }

func translate(resp *http.Response) error {
	herr := &HTTPError{Status: resp.StatusCode, RequestID: resp.Header.Get("X-Request-ID")}
	var body struct{ Code string `json:"code"` }
	_ = json.NewDecoder(io.LimitReader(resp.Body, 64<<10)).Decode(&body)
	herr.Code = body.Code

	switch resp.StatusCode {
	case http.StatusNotFound:
		return fmt.Errorf("%w: %w", customer.ErrNotFound, herr)
	case http.StatusConflict:
		return fmt.Errorf("%w: %w", customer.ErrConflict, herr)
	case http.StatusTooManyRequests, http.StatusServiceUnavailable, http.StatusBadGateway, http.StatusGatewayTimeout:
		return retry.Retryable(fmt.Errorf("%w: %w", customer.ErrUnavailable, herr), parseRetryAfter(resp.Header.Get("Retry-After")))
	default:
		return herr
	}
}

func parseRetryAfter(v string) time.Duration {
	if secs, err := strconv.Atoi(v); err == nil {
		return time.Duration(secs) * time.Second
	}
	if t, err := http.ParseTime(v); err == nil {
		return time.Until(t)
	}
	return 0
}
```

## Consequences

### Positive
- Business logic depends on domain types and errors only; vendors can be swapped or upgraded in
  one package.
- Consistent, safe resilience behavior; no duplicate side effects from retries.
- Fast, deterministic tests with a periodic real contract check.

### Negative / Trade-offs
- Mapping code and one adapter package per vendor.
- Vendors without idempotency support force us to avoid retrying writes, surfacing more errors.

## Alternatives Considered
- **Generated SDKs used directly in services** — fast to start, but leaks vendor types and error
  semantics. Allowed only inside the adapter package.
- **Generic shared API client with `Do(Request)`** — hides typed contracts and spreads status-code
  handling across callers. Rejected as a public API.

## References
- [RFC 9110 Retry-After](https://www.rfc-editor.org/rfc/rfc9110#field.retry-after)
- [sony/gobreaker](https://github.com/sony/gobreaker)
- [golang.org/x/time/rate](https://pkg.go.dev/golang.org/x/time/rate)
