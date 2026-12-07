# ADR architecture-017: Error Rate Calculation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-026](../backend/026-red-monitoring.md) (RED metrics, owner for monitoring), [ADR backend-008](../backend/008-use-circuit-breaker.md) (circuit breakers), [ADR backend-004](../backend/004-use-rate-limiting.md)

## Context

We need error rates in two different places:

1. **Monitoring and alerting** — "what fraction of requests to service X failed in the last 5
   minutes?" across all instances.
2. **In-process decisions** — a component that must react immediately to the health of a dependency
   without a round trip to the metrics system (adaptive concurrency/load shedding, choosing between
   providers, client-side health scoring).

Fixed or sliding windows that store every event are memory-hungry and fiddly; the original draft
also hand-rolled alerting, a circuit breaker and an adaptive rate limiter on top of a decay
calculator whose decay was capped at `e^-1` (old data never fully expired) and whose success and
failure counters decayed on different clocks.

## Decision

1. **Monitoring error rates are computed from RED counters in PromQL**, never in application code
   ([ADR backend-026](../backend/026-red-monitoring.md)). The service error ratio is
   `rate(http_requests_total{status_code=~"5.."}[5m]) / rate(http_requests_total[5m])`; 4xx are
   tracked separately and do not page. Alerting thresholds and routing live in Prometheus rules
   (default: ratio > 5% for 5 minutes), not in in-process `log.Printf("ALERT")`.
2. **Circuit breaking uses the standard library from
   [ADR backend-008](../backend/008-use-circuit-breaker.md)** (`sony/gobreaker/v2` with its
   consecutive/ratio trip conditions). We do not hand-roll breakers on top of this calculator.
3. **In-process error rates use an exponentially weighted (decaying) counter** with a single
   update timestamp for both successes and failures, an uncapped decay `e^(-Δt/τ)`, and a
   **minimum volume** before the rate is trusted. Memory is O(1) per tracked key.
4. **Sliding windows**, when exact counts are required, use fixed-size ring buckets (e.g. 10 × 1 s),
   not a slice of every event.
5. **What counts as an error** follows backend-008/backend-026: server-side failures (5xx, timeouts,
   connection errors, 429 from dependencies). Client errors and caller cancellations are not errors.
6. In-process rates MAY be exported as Prometheus gauges for debugging, but alerts are always based
   on the counters in rule 1.

### Decaying error rate

```go
// DecayingRate tracks an exponentially weighted error rate.
// tau is the time constant: an observation's weight drops to 1/e after tau.
type DecayingRate struct {
	mu        sync.Mutex
	tau       time.Duration
	minVolume float64
	success   float64
	failure   float64
	last      time.Time
	now       func() time.Time
}

func NewDecayingRate(tau time.Duration, minVolume float64) *DecayingRate {
	return &DecayingRate{tau: tau, minVolume: minVolume, now: time.Now, last: time.Now()}
}

// decay must be called with mu held; both counters share one clock.
func (r *DecayingRate) decay() {
	now := r.now()
	if elapsed := now.Sub(r.last); elapsed > 0 {
		f := math.Exp(-float64(elapsed) / float64(r.tau))
		r.success *= f
		r.failure *= f
		r.last = now
	}
}

func (r *DecayingRate) Record(err error) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.decay()
	if err != nil {
		r.failure++
	} else {
		r.success++
	}
}

// Rate returns the error rate and whether enough traffic was seen to trust it.
func (r *DecayingRate) Rate() (float64, bool) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.decay()
	total := r.success + r.failure
	if total < r.minVolume {
		return 0, false
	}
	return r.failure / total, true
}
```

Typical settings: `tau = 10s` for fast reactions (load shedding), `tau = 60s` for provider selection;
`minVolume = 20`.

### Example use: provider selection

```go
func (s *Sender) pick() Provider {
	if rate, ok := s.primaryHealth.Rate(); ok && rate > 0.5 {
		return s.secondary
	}
	return s.primary
}
```

## Consequences

### Positive

- One source of truth for monitoring (Prometheus), aggregated across instances.
- Constant memory for in-process rates; old data fully decays.
- Minimum volume avoids reacting to one failure out of two requests.

### Negative / Trade-offs

- Decayed rates are approximations and depend on the choice of `tau`.
- In-process rates are per instance and differ between replicas.
- Sensitive to clock jumps (mitigated: we only decay on positive elapsed time; Go's monotonic clock
  is used by `time.Since`/`Sub`).

## Alternatives Considered

- **Sliding window of all events** — exact but O(n) memory and CPU; replaced by ring buckets when
  exactness matters.
- **Computing alerts in application code** — duplicates Prometheus, no cross-instance view, no
  silencing/routing. Rejected.
- **Hand-rolled circuit breaker** — superseded by backend-008.
- **Adaptive rate limiter driven by error rate** — not adopted; rate limiting is per client and
  defined in backend-004, load protection uses circuit breakers and load shedding.
