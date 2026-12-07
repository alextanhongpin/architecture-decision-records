# ADR golang-051: Dry Run Support

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-095 (rate limit)](095-rate-limit.md), [ADR golang-038](038-use-strict-layering.md)

## Context

A dry run executes an operation's logic without changing state, so users can see what *would* happen.
Tools like Terraform (`plan`) and `kubectl --dry-run` made this familiar. It is equally useful in our
own code:

- CLIs and admin tools: preview a migration, backfill or bulk update before applying it;
- domain-heavy APIs: validate a form or quote a price and show all errors without creating anything;
- packages: a rate limiter's `Allow` both checks and consumes budget, but sometimes we only want to
  know whether a call *would* be allowed (and when) without consuming anything.

During a dry run the system should run all validation, log the steps it would execute, return the
expected result, and report the events it would emit – but perform no writes and no external side
effects.

## Decision

We support dry run consistently in CLIs, APIs and packages, using one convention per surface.

Rules:

1. **CLI:** destructive or bulk commands MUST accept `--dry-run`. Long-running or irreversible
   commands SHOULD default to dry run and require `--apply` (or `--yes`) to execute.
2. **HTTP API:** endpoints that support it accept the query parameter `dryRun=true`. The response has
   the normal envelope and status the real call would return (e.g. `200` instead of `201`), with
   `meta.dryRun: true`, and the events that would be published in `meta.events`.
3. **Packages:** stateful primitives expose a separate, side-effect-free method instead of a boolean
   flag, e.g. a rate limiter offers `Check`/`Peek` (returns allowed, remaining and retry-after
   without consuming) next to `Allow` ([ADR golang-095 (rate limit)](095-rate-limit.md)).
4. **Implementation:** the application service runs the full flow, but writes go to a unit of work
   that is rolled back (database) and publishers/external gateways are replaced by recorders that
   collect what would have been sent. Dry run MUST NOT be implemented as scattered
   `if dryRun { ... }` checks in domain code.
5. External calls with side effects (payments, emails) MUST NOT be made in dry run, even to "validate"
   them; use the provider's validation endpoint only if it is explicitly side-effect free.
6. Dry run results are best-effort predictions: concurrent changes can make the real execution differ.
   Documentation and output MUST say so.

```go
// The use case is unaware of dry run; the wiring swaps side-effecting ports.
func (h *Handler) placeOrder(w http.ResponseWriter, r *http.Request) {
    dryRun := r.URL.Query().Get("dryRun") == "true"
    uc := h.useCase
    if dryRun {
        uc = h.useCase.WithPorts(rollbackUoW(h.db), &recordingPublisher{})
    }
    // ... execute, respond with meta.dryRun = dryRun
}
```

## Consequences

### Positive

- Safer operations: users see the impact before applying it.
- Better UX for forms: all validation errors at once, without creating partial records.
- One mechanism, reused across CLI, API and packages.

### Negative / Trade-offs

- Every supporting operation needs swappable side-effecting ports and tests for both modes.
- Rolled-back transactions still take locks and load the database.
- Predictions can differ from real outcomes under concurrency.
