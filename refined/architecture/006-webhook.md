# ADR architecture-006: Webhook Architecture

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-033](../backend/033-webhook-design.md) (implementation, headers, API), [ADR architecture-002](002-event-driven.md), [ADR architecture-003](003-background-job.md)

## Context

Webhooks push events to third-party HTTP endpoints we do not control, and we receive webhooks from
providers (payments, email, etc.). Receivers can be slow, down, misconfigured or malicious; networks
drop requests; events arrive duplicated and out of order. An in-memory dispatcher that fires
goroutines and keeps retries in a channel loses deliveries on restart and cannot be audited.

This ADR records the architectural shape of our webhook system. The payload format, header names,
signing code, subscription management API and receiver code are specified in
[ADR backend-033](../backend/033-webhook-design.md).

## Decision

**Outgoing webhooks are background jobs.** A domain event (written via the outbox) is fanned out to
one delivery job per matching subscription on the Postgres job queue
([ADR architecture-003](003-background-job.md)). Workers perform the HTTP call, record every attempt,
and retry with backoff. **Incoming webhooks are verified, persisted and acknowledged quickly**, then
processed asynchronously.

### Outgoing (provider) rules

1. **Durable fan-out.** No in-memory retry queues. Each delivery is a job with `external_id =
   <event_id>:<subscription_id>` so it is enqueued exactly once.
2. **Signed payloads.** Every request is signed with HMAC-SHA256 using a per-subscription secret,
   and includes a delivery ID and timestamp header (exact names in backend-033). The signature
   SHOULD cover the timestamp as well as the body so receivers can reject replays. Secret rotation
   supports two active secrets.
3. **Stable event IDs.** The event ID is the same across retries so receivers can deduplicate.
4. **Retry policy.** Retry on network errors, timeouts, `429` (honoring `Retry-After`) and `5xx`;
   do not retry other `4xx`. Exponential backoff with jitter over roughly 24 hours, then mark the
   delivery failed.
5. **Short timeouts.** Each attempt has a hard timeout (e.g. 10 s); receivers are expected to respond
   `2xx` quickly and process asynchronously.
6. **Per-endpoint isolation.** Rate-limit deliveries per subscription and automatically disable a
   subscription after sustained failures, notifying its owner. One slow endpoint must not starve
   others (separate queue or concurrency cap per endpoint).
7. **HTTPS only**, and outbound requests MUST be protected against SSRF (block private/link-local
   address ranges after DNS resolution).
8. **No ordering guarantee.** Document that events may arrive out of order; payloads carry
   `occurredAt` and are notification-style (IDs plus minimal data, see
   [ADR architecture-002](002-event-driven.md)).
9. **Observability.** Every attempt (status code, latency, error) is stored and exposed to
   subscribers; metrics for success rate, latency and backlog per endpoint.

### Incoming (receiver) rules

1. Verify the signature over the **raw body** with a constant-time comparison (`hmac.Equal`) before
   parsing; reject stale timestamps (more than 5 minutes of skew).
2. Deduplicate on the provider's event/delivery ID (unique constraint).
3. Persist the raw event and enqueue a processing job in one transaction, then return `2xx`
   immediately. Do not call slow dependencies in the request path.
4. Return `2xx` for well-formed events we do not handle, so providers do not retry forever; return
   `401` for bad signatures and `400` for malformed bodies.

### Flow

```mermaid
sequenceDiagram
    participant App as Domain module
    participant DB as Postgres (outbox + jobs)
    participant W as Webhook worker
    participant C as Subscriber endpoint
    App->>DB: COMMIT state + outbox event
    DB-->>W: fan-out: one delivery job per subscription
    W->>C: POST signed payload (timeout 10s)
    alt 2xx
        W->>DB: mark delivered, store attempt
    else 429/5xx/timeout
        W->>DB: store attempt, reschedule with backoff
    else other 4xx
        W->>DB: store attempt, mark failed
    end
```

### Receiver sketch

```go
func (h *WebhookHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))
	if err != nil {
		http.Error(w, "bad request", http.StatusBadRequest)
		return
	}
	if !h.verifier.Verify(r.Header, body) { // signature + timestamp window
		http.Error(w, "unauthorized", http.StatusUnauthorized)
		return
	}
	if err := h.inbox.Store(r.Context(), body); err != nil { // dedupe + enqueue job in one tx
		if errors.Is(err, ErrDuplicateEvent) {
			w.WriteHeader(http.StatusOK)
			return
		}
		http.Error(w, "internal error", http.StatusInternalServerError)
		return
	}
	w.WriteHeader(http.StatusAccepted)
}
```

## Consequences

### Positive

- Deliveries survive restarts and deploys; every attempt is auditable.
- Receivers and providers are protected against duplicates, replays and slow peers.
- Reuses the job queue instead of a bespoke dispatcher.

### Negative / Trade-offs

- Delivery latency includes queue polling.
- Storing attempts adds write volume; attempts are archived after a retention period.
- Subscribers must handle out-of-order and duplicate events.

## Alternatives Considered

- **In-process dispatcher with goroutines and an in-memory retry channel** (the original sketch) —
  loses deliveries and drops retries when the channel is full. Rejected.
- **Managed webhook service** — viable if volume or subscriber count grows significantly.
