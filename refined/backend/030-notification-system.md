# ADR backend-030: Notification System

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-029](029-background-job.md) (jobs), [ADR database-024](../database/024-postgres-job-queue.md) (queue), [ADR backend-033](033-webhook-design.md) (webhooks), [ADR backend-035](035-redis-naming.md) (Redis keys), [ADR backend-004](004-use-rate-limiting.md) (rate limiting), [ADR database-016](../database/016-user-preferences.md) (user preferences storage)

## Context

Products send email, SMS, mobile push and in-app notifications. Building this per feature leads
to duplicated provider code, ignored user preferences, spam during incidents, lost messages when a
provider is down, and no record of what was sent. Compliance (CAN-SPAM, GDPR, TCPA) requires
honoring opt-outs and keeping an audit trail.

The original ADR had the right components but several defects: the notification row was saved and
the job enqueued in separate steps (a crash between them loses or orphans messages), preference and
frequency checks ran only at request time (a message scheduled for later ignored a later opt-out),
quiet hours dropped messages instead of deferring them, password-reset and other transactional
messages could be blocked by marketing frequency caps, per-user `maxPerHour` settings were
ignored by a hard-coded Redis limiter whose keys broke our naming convention, SMS and push were
rendered with `html/template` (HTML-escaping plain text), writes to a nil `Metadata` map would
panic, webhooks were modeled as a notification channel, and JSON tags were `snake_case`.

## Decision

A single notification module (one service, or one package in a modular monolith) owns sending. Other
code calls `Notify` with a typed request; delivery happens asynchronously through the job queue.

### Model

- **Category** decides policy:
  - `transactional` (password reset, login code, receipt): bypasses marketing preferences, quiet
    hours and frequency caps; still subject to abuse rate limits and hard opt-outs required by law
    (for example SMS STOP).
  - `product` (activity updates, reminders): honors preferences, quiet hours (deferred) and caps.
  - `marketing` (promotions): requires explicit opt-in; honors everything; may be digested.
- **Channels:** `email`, `sms`, `push`, `inApp`. Webhooks are not a notification channel; they are
  delivered by backend-033.
- **Templates** are versioned in the repository, one per notification type and channel; email uses
  `html/template` (with a text alternative), SMS/push/in-app use `text/template`. Required variables
  are declared and checked at render time (`missingkey=error`).

### Rules

1. **Transactional outbox.** `Notify` inserts the `notifications` row(s) and enqueues one
   `send_notification` job per recipient/channel **in the caller's transaction** (backend-029).
   `ExternalID = notification ID` dedupes enqueues; callers pass a `dedupeKey` (for example
   `order-shipped:<orderId>`) stored with a unique index to make `Notify` itself idempotent.
2. **Policy at send time.** Preferences, opt-outs, quiet hours and caps are evaluated when the job
   runs, not only when it is created, so late opt-outs are honored. A check MAY also run at request
   time to give early feedback.
3. **Quiet hours defer, never drop.** A blocked `product`/`marketing` message is rescheduled to the
   end of the user's quiet window (in the user's time zone).
4. **Frequency caps** use the per-user settings (defaults: 10/hour, 50/day per channel for
   non-transactional categories), stored in Redis with keys
   `<env>:notifications:ratelimit:user-<id>-<channel>` (backend-035) and implemented with the
   shared limiter of backend-004. Capped messages are dropped (`status = 'suppressed'`) or added to
   a digest, as configured per type.
5. **Provider calls are idempotent and bounded**: per-call timeout, the notification ID as the
   provider idempotency key where supported, circuit breaker per provider, retries via the job
   queue. Permanent provider errors (invalid number, hard bounce) mark the address as undeliverable.
6. **Status lifecycle:** `pending → sent → delivered | failed | suppressed`. Provider delivery
   callbacks (bounces, delivery receipts) are received as inbound webhooks (backend-033) and update
   the row.
7. **Privacy.** Rendered content containing secrets (codes, links with tokens) is not stored; only
   template ID, version and variables minus secrets. Logs never include message bodies or full
   addresses.
8. **Unsubscribe** links (email) and STOP handling (SMS) are mandatory for non-transactional
   categories and update preferences immediately.

### Core types

```go
package notify

type Category string

const (
	Transactional Category = "transactional"
	Product       Category = "product"
	Marketing     Category = "marketing"
)

type Channel string

const (
	Email Channel = "email"
	SMS   Channel = "sms"
	Push  Channel = "push"
	InApp Channel = "inApp"
)

type Request struct {
	UserID    string
	Type      string // e.g. "order_shipped"; selects templates and category
	Channels  []Channel
	Data      map[string]any
	DedupeKey string
	SendAt    time.Time // zero = now
}

type Provider interface {
	Send(ctx context.Context, msg Message) (providerMessageID string, err error)
}

var ErrPermanent = errors.New("notify: permanent delivery failure")
```

### Enqueue (inside the caller's transaction)

```go
func (s *Service) Notify(ctx context.Context, tx *sql.Tx, req Request) error {
	def, ok := s.registry.Type(req.Type)
	if !ok {
		return fmt.Errorf("unknown notification type %q", req.Type)
	}
	for _, ch := range req.Channels {
		id, err := s.repo.Insert(ctx, tx, Notification{
			UserID: req.UserID, Type: req.Type, Category: def.Category, Channel: ch,
			Data: req.Data, DedupeKey: req.DedupeKey + ":" + string(ch), Status: StatusPending,
		})
		if errors.Is(err, ErrDuplicate) {
			continue // already requested
		}
		if err != nil {
			return fmt.Errorf("insert notification: %w", err)
		}
		if _, err := jobs.Enqueue(ctx, tx, "send_notification", SendPayload{NotificationID: id},
			jobs.Options{Queue: "notifications", ExternalID: id, RunAt: req.SendAt}); err != nil {
			return fmt.Errorf("enqueue notification %s: %w", id, err)
		}
	}
	return nil
}
```

### Send (job handler)

```go
func (s *Service) Send(ctx context.Context, p SendPayload, job jobs.Job) error {
	n, err := s.repo.Get(ctx, p.NotificationID)
	if err != nil {
		return fmt.Errorf("load notification: %w", err)
	}
	if n.Status != StatusPending {
		return nil // already handled by a previous attempt
	}

	decision, err := s.policy.Evaluate(ctx, n, time.Now()) // prefs, opt-outs, quiet hours, caps
	if err != nil {
		return fmt.Errorf("evaluate policy: %w", err)
	}
	switch decision.Action {
	case Suppress:
		return s.repo.SetStatus(ctx, n.ID, StatusSuppressed, decision.Reason)
	case Defer:
		_, err := jobs.Enqueue(ctx, s.db, "send_notification", p,
			jobs.Options{Queue: "notifications", RunAt: decision.Until})
		return err
	}

	msg, err := s.templates.Render(n.Type, n.Channel, n.Data)
	if err != nil {
		return fmt.Errorf("render %s/%s: %v: %w", n.Type, n.Channel, err, jobs.ErrPermanent)
	}
	msg.To, msg.IdempotencyKey = decision.Address, n.ID

	providerID, err := s.providers[n.Channel].Send(ctx, msg)
	switch {
	case errors.Is(err, ErrPermanent):
		_ = s.repo.SetStatus(ctx, n.ID, StatusFailed, err.Error())
		return fmt.Errorf("send %s: %w", n.ID, jobs.ErrPermanent)
	case err != nil:
		return fmt.Errorf("send %s: %w", n.ID, err) // retried by the queue
	}
	return s.repo.MarkSent(ctx, n.ID, providerID)
}
```

Deferring re-enqueues without `ExternalID` because the current job (holding that ID) is still
active; the current job then completes.

### Schema (essentials)

```sql
CREATE TABLE notifications (
    id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             uuid NOT NULL,
    type                text NOT NULL,
    category            text NOT NULL CHECK (category IN ('transactional', 'product', 'marketing')),
    channel             text NOT NULL CHECK (channel IN ('email', 'sms', 'push', 'inApp')),
    data                jsonb NOT NULL DEFAULT '{}',
    dedupe_key          text,
    status              text NOT NULL DEFAULT 'pending'
                        CHECK (status IN ('pending', 'sent', 'delivered', 'failed', 'suppressed')),
    status_reason       text,
    provider_message_id text,
    created_at          timestamptz NOT NULL DEFAULT now(),
    sent_at             timestamptz
);
CREATE UNIQUE INDEX uq_notifications_dedupe ON notifications (dedupe_key) WHERE dedupe_key IS NOT NULL;
CREATE INDEX idx_notifications_user ON notifications (user_id, created_at DESC);
```

### Monitoring

- `notifications_total{channel,category,status}` and provider latency histograms (RED, backend-026).
- Alerts: failure ratio per provider > 5% for 10 min; oldest pending job in `notifications` queue
  above SLO (database-024); bounce/complaint rate above provider thresholds.

## Consequences

### Positive

- No lost or duplicated notifications across crashes, thanks to the outbox and dedupe keys.
- User preferences and legal opt-outs are always enforced at the moment of sending.
- Critical messages are never blocked by marketing caps.
- Providers can be swapped behind one interface.

### Negative / Trade-offs

- Asynchronous delivery adds seconds of latency; login codes need a dedicated, small queue with
  enough workers.
- Policy evaluation adds reads (preferences, Redis caps) per send.
- Template versioning and per-channel variants are ongoing work.

## Alternatives Considered

- **Third-party notification platform** — faster start, but preferences and audit data live
  outside our database and costs scale per message. Kept as an option behind the `Provider`
  interface.
- **Synchronous sending in request handlers** — couples user latency to providers and loses
  messages on failure. Rejected.
- **Checking preferences only at request time** (original) — misses later opt-outs. Rejected.
