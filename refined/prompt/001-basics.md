# ADR prompt-001: Reusable Prompt Patterns

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR prompt-002](002-agentic.md), [ADR prompt-005](005-code-review.md)

## Context

Most everyday LLM use falls into a small set of basic tasks: summarize, extract, classify,
rewrite, explain, review. Ad-hoc prompts typed from scratch give inconsistent results and the
good ones are lost. Open-source collections such as `fabric` show the value of curated,
reusable prompt "patterns" for these tasks.

## Decision

We maintain a **library of reusable prompt patterns** in version control, each a Markdown file
with a fixed structure, and use them instead of ad-hoc prompts for recurring tasks.

Pattern structure:

```markdown
# IDENTITY AND PURPOSE
You are <role>. Your task is to <task>.

# CONTEXT
<background the model needs; inputs are delimited, e.g. <document>...</document>>

# STEPS
1. ...

# CONSTRAINTS
- what to avoid, length limits, tone

# OUTPUT FORMAT
<exact format: Markdown sections or a JSON schema>

# EXAMPLES (optional)
<one or two input/output pairs>

# INPUT
{{input}}
```

Rules:

- Inputs are clearly delimited from instructions (XML-style tags) to reduce prompt injection
  and confusion.
- Machine-consumed output uses structured output / JSON schema and is validated in code.
- Patterns are reviewed in PRs and evaluated on a few saved example inputs when changed.
- Secrets and personal data are never pasted into prompts sent to external providers.

## Consequences

### Positive

- Consistent, repeatable results; good prompts are shared and improved.

### Negative / Trade-offs

- The library needs curation; patterns may need tuning per model.

## References

- https://github.com/danielmiessler/fabric
