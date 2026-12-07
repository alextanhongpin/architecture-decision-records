# ADR database-011: Idempotency

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-020](../golang/020-idempotency.md), [ADR golang-036](../golang/036-batch-idempotency.md), [ADR backend-025](../backend/025-json-response.md), [ADR backend-035](../backend/035-redis-naming.md), [ADR backend-024](../backend/024-fencing.md)

## Context

Clients retry on timeouts and network errors. Without idempotency, a retried "create payment"
charges twice. Batch jobs that crash halfway get re-run and repeat the work they already did.
Event consumers see the same message more than once.

This ADR **owns the canonical idempotency decision**. The original version disagreed with itself
and with golang-020:

- Retention: Redis 24h, then 7× that on success, the database 7 days, and a table listing 30 days
  and 1 year.
- Status for a payload mismatch: a generic error here, `409` in golang-020.
- `INSERT ... ON CONFLICT DO NOTHING RETURNING` was used as a lock. On conflict it returns no row,
  so the code failed with an error instead of detecting the duplicate.
- The `UNIQUE` constraint covered the key alone while lookups used (key, operation).
- It "failed open" (skipped idempotency) when Redis was down, even for payments.

## Decision

Summary: mutating endpoints that clients may retry accept an **`Idempotency-Key` header**. On first
use we store the key with a **SHA-256 hash of the request** and, once done, the **response**. A
replay with the same key and the same payload returns the stored response. The same key with a
**different payload returns `422`**. Records are retained for **24 hours**.

### HTTP contract

| Situation | Response |
|---|---|
| New key | Execute, store the response, return it |
| Same key, same request hash, completed | Replay the stored status code and body, with header `Idempotent-Replayed: true` |
| Same key, different request hash | `422 Unprocessable Entity`, code `IDEMPOTENCY_KEY_MISMATCH` |
| Same key, original request still in progress | `409 Conflict`, code `IDEMPOTENCY_REQUEST_IN_PROGRESS`, with `Retry-After` |
| Key missing on an endpoint that requires it | `400 Bad Request`, code `IDEMPOTENCY_KEY_REQUIRED` |
| Key malformed (not 1–255 printable ASCII chars) | `400 Bad Request`, code `VALIDATION_FAILED` |

Errors use the standard envelope ([ADR backend-025](../backend/025-json-response.md)).

### Rules

- Endpoints that move money or create resources with side effects (`POST` payments, orders,
  transfers) **MUST** require `Idempotency-Key`. Other non-idempotent `POST`/`PATCH` endpoints
  **SHOULD** accept it. `PUT` and `DELETE` must already be idempotent by design.
- Keys are client-generated, high-entropy values (UUIDv4/v7). Keys are **scoped** per authenticated
  principal and endpoint: the stored key is `(tenant/user, method + route, Idempotency-Key)`.
- Request hash = SHA-256 over method, route, and the canonicalized body. Canonicalize by decoding
  into the request DTO and re-encoding it, so field order and whitespace do not matter.
- Retention is **24 hours** from first use, enforced by `expires_at` and a periodic cleanup job (or
  Redis TTL). After expiry, a key is treated as new.
- Store the final response (status, selected headers, body) for success and for deterministic
  client errors (4xx except `408`, `409` and `429`). On `5xx`, timeouts and `429`, **delete** the
  record so the client may retry with the same key.
- The key record is claimed **atomically** before executing (`INSERT` against a unique constraint,
  or Redis `SET NX`). Only the claimant executes.
- In-progress records carry a lease (`locked_until`, default 60s). A record whose lease has expired
  may be reclaimed. This recovers from crashes mid-request. Side effects downstream must themselves
  be idempotent (see below), because a reclaimed request runs again.
- **Storage**: PostgreSQL is the default store. When the operation writes to the same database, the
  idempotency record and the business write **MUST** commit in the same transaction. Redis **MAY**
  be used for endpoints without a database write. Keys follow
  `<env>:<service>:idempotency:<scope-hash>` with a 24h TTL ([ADR backend-035](../backend/035-redis-naming.md)).
- If the idempotency store is unavailable, endpoints that require a key **MUST** fail closed
  (`503`). They never execute without protection.
- Propagate idempotency downstream: pass a deterministic key (for example
  `<our-key>:<step>`) to payment providers and other services that support one.

### Schema (PostgreSQL)

```sql
CREATE TABLE idempotency_keys (
    scope           text        NOT NULL,  -- principal + method + route
    key             text        NOT NULL,
    request_hash    bytea       NOT NULL,
    status          text        NOT NULL DEFAULT 'in_progress'
                    CHECK (status IN ('in_progress', 'completed')),
    response_status integer,
    response_body   jsonb,
    locked_until    timestamptz NOT NULL,
    created_at      timestamptz NOT NULL DEFAULT now(),
    expires_at      timestamptz NOT NULL DEFAULT now() + interval '24 hours',
    PRIMARY KEY (scope, key),
    CONSTRAINT idempotency_completed_has_response
        CHECK (status <> 'completed' OR response_status IS NOT NULL)
);
CREATE INDEX idempotency_keys_expires_idx ON idempotency_keys (expires_at);
-- Cleanup job (batched): DELETE FROM idempotency_keys WHERE expires_at < now() ...
```

### Middleware core

```go
var (
	ErrKeyMismatch = errors.New("idempotency key reused with different payload")
	ErrInProgress  = errors.New("request with this idempotency key is in progress")
)

type Stored struct {
	Status int
	Body   []byte
}

// Begin claims (scope, key). It returns a stored response to replay, or nil if the
// caller now owns the key and must execute the request and call Complete or Release.
func (s *Store) Begin(ctx context.Context, scope, key string, hash []byte) (*Stored, error) {
	var (
		gotHash  []byte
		status   string
		respCode sql.NullInt32
		respBody []byte
		claimed  bool
	)
	err := s.db.QueryRowContext(ctx, `
		INSERT INTO idempotency_keys (scope, key, request_hash, locked_until)
		VALUES ($1, $2, $3, now() + interval '60 seconds')
		ON CONFLICT (scope, key) DO UPDATE
		    SET locked_until = EXCLUDED.locked_until
		    WHERE idempotency_keys.status = 'in_progress'
		      AND idempotency_keys.locked_until < now()
		      AND idempotency_keys.request_hash = EXCLUDED.request_hash
		RETURNING request_hash, status, response_status, response_body, true`,
		scope, key, hash,
	).Scan(&gotHash, &status, &respCode, &respBody, &claimed)
	if errors.Is(err, sql.ErrNoRows) {
		// Conflict and not reclaimable: read the existing record.
		err = s.db.QueryRowContext(ctx, `
			SELECT request_hash, status, response_status, response_body
			FROM idempotency_keys WHERE scope = $1 AND key = $2`,
			scope, key).Scan(&gotHash, &status, &respCode, &respBody)
		if err != nil {
			return nil, fmt.Errorf("read idempotency key: %w", err)
		}
		switch {
		case !bytes.Equal(gotHash, hash):
			return nil, ErrKeyMismatch
		case status == "in_progress":
			return nil, ErrInProgress
		default:
			return &Stored{Status: int(respCode.Int32), Body: respBody}, nil
		}
	}
	if err != nil {
		return nil, fmt.Errorf("claim idempotency key: %w", err)
	}
	return nil, nil // claimed: execute the request
}

// Complete stores the response. Pass the business transaction so both commit together.
func (s *Store) Complete(ctx context.Context, tx *sql.Tx, scope, key string, st Stored) error {
	_, err := tx.ExecContext(ctx, `
		UPDATE idempotency_keys
		SET status = 'completed', response_status = $3, response_body = $4
		WHERE scope = $1 AND key = $2`, scope, key, st.Status, st.Body)
	if err != nil {
		return fmt.Errorf("complete idempotency key: %w", err)
	}
	return nil
}

// Release deletes the claim after a retryable failure (5xx, timeout).
func (s *Store) Release(ctx context.Context, scope, key string) error {
	_, err := s.db.ExecContext(ctx,
		`DELETE FROM idempotency_keys WHERE scope = $1 AND key = $2 AND status = 'in_progress'`, scope, key)
	if err != nil {
		return fmt.Errorf("release idempotency key: %w", err)
	}
	return nil
}
```

The HTTP middleware maps `ErrKeyMismatch` → 422 and `ErrInProgress` → 409. It replays `Stored`
responses with `Idempotent-Replayed: true` and logs the outcome with `request_id`.

### Batch idempotency ([ADR golang-036](../golang/036-batch-idempotency.md))

A batch, such as a bulk top-up paid once and executed as N provider calls, is a persisted workflow.
It is not a cached HTTP response:

1. The batch has a deterministic key (from the client's `Idempotency-Key` or derived from its
   inputs). Creating it twice returns the existing batch.
2. Each item has a deterministic key `(batch_id, item_seq)`, with a unique constraint and its own
   status (`pending`, `succeeded`, `failed_permanent`). The item key is sent downstream as that
   provider's idempotency key.
3. One worker processes a batch at a time: claim it with `pg_try_advisory_xact_lock` or
   `FOR UPDATE SKIP LOCKED` ([ADR database-008](../database/008-pessimistic-locking.md)).
4. Items are processed in order with a persisted cursor. After a crash, the worker resumes from the
   cursor, skips completed items and retries `pending` ones (safe, because the downstream key is
   reused).
5. When every item is terminal, the batch is marked completed. Failed items trigger compensation
   (refund), as in a saga.

```sql
CREATE TABLE batch_items (
    batch_id     uuid    NOT NULL REFERENCES batches (id),
    item_seq     integer NOT NULL,
    payload      jsonb   NOT NULL,
    status       text    NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending', 'succeeded', 'failed_permanent')),
    result       jsonb,
    attempts     integer NOT NULL DEFAULT 0,
    updated_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (batch_id, item_seq)
);
```

Batch and item rows are business records, retained as long as the domain requires (audit), not 24h.
The 24h retention applies to the HTTP `Idempotency-Key` record that created the batch.

### Event consumers

Consumers deduplicate on the message ID. They insert into
`processed_messages (consumer, message_id)` in the same transaction as the effect, and skip the
message when the row already exists.

## Consequences

### Positive

- Safe client retries, with one contract across all services.
- Crash recovery through leases and resumable batches.
- No double charges even when the idempotency store is degraded (fail closed).

### Negative / Trade-offs

- An extra write per protected request, plus a cleanup job.
- A replay after 24h executes again; clients must not reuse keys for different intents.
- Downstream systems without idempotency support remain an at-least-once risk on lease reclaim.

## Alternatives Considered

- **Multi-tier retention (24h/7d/30d/1y)**. Rejected: one retention period keeps the behavior predictable.
- **Redis as the default store**. Rejected: it cannot commit atomically with the business write.
  Still allowed for endpoints that make no database write.
- **Natural-key deduplication only** (unique constraints on business fields). Still used as a
  backstop, but it cannot replay responses.
