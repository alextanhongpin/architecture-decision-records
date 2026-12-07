# ADR backend-033: Webhook Implementation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Implements [ADR architecture-006](../architecture/006-webhook.md) (architecture). Related: [ADR backend-029](029-background-job.md) and [ADR database-024](../database/024-postgres-job-queue.md) (delivery jobs), [ADR database-011](../database/011-idempotency.md) (receiver deduplication), [ADR backend-025](025-json-response.md) (management API envelope), [ADR backend-030](030-notification-system.md)

## Context

We send webhooks to customers and partners when events happen (order completed, payment failed),
and we receive webhooks from providers (payments, email delivery receipts). architecture-006
fixes the shape — durable delivery from the outbox/job queue, HMAC signatures over the raw body
plus a timestamp, at-least-once semantics with receiver deduplication. This ADR fixes the concrete
headers, payload, retry schedule, management API and code.

The original ADR delivered from fire-and-forget goroutines that used the request context (cancelled
as soon as the request ended) and retried with `time.Sleep` in memory, so deliveries were lost on
restart. Its backoff `initial * multiplier * (attempt-1)` was linear and zero on the first retry;
the event-type header was set to an empty string; the signature did not cover the timestamp, so
replays within the tolerance window could not be detected and the receiver accepted future
timestamps; the secret was hex-decoded with the error ignored and returned on every `GET`; delivery
status was set after the attempt had already been saved; there was no SSRF protection; and the
receiver's comment ("return 200 to prevent retries") contradicted its code (500). Header names
also differed from the architecture ADR (`X-Webhook-Signature-256` vs `X-Webhook-Signature`). We
now follow the Standard Webhooks header scheme, as architecture-006 does.

## Decision

### Outbound delivery

1. **Durable.** When an event occurs, the producing transaction writes one `webhook_deliveries` row
   per matching active endpoint and enqueues a `deliver_webhook` job (queue `webhooks`) in the same
   transaction (backend-029). No goroutines, no in-memory retries.
2. **Payload** (JSON, `camelCase`, not the API response envelope):

   ```json
   {
     "id": "evt_01JE6Z5K2W9X",
     "type": "order.completed",
     "apiVersion": "2026-12-01",
     "createdAt": "2026-12-06T10:30:00Z",
     "data": { "orderId": "ord_123", "total": 4200, "currency": "EUR" }
   }
   ```

   Event types are `<resource>.<past-tense verb>`. Payloads include identifiers and the changed
   state needed by most consumers; consumers fetch more through the API.
3. **Headers** (Standard Webhooks; architecture-006 defers to this list):

   | Header | Value |
   |---|---|
   | `Content-Type` | `application/json` |
   | `User-Agent` | `<Company>-Webhooks/1.0` |
   | `Webhook-Id` | Event ID, identical on every retry (dedupe key for receivers) |
   | `Webhook-Timestamp` | Unix seconds when this attempt was signed |
   | `Webhook-Signature` | `v1,<base64 HMAC-SHA256(secret, "<id>.<timestamp>.<raw body>")>`; during secret rotation two space-separated signatures, one per active secret |
   | `X-Request-ID` | Request ID of the delivery attempt (backend-002) |

   The event type is in the body (`type`), not in a header.

4. **Success** is any `2xx` within **10 seconds** (connect + response). Redirects are not followed.
   Response bodies are read up to 4 KiB for the delivery log, then discarded.
5. **Retries** for network errors, timeouts, `408`, `429` (honoring `Retry-After`) and `5xx`, with
   the exponential backoff and jitter of database-024, `max_attempts = 12` (about 8 hours). Other
   `4xx` are permanent failures. Exhausted deliveries stay as `failed` rows and can be replayed
   from the dashboard or API.
6. **Endpoint health.** After every delivery to an endpoint has failed for 3 consecutive days the
   endpoint is disabled and the owner notified (backend-030). Re-enabling replays nothing
   automatically; the owner may replay failed deliveries.
7. **Security.**
   - HTTPS endpoints only. Destinations are resolved and rejected if they point to private,
     loopback, link-local or metadata addresses (SSRF), checked at dial time to defeat DNS
     rebinding; delivery runs through an egress proxy in production.
   - Secrets are 32 random bytes, prefixed `whsec_`, stored encrypted, returned **only** at creation
     and rotation. Rotation keeps the old secret valid for 24 hours (two signatures sent).
   - Custom headers configured by customers cannot override the headers above.
8. **Ordering is not guaranteed.** Consumers use `createdAt` and resource versions; the docs say so.

### Inbound webhooks (receiving)

1. Read the raw body (limit 1 MiB), verify `Webhook-Timestamp` is within **±5 minutes**, then
   verify the signature with `hmac.Equal` against every active secret — before parsing JSON.
   Providers with their own scheme (for example Stripe) use their documented verification.
2. Deduplicate on the event ID (`Webhook-Id` or the provider's ID) with a unique constraint;
   duplicates return `200` immediately (database-011 semantics).
3. Persist the event and enqueue processing in one transaction, then return `200`. Business
   processing happens in a job, never in the HTTP handler.
4. Responses: `401` for bad or missing signature, `400` for stale timestamp or malformed body,
   `200` for accepted or duplicate, `5xx` only when we could not persist (so the sender retries).

### Signing and verification

```go
package webhook

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/base64"
	"errors"
	"strconv"
	"strings"
	"time"
)

const tolerance = 5 * time.Minute

var (
	ErrStaleTimestamp = errors.New("webhook: timestamp outside tolerance")
	ErrBadSignature   = errors.New("webhook: invalid signature")
)

// sign computes v1,<base64(HMAC-SHA256(secret, id.timestamp.body))>.
func sign(secret []byte, id string, ts int64, body []byte) string {
	mac := hmac.New(sha256.New, secret)
	mac.Write([]byte(id + "." + strconv.FormatInt(ts, 10) + "."))
	mac.Write(body)
	return "v1," + base64.StdEncoding.EncodeToString(mac.Sum(nil))
}

// SignatureHeader returns the Webhook-Signature value for all active secrets (max two).
func SignatureHeader(secrets [][]byte, id string, ts int64, body []byte) string {
	sigs := make([]string, len(secrets))
	for i, s := range secrets {
		sigs[i] = sign(s, id, ts, body)
	}
	return strings.Join(sigs, " ")
}

func Verify(secrets [][]byte, id, tsHeader, sigHeader string, body []byte, now time.Time) error {
	ts, err := strconv.ParseInt(tsHeader, 10, 64)
	if err != nil {
		return ErrStaleTimestamp
	}
	if d := now.Sub(time.Unix(ts, 0)); d > tolerance || d < -tolerance {
		return ErrStaleTimestamp
	}
	for _, got := range strings.Fields(sigHeader) {
		for _, s := range secrets {
			if hmac.Equal([]byte(got), []byte(sign(s, id, ts, body))) {
				return nil
			}
		}
	}
	return ErrBadSignature
}
```

### Delivery job

```go
func (d *Deliverer) Handle(ctx context.Context, p DeliverPayload, job jobs.Job) error {
	del, err := d.repo.Delivery(ctx, p.DeliveryID)
	if err != nil {
		return fmt.Errorf("load delivery: %w", err)
	}
	if !del.Endpoint.Active {
		return d.repo.MarkSkipped(ctx, del.ID, "endpoint disabled")
	}

	ts := time.Now().Unix()
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, del.Endpoint.URL, bytes.NewReader(del.Body))
	if err != nil {
		return fmt.Errorf("build request: %v: %w", err, jobs.ErrPermanent)
	}
	for k, v := range del.Endpoint.CustomHeaders {
		req.Header.Set(k, v) // set first so standard headers below win
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Webhook-Id", del.EventID)
	req.Header.Set("Webhook-Timestamp", strconv.FormatInt(ts, 10))
	req.Header.Set("Webhook-Signature", webhook.SignatureHeader(del.Endpoint.Secrets, del.EventID, ts, del.Body))

	start := time.Now()
	resp, err := d.client.Do(req) // 10s timeout, no redirects, SSRF-safe dialer
	attempt := Attempt{DeliveryID: del.ID, Number: job.Attempts, Duration: time.Since(start)}
	if err != nil {
		attempt.Error = err.Error()
		d.repo.SaveAttempt(ctx, attempt)
		return fmt.Errorf("deliver %s: %w", del.ID, err) // retried
	}
	defer resp.Body.Close()
	snippet, _ := io.ReadAll(io.LimitReader(resp.Body, 4<<10))
	attempt.Status, attempt.ResponseSnippet = resp.StatusCode, string(snippet)
	d.repo.SaveAttempt(ctx, attempt)

	switch code := resp.StatusCode; {
	case code >= 200 && code < 300:
		return d.repo.MarkDelivered(ctx, del.ID)
	case code == 408 || code == 429 || code >= 500:
		return fmt.Errorf("deliver %s: status %d", del.ID, code) // retried with backoff
	default:
		d.repo.MarkFailed(ctx, del.ID, code)
		return fmt.Errorf("deliver %s: status %d: %w", del.ID, code, jobs.ErrPermanent)
	}
}
```

`Retry-After` on `429`/`503` is honored by returning a retry error that carries the delay; the
worker uses `max(backoff, Retry-After)`.

### Management API

Routes under `/api/v1/webhook-endpoints` (backend-032), responses in the backend-025 envelope:

| Method and path | Purpose |
|---|---|
| `POST /webhook-endpoints` | Create (`url`, `events[]`); response includes `secret` once |
| `GET /webhook-endpoints`, `GET /webhook-endpoints/{id}` | List / read (never includes the secret) |
| `PATCH /webhook-endpoints/{id}` | Update `url`, `events`, `active` |
| `DELETE /webhook-endpoints/{id}` | Delete |
| `POST /webhook-endpoints/{id}/rotate-secret` | New secret, old valid 24 h |
| `POST /webhook-endpoints/{id}/test` | Send a `webhook.test` event |
| `GET /webhook-endpoints/{id}/deliveries` | Delivery log (cursor pagination) |
| `POST /webhook-deliveries/{id}/replay` | Re-enqueue a failed delivery |

URLs are validated on create/update (HTTPS, public address) and again at delivery time.

### Monitoring

- `webhook_deliveries_total{outcome}` (`delivered`, `retried`, `failed`), delivery latency
  histogram, oldest pending job in the `webhooks` queue (database-024).
- Per-endpoint failure streaks drive the auto-disable rule; we alert only on global failure ratio,
  not on individual customer endpoints.

## Consequences

### Positive

- Deliveries survive restarts and deploys; retries are bounded and observable.
- Timestamped signatures make replay attacks detectable; rotation needs no downtime.
- Receivers are fast and idempotent, so provider retries are harmless.

### Negative / Trade-offs

- At-least-once delivery means consumers must deduplicate; documented with examples.
- Delivery rows and attempt logs need retention (30 days) and cleanup.
- SSRF protection requires an egress proxy and careful dialer configuration.

## Alternatives Considered

- **In-process goroutines with sleeps** (original) — lose deliveries on restart. Rejected.
- **Signature over the body only** — cannot reject replays. Rejected.
- **Managed webhook services (e.g. Svix)** — good option if volume or customer count grows; the
  header scheme above follows the Standard Webhooks spec, which eases a future move.
- **Asymmetric signatures (Ed25519)** — receivers need no shared secret; more complex for
  consumers. Revisit if partners ask for it.

## References

- [Standard Webhooks specification](https://www.standardwebhooks.com/)
- [OWASP — Server-Side Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
