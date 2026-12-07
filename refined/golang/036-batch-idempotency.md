# ADR golang-036: Batch Idempotency

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-011](../database/011-idempotency.md), [ADR golang-020](020-idempotency.md), [ADR golang-009](009-use-distributed-lock.md), [ADR golang-016](016-saga.md), [ADR database-024](../database/024-postgres-job-queue.md)

## Context

Request-level idempotency ([ADR database-011](../database/011-idempotency.md)) guarantees that one
request executes once. Batch operations are harder: a single request fans out into many sub-operations
that each must happen **at most once**, even across retries, crashes and concurrent duplicates.

Example: we sell phone top-ups in bulk. The customer pays once for 10 top-ups, but the provider has no
batch API, so we make 10 individual paid calls. Things that can go wrong:

- one top-up fails permanently (partial refund needed);
- the provider returns intermittent errors and we retry;
- a retry happens after the provider's deadline, when the request is no longer valid;
- worst of all, the batch (or one item) runs twice and the customer is charged twice.

Possible outcomes of a batch are: all items succeeded (possibly after retries), some items failed
permanently, or all items failed. Which outcomes are acceptable is a business requirement: an
*atomic* batch must end as all-succeeded or all-compensated; a *best-effort* batch may end partially
completed.

## Decision

Track idempotency at **two levels**: the batch as a whole, and every item inside it. Persist both as a
workflow state in Postgres so that any worker can resume the batch after a crash.

Rules:

1. The batch MUST have a deterministic key. For client-initiated batches, use the
   `Idempotency-Key` header semantics from [ADR database-011](../database/011-idempotency.md)
   (request hash stored, 24h retention, same key with a different payload → `422`).
2. Each item MUST have its own deterministic key derived from the batch key and a stable item
   identity (e.g. `<batchKey>:<index>` or `<batchKey>:<phoneNumber>`), and that key MUST be sent to
   the provider as its idempotency key when the provider supports one.
3. Batch and item state MUST be persisted before any side effect:

   ```sql
   CREATE TABLE batch (
       key         text PRIMARY KEY,
       status      text NOT NULL,        -- pending | running | completed | partially_failed | failed
       created_at  timestamptz NOT NULL DEFAULT now(),
       expires_at  timestamptz NOT NULL  -- business deadline after which items must not run
   );

   CREATE TABLE batch_item (
       batch_key   text NOT NULL REFERENCES batch(key),
       item_key    text NOT NULL,
       status      text NOT NULL,        -- pending | succeeded | failed_retryable | failed | compensated
       attempts    int  NOT NULL DEFAULT 0,
       response    jsonb,
       PRIMARY KEY (batch_key, item_key)
   );
   ```

4. Processing lifecycle:
   1. Generate the batch key and insert the batch and all items as `pending` in one transaction.
   2. Acquire exclusive ownership of the batch so only one worker processes it, either with a lease
      lock ([ADR golang-009](009-use-distributed-lock.md)) or by claiming it from the job queue with
      `FOR UPDATE SKIP LOCKED` ([ADR database-024](../database/024-postgres-job-queue.md)).
   3. Execute items one by one (or with bounded concurrency), skipping items already in a terminal
      state.
   4. After each item, record its outcome and response in the same step that marks it done.
   5. When every item is terminal, mark the batch `completed`, `partially_failed` or `failed`.
5. Items MUST NOT be executed after the batch's `expires_at`; they are marked `failed` instead.
6. If the batch must be atomic and full rollback is impossible, failed batches MUST trigger
   compensation for succeeded items (refunds, reversals), following the saga approach in
   [ADR golang-016](016-saga.md), where each step is one item of the batch.
7. An item whose outcome is unknown (timeout after the request was sent) MUST be reconciled with the
   provider (query by idempotency key) before it is retried.

## Consequences

### Positive

- Retrying a batch is always safe: completed items are skipped, in-flight items are reconciled.
- Any worker can resume a crashed batch from the persisted state.
- Partial failures are explicit and auditable per item, enabling precise refunds.

### Negative / Trade-offs

- More state, more writes, and a state machine to maintain per batch type.
- Correctness depends on provider support for idempotency keys or a reconciliation API.
- Compensation logic is business-specific and must be designed per use case.

## Alternatives Considered

- **Request-level idempotency only:** rejected; it cannot prevent a resumed batch from repeating
  items that succeeded before a crash.
- **Distributed transactions across providers:** not available from external APIs.
