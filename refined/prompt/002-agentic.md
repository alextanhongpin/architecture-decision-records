# ADR prompt-002: Agentic Prompting with ReAct and Chain of Thought

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR prompt-001](001-basics.md), [ADR prompt-003](003-specific-date.md)

## Context

Some tasks cannot be answered in one shot: they need multi-step reasoning, external
information or actions (search, database lookups, calendar operations). Two established
techniques address this:

- **Chain of thought (CoT):** the model reasons step by step before answering, which improves
  multi-step reasoning.
- **ReAct (Reason + Act):** the model alternates reasoning with tool calls and observations
  until it can answer.

## Decision

- Use **chain of thought** for multi-step reasoning tasks without external data. With models
  that have built-in reasoning, enable it rather than forcing verbose reasoning in the output;
  only the final answer is shown to users.
- Use a **ReAct-style tool loop** (native tool/function calling) when the task needs external
  data or actions.

Rules for agent loops:

- Tools have narrow, well-described interfaces with typed parameters, validated in code.
- The loop has a maximum number of iterations and a timeout; on exhaustion it returns a clear
  failure.
- Deterministic computations (dates, arithmetic, lookups) are done by tools, not by the model
  ([ADR prompt-003](003-specific-date.md)).
- Actions with side effects require confirmation or are idempotent.
- Every step (reasoning summary, tool call, observation) is logged for debugging and
  evaluation.

## Consequences

### Positive

- Handles tasks that need fresh data or actions; better accuracy on multi-step problems.

### Negative / Trade-offs

- More latency and tokens per request; loops need guardrails and monitoring.
