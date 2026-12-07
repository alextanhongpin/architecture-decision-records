# ADR database-018: Rate Limit Storage (Redis and PostgreSQL)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Aligns with [ADR backend-004](../backend/004-use-rate-limiting.md) (rate-limiting canonical); Go implementation in [ADR golang-095](../golang/095-rate-limit.md); key naming [ADR backend-035](../backend/035-redis-naming.md); [ADR database-015](015-debug-redis-memory.md)

## Context

[ADR backend-004](../backend/004-use-rate-limiting.md) decides *what* we limit and how clients
see it: token bucket / GCRA for distributed limits, `429` with `Retry-After` and `RateLimit-*`
headers. This ADR decides *where the state lives* and how it is stored safely.

The original draft proposed "database-based rate limiting" with SQLite for hot data and
PostgreSQL for persistence, three algorithms selected per resource, and progressive penalties.
That contradicts the canonical decision and has defects:

- SQLite is local to one instance, so a horizontally scaled endpoint gets N independent limits.
- The PostgreSQL sliding window counted and then inserted without locking, so concurrent requests
  were over-admitted.
- It passed Unix integers where `TIMESTAMPTZ` was expected.
- It identified users by a client-supplied `X-User-ID` header.
- It used legacy `X-RateLimit-*` headers, with `Limit` computed as `remaining + 1`.
- Every request turned into a database write transaction on the primary.

There are still legitimate needs for durable, exact state that the draft was reaching for:

- quotas over long periods (per day or month, often billing-relevant);
- penalties for repeated abuse that must survive restarts and Redis eviction;
- an audit trail of violations.

## Decision

**Request-path limits use GCRA state in Redis** (one atomic Lua script per check, as specified
in [ADR golang-095](../golang/095-rate-limit.md)). **Durable quotas and abuse penalties live in
PostgreSQL**, updated with single atomic statements and checked through a short-lived Redis
cache, never with read-then-write. SQLite and per-instance memory are not used for limits on
scaled endpoints.

### Redis (request-path limits)

- Keys MUST follow `<env>:<service>:ratelimit:<policy>:<subject>`. The subject is the
  authenticated user ID or API key ID taken from the auth context, or the client IP determined by
  the trusted edge. It is never a client-supplied identity header.
- One key per subject and policy holds the GCRA theoretical arrival time. The script sets a
  TTL equal to the time until the bucket is full again, so idle subjects cost nothing.
- The script MUST use Redis server time (`TIME`), so replica clock skew is irrelevant.
- Rate-limit state SHOULD live on a Redis instance or logical role with a non-evicting or
  `volatile-*` policy and memory alerts ([ADR database-015](015-debug-redis-memory.md)). Eviction
  of limiter keys silently resets limits.
- Failure policy per [ADR golang-095](../golang/095-rate-limit.md): fail open for general
  endpoints, fail closed for abuse-sensitive ones (login, OTP, password reset).
- Responses: `429` with the standard error envelope (code `RATE_LIMITED`), `Retry-After` (seconds),
  `RateLimit-Limit` (bucket capacity), `RateLimit-Remaining` and `RateLimit-Reset` (seconds).

### PostgreSQL (durable quotas and penalties)

- **Quotas** (for example 10,000 API calls per month per plan) use fixed calendar windows. One
  row per subject, quota and window is incremented atomically. The increment both checks and
  consumes in one statement, so concurrent requests cannot over-admit.
- To keep the primary off the hot path, request handlers MUST NOT call the quota statement on
  every request when the quota is large. They consume from Redis
  (`INCRBY <env>:<service>:quota:<quota>:<subject>:<window>`) and a flusher job writes the
  aggregated delta to Postgres every few seconds. Postgres is the source of truth for billing and
  for rebuilding the Redis counter. Small, exact quotas (for example 5 exports per day) MAY call
  Postgres directly.
- **Penalties.** A violation of a policy marked `penalize` upserts a row in
  `rate_limit_penalties`. The penalty duration grows exponentially with the violation count
  within a decay window (1 min, 2 min, 4 min, … up to 24 h). The active penalty is mirrored to
  Redis (`<env>:<service>:ratelimit:penalty:<subject>` with TTL = remaining penalty), so the
  request path checks only Redis.
- **Audit.** Violations are counted in metrics. We log one `warn` per subject per minute at most
  (keys `policy`, `subject_type`, never raw IPs of authenticated users), so logs do not become
  the attack amplifier.
- Configuration (policies, limits, quotas per plan) lives in typed configuration
  ([ADR backend-010](../backend/010-config.md)), not in a database table read on every request.

### Schema and statements

```sql
CREATE TABLE usage_quotas (
    subject       TEXT        NOT NULL,          -- 'user:42', 'apikey:7f3a'
    quota         TEXT        NOT NULL,          -- 'api_calls_monthly'
    window_start  TIMESTAMPTZ NOT NULL,          -- date_trunc('month', now())
    used          BIGINT      NOT NULL DEFAULT 0 CHECK (used >= 0),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (subject, quota, window_start)
);

CREATE TABLE rate_limit_penalties (
    subject            TEXT        NOT NULL,
    policy             TEXT        NOT NULL,
    violation_count    INTEGER     NOT NULL DEFAULT 0,
    last_violation_at  TIMESTAMPTZ NOT NULL,
    penalty_until      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (subject, policy)
);
CREATE INDEX idx_rate_limit_penalties_until ON rate_limit_penalties (penalty_until);
```

```sql
-- Consume n units of an exact quota atomically; returns no row when it would exceed the limit.
-- $1 subject, $2 quota, $3 window_start, $4 n, $5 limit
INSERT INTO usage_quotas AS q (subject, quota, window_start, used)
VALUES ($1, $2, $3, $4)
ON CONFLICT (subject, quota, window_start)
DO UPDATE SET used = q.used + EXCLUDED.used, updated_at = now()
    WHERE q.used + EXCLUDED.used <= $5
RETURNING used;
-- Note: the initial INSERT must be guarded by the caller ($4 <= $5).

-- Record a violation with exponential penalty; violations older than 1 h reset the count.
-- $1 subject, $2 policy
INSERT INTO rate_limit_penalties AS p (subject, policy, violation_count, last_violation_at, penalty_until)
VALUES ($1, $2, 1, now(), now() + interval '1 minute')
ON CONFLICT (subject, policy) DO UPDATE SET
    violation_count   = CASE WHEN p.last_violation_at < now() - interval '1 hour'
                             THEN 1 ELSE p.violation_count + 1 END,
    last_violation_at = now(),
    penalty_until     = now() + least(
        interval '1 minute' * power(2, CASE WHEN p.last_violation_at < now() - interval '1 hour'
                                            THEN 0 ELSE p.violation_count END),
        interval '24 hours')
RETURNING penalty_until;
```

```go
// ConsumeExact consumes n units of a small exact quota directly in Postgres.
func (q *Quotas) ConsumeExact(ctx context.Context, subject, quota string, n, limit int64) (used int64, err error) {
	if n > limit {
		return 0, ErrQuotaExceeded
	}
	window := q.windowStart(quota, time.Now().UTC())
	err = q.db.QueryRowContext(ctx, consumeSQL, subject, quota, window, n, limit).Scan(&used)
	if errors.Is(err, sql.ErrNoRows) {
		return 0, ErrQuotaExceeded // mapped to 429 RATE_LIMITED with Retry-After = window end
	}
	if err != nil {
		return 0, fmt.Errorf("consume quota %s for %s: %w", quota, subject, err)
	}
	return used, nil
}
```

Expired penalties and quota rows older than the retention period (13 months for billing
quotas) are deleted by a daily job on the queue ([ADR database-024](024-postgres-job-queue.md)).

## Consequences

### Positive

- One consistent limit across all replicas, with the client contract of backend-004.
- The request path costs a single Redis round trip. The database is not written per request for
  large quotas.
- Quotas and penalties are exact and durable where it matters (billing, abuse), and
  concurrency-safe through single-statement upserts.
- Identities come from authentication, not from spoofable headers.

### Negative / Trade-offs

- Two stores to operate; the Redis quota counter and Postgres can drift by up to one flush
  interval (acceptable for large quotas; small ones go direct).
- Redis unavailability needs an explicit fail-open/closed decision per policy.
- Penalty logic adds state that support staff must be able to inspect and clear (admin
  tool: delete the row and the Redis mirror key).

## Alternatives Considered

- **SQLite / in-process limiter (original draft):** fast but per-instance. Rejected for scaled
  endpoints; in-process token buckets remain the right tool for *outbound* throttling
  (golang-095).
- **PostgreSQL for every request-path check:** exact and durable, but adds a write transaction
  per request to the primary and needs locking to be correct. Rejected except for small exact
  quotas.
- **Sliding-window log in Redis sorted sets:** precise but O(requests) memory per subject.
  GCRA gives smoothing and burst with one value per key.
