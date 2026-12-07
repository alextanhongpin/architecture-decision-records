# ADR test-010: Provider Test Payloads for Third-Party Integrations

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-001](001-use-test-snapshot.md), [ADR test-006](006-test-redis.md)

## Context

Integrations with third parties such as payment providers have many outcomes (success,
declined, insufficient funds, fraud checks, 3-D Secure) that are hard to trigger with made-up
data. Providers publish official test payloads for this purpose, for example Stripe's test card
numbers, each of which deterministically produces a specific outcome in test mode.

## Decision

Integration tests for third-party providers use the **provider's official test payloads**
against the provider's sandbox/test mode, kept in one shared fixtures file per provider.

- Each fixture is named after the outcome it triggers, e.g.
  `stripe.CardVisaSuccess = "4242424242424242"`,
  `stripe.CardDeclined = "4000000000000002"`.
- Every outcome our code handles has at least one test using the corresponding payload.
- Sandbox tests run in a separate CI job (they need network access and test API keys from the
  secret store); fast unit tests use recorded responses or snapshots ([ADR test-001](001-use-test-snapshot.md)).
- Test payloads and test-mode keys are never used in production configuration.

## Consequences

### Positive

- Realistic coverage of provider behavior, including rare failure modes.
- Fixtures document which outcomes we handle.

### Negative / Trade-offs

- Sandbox tests depend on provider availability and can be slow or flaky; they do not gate
  every commit.

## References

- https://synder.com/blog/stripe-test-cards/
