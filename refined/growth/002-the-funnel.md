# ADR growth-002: Growth Funnel Analysis

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-001](001-defining-value.md), [ADR growth-003](003-segment-users.md), [ADR growth-010](010-metrics-measurement.md) (metric definitions), [ADR backend-002](../backend/002-correlation-id.md) (request ID)

## Context

A funnel models the ordered steps a user takes towards value (visit → signup →
activation → retention → revenue). Measuring every step shows where users drop off and
lets us prioritize fixes by data instead of opinion. Before this ADR, teams computed
"conversion" differently (events versus users, with and without time windows), tracked
steps with inconsistent event names, and could not compare funnels across products.

## Decision

We define every product funnel as an ordered list of **steps backed by tracked events**,
measure it in **distinct users within a conversion window**, and analyze it by cohort and
segment. Metric definitions (conversion rate, activation, retention) come from
[ADR growth-010](010-metrics-measurement.md); this ADR defines how funnels are modelled,
tracked and queried.

### Rules

- A funnel **MUST** be declared in the metric catalog: name, ordered steps (each mapped to
  one event name), conversion window per step (default **7 days**), and owner.
- Conversion is computed on **distinct users**, never on raw event counts.
  `step conversion = users completing step N+1 within the window after step N / users
  reaching step N`. `drop-off = 1 − step conversion`. Overall funnel conversion is
  `users completing the last step / users entering the first step`.
- Funnels are **strict-order** by default (a user counts at step N+1 only if they reached
  step N first); a relaxed-order funnel must be labelled as such.
- Every funnel **MUST** be analyzable by cohort (signup week, acquisition channel) and by
  the segments in [ADR growth-003](003-segment-users.md).
- Events carry `user_id` (or a stable anonymous ID before signup, merged on signup),
  `session_id`, `event_name`, `occurred_at` (UTC) and the `request_id` of the
  originating request when one exists ([ADR backend-002](../backend/002-correlation-id.md)).
- Event names are `snake_case` verbs in past tense (`signup_completed`,
  `checkout_started`). Event properties are `snake_case` because they map 1:1 to warehouse
  columns; REST APIs that expose them use `camelCase` per
  [ADR backend-001](../backend/001-use-camel-case-for-rest-response.md).
- Tracking **MUST NOT** collect PII beyond the user ID and must honour consent (GDPR/CCPA).
- Alerts fire on step conversion falling below a per-step threshold for a full day, not on
  5-minute fluctuations.

### Reference funnels

| Product type | Steps |
|---|---|
| SaaS | landing visit → signup → **activation** → core-feature adoption → retained (week 4) → upgrade |
| E-commerce | visit → product view → add to cart → checkout started → purchase → repeat purchase |
| Content | visit → signup → first session → regular use (weekly active) → subscription |

Bold steps use the canonical definitions in [ADR growth-010](010-metrics-measurement.md).

### Event model and tracking

```go
package funnel

import (
	"context"
	"errors"
	"fmt"
	"time"
)

type Event struct {
	UserID     string         `json:"user_id"`
	SessionID  string         `json:"session_id"`
	Name       string         `json:"event_name"`
	OccurredAt time.Time      `json:"occurred_at"`
	RequestID  string         `json:"request_id,omitempty"`
	Properties map[string]any `json:"properties,omitempty"`
}

var ErrInvalidEvent = errors.New("invalid funnel event")

type Store interface {
	Append(ctx context.Context, e Event) error
}

type Tracker struct{ store Store }

func (t *Tracker) Track(ctx context.Context, e Event) error {
	if e.UserID == "" || e.Name == "" {
		return fmt.Errorf("%w: user_id and event_name are required", ErrInvalidEvent)
	}
	if e.OccurredAt.IsZero() {
		e.OccurredAt = time.Now().UTC()
	}
	if e.RequestID == "" {
		e.RequestID = RequestIDFrom(ctx) // set by the X-Request-ID middleware
	}
	if err := t.store.Append(ctx, e); err != nil {
		return fmt.Errorf("append funnel event %s: %w", e.Name, err)
	}
	return nil
}
```

Events are written asynchronously (buffered, batched, retried) to the event pipeline
(e.g. Pub/Sub → BigQuery). Client-side tracking uses the same schema and event names.

### Funnel query (strict order, distinct users, 7-day window)

```sql
-- BigQuery: signup -> activation -> first purchase, cohorts by signup date
WITH s1 AS (
  SELECT user_id, MIN(occurred_at) AS t1
  FROM events WHERE event_name = 'signup_completed'
    AND occurred_at >= TIMESTAMP '2026-11-01' AND occurred_at < TIMESTAMP '2026-12-01'
  GROUP BY user_id
),
s2 AS (
  SELECT s1.user_id, MIN(e.occurred_at) AS t2
  FROM s1 JOIN events e ON e.user_id = s1.user_id
  WHERE e.event_name = 'activation_completed'
    AND e.occurred_at BETWEEN s1.t1 AND TIMESTAMP_ADD(s1.t1, INTERVAL 7 DAY)
  GROUP BY s1.user_id
),
s3 AS (
  SELECT s2.user_id
  FROM s2 JOIN events e ON e.user_id = s2.user_id
  WHERE e.event_name = 'purchase_completed'
    AND e.occurred_at BETWEEN s2.t2 AND TIMESTAMP_ADD(s2.t2, INTERVAL 7 DAY)
  GROUP BY s2.user_id
)
SELECT
  (SELECT COUNT(*) FROM s1) AS signed_up,
  (SELECT COUNT(*) FROM s2) AS activated,
  (SELECT COUNT(*) FROM s3) AS purchased,
  SAFE_DIVIDE((SELECT COUNT(*) FROM s2), (SELECT COUNT(*) FROM s1)) AS signup_to_activation,
  SAFE_DIVIDE((SELECT COUNT(*) FROM s3), (SELECT COUNT(*) FROM s2)) AS activation_to_purchase;
```

Only cohorts whose window has fully elapsed are reported; partial cohorts are shown
greyed out.

### Monitoring

Daily jobs compute step conversion per funnel and emit them as metrics
(`funnel_step_conversion_ratio{funnel, step}`). Alerts compare the last full day against
the trailing 28-day baseline. A drop is a prompt to investigate (tracking bug, release,
traffic mix change), not evidence of causation; causal claims require an experiment
([ADR growth-009](009-ab-testing-framework.md)).

## Consequences

### Positive

- Comparable, user-based conversion numbers across products and teams.
- Bottlenecks are visible per step, cohort and segment, which feeds prioritization
  ([ADR growth-001](001-defining-value.md)).
- Request IDs let us join analytics events to logs and traces when debugging drops.

### Negative / Trade-offs

- Requires disciplined event naming and a maintained catalog.
- Conversion windows delay reporting for recent cohorts.
- Tracking adds client and pipeline cost; sampling is not allowed for funnel events,
  because it breaks per-user ordering.

## Alternatives Considered

- **Event-count conversion:** cheaper but double-counts repeat actions; rejected.
- **Unbounded windows:** inflate conversion for old cohorts and make cohorts incomparable.
- **Vendor analytics only:** acceptable as a UI, but the warehouse remains the source of
  truth so funnels can be joined with billing and experiment data.
