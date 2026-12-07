# ADR golang-020: Idempotency in Go Services

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Aligns with the canonical [ADR database-011](../database/011-idempotency.md) (owner). Related: [ADR golang-036](036-batch-idempotency.md), [ADR golang-008](008-unit-of-work.md), [ADR golang-016](016-saga.md), [ADR golang-009](009-distributed-lock.md), [ADR backend-035](../backend/035-redis-naming.md)

## Context

Clients retry on timeouts, queues redeliver messages, and jobs re-run after crashes. Any of these
can repeat a side effect (double charge, duplicate email). [ADR database-011](../database/011-idempotency.md)
owns the HTTP contract and storage schema; this ADR describes how Go services implement it and how
to choose idempotency keys for non-HTTP operations.

The original golang-020 conflicted with the canonical decision in several places, all resolved
here in favour of database-011: it returned `409` for a payload mismatch (canonical: `422`) and
`202` for an in-progress request (canonical: `409` with `Retry-After`), generated a key on the
server when the client sent none (canonical: `400 IDEMPOTENCY_KEY_REQUIRED` on endpoints that
require it), retained keys for 7–30 days (canonical: 24h), cached failed responses including 5xx
(canonical: 5xx/timeouts/429 release the key), used a re-entrant check-then-create with recursion,
`go-redis/v8`, and an `i9y:` key prefix instead of our Redis naming convention.

## Decision

Idempotency is implemented once, as reusable middleware plus a store, and applied per route.
Business operations below the HTTP layer are made idempotent with deterministic keys and database
constraints.

### HTTP endpoints (contract from database-011)

| Situation | Response |
|---|---|
| New key | Execute; store status + body; return |
| Same key + same request hash, completed | Replay stored response, header `Idempotent-Replayed: true` |
| Same key + different request hash | `422`, code `IDEMPOTENCY_KEY_MISMATCH` |
| Same key, original still in progress | `409`, code `IDEMPOTENCY_REQUEST_IN_PROGRESS`, `Retry-After` |
| Key missing where required | `400`, code `IDEMPOTENCY_KEY_REQUIRED` |
| Handler returned 5xx / timeout / 429 | Key released; client may retry with the same key |

Rules:

- Middleware is opt-in per route (`idempotency.Require(store)` for payments/orders,
  `idempotency.Accept(store)` for other non-idempotent `POST`/`PATCH`).
- **Scope** = authenticated principal + method + route pattern (`r.Pattern`, Go 1.23+) + key.
- **Request hash** = SHA-256 over method, route pattern and the canonicalized body (decode into
  the DTO and re-encode), so whitespace/field order do not matter.
- **Store:** Postgres by default ([ADR database-011](../database/011-idempotency.md) schema). When
  the handler writes to the same database, `Complete` runs in the handler's unit-of-work
  transaction ([ADR golang-008](008-unit-of-work.md)) so the business write and the stored
  response commit together. Redis (go-redis v9, `SET NX` with 24h TTL, key
  `<env>:<service>:idempotency:<scope-hash>` per [ADR backend-035](../backend/035-redis-naming.md))
  is allowed only for endpoints without a database write.
- If the store is unavailable, required endpoints fail closed with `503`.
- Responses are captured with a `ResponseWriter` wrapper; only success and deterministic 4xx
  (except 408/409/429) are stored.
- Retention is 24h; cleanup is a batched background job.

### Middleware

```go
func Require(store *Store, logger *slog.Logger) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			key := r.Header.Get("Idempotency-Key")
			if key == "" {
				httpx.WriteError(w, r, logger, ErrKeyRequired) // 400 IDEMPOTENCY_KEY_REQUIRED
				return
			}
			body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))
			if err != nil {
				httpx.WriteError(w, r, logger, err)
				return
			}
			r.Body = io.NopCloser(bytes.NewReader(body))

			scope := auth.Principal(r.Context()) + " " + r.Method + " " + r.Pattern
			hash := requestHash(r.Method, r.Pattern, body)

			stored, err := store.Begin(r.Context(), scope, key, hash)
			switch {
			case errors.Is(err, ErrKeyMismatch): // mapped to 422 IDEMPOTENCY_KEY_MISMATCH
				httpx.WriteError(w, r, logger, err)
				return
			case errors.Is(err, ErrInProgress): // mapped to 409 IDEMPOTENCY_REQUEST_IN_PROGRESS
				w.Header().Set("Retry-After", "1")
				httpx.WriteError(w, r, logger, err)
				return
			case err != nil: // store unavailable: fail closed
				httpx.WriteError(w, r, logger, fmt.Errorf("%w: %w", apperr.ErrUnavailable, err))
				return
			case stored != nil:
				w.Header().Set("Idempotent-Replayed", "true")
				w.Header().Set("Content-Type", "application/json")
				w.WriteHeader(stored.Status)
				_, _ = w.Write(stored.Body)
				return
			}

			rec := &recorder{ResponseWriter: w, status: http.StatusOK}
			ctx := WithClaim(r.Context(), scope, key) // handler calls store.Complete inside its tx
			next.ServeHTTP(rec, r.WithContext(ctx))

			if !cacheable(rec.status) {
				_ = store.Release(context.WithoutCancel(r.Context()), scope, key)
			}
		})
	}
}

func cacheable(status int) bool {
	switch {
	case status >= 500, status == http.StatusRequestTimeout, status == http.StatusConflict, status == http.StatusTooManyRequests:
		return false
	}
	return true
}
```

`Store.Begin/Complete/Release` are the implementation shown in
[ADR database-011](../database/011-idempotency.md).

### Choosing keys for internal operations

Not every idempotent operation is an HTTP request. Classify the operation and derive the key:

| Category | Example | Key / mechanism |
|---|---|---|
| **Identity-based** — a resource is created once | create user for an email, import row from file | Natural key with a `UNIQUE` constraint; `INSERT ... ON CONFLICT DO NOTHING` |
| **Operation-based** — an action happens once per identity and period | send daily digest | `<operation>:<identity>:<period>`, e.g. `send-digest:user-42:2026-12-06`, stored with a unique constraint; payload hash checked |
| **Sequential state** — new resources must not run concurrently or out of order | user withdrawals | Key on the previous state, e.g. `payout:user-42:after:<last_withdrawal_id>`, unique per user; the next withdrawal can only be created after the last one is terminal |

Rules for internal keys:

- Always prefix the key with the **operation name**; a bare resource ID is ambiguous
  (`order-payment:order-123` vs `order-refund:order-123`).
- Message consumers record processed message IDs (`processed_messages(consumer, message_id)`
  unique) in the same transaction as their effect.
- Downstream calls receive a deterministic key derived from ours (`<key>:<step>`), as in sagas
  ([ADR golang-016](016-saga.md)).
- Idempotency is not locking: concurrency is controlled by the atomic claim (unique insert / `SET NX`);
  a distributed lock ([ADR golang-009](009-distributed-lock.md)) is not a substitute.

### Metrics and testing

- Export counters for `idempotency_outcome{route, outcome=new|replay|mismatch|in_progress|released}`;
  a high replay ratio signals retry storms or client bugs.
- Tests fire N concurrent requests with the same key (some with different payloads) against a
  real Postgres and assert exactly one execution, one stored response, and the expected
  `422`/`409` codes; chaos tests stop the store to verify fail-closed behavior.

## Consequences

### Positive
- Safe client and job retries; no duplicate charges or emails.
- One middleware and one store across services, matching the canonical contract.
- Clear guidance for idempotency keys beyond HTTP.

### Negative / Trade-offs
- Extra write per protected request and a cleanup job.
- Body buffering limits request size for protected routes.
- Fail-closed means store outages make protected endpoints unavailable.

## Alternatives Considered
- **Server-generated keys when missing** — gives no protection against client retries. Rejected.
- **Redis-only store** — fast but cannot commit atomically with the business write and loses data
  on restart. Restricted to endpoints without database writes.
- **Long retention (7–30 days)** — more storage, little benefit beyond client retry windows.

## References
- [Stripe idempotent requests](https://stripe.com/docs/api/idempotent_requests)
- [AWS: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [IETF draft: The Idempotency-Key HTTP header](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
