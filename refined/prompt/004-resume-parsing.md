# ADR prompt-004: Resume Parsing with LLMs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR prompt-001](001-basics.md), [ADR prompt-003](003-specific-date.md)

## Context

A first resume parser that extracted the raw text and dumped it into an LLM gave poor results:

- it sometimes could not even identify the candidate's name;
- dates were hard to parse;
- related information was not grouped correctly (e.g. a job and its duration);
- long resumes did not fit the context window of smaller models, and naive chunking lost more
  context;
- the Donut document-understanding transformer works for invoices but could not answer
  questions about resumes.

Resumes are unstructured, multi-column and inconsistent, and they contain personal data.

## Decision

We parse resumes with a **layout-aware, section-based pipeline** and **schema-constrained LLM
extraction**, with deterministic post-processing in code.

1. **Extract text with layout:** use a layout-aware PDF/DOCX extractor that preserves reading
   order and columns (or OCR for scanned documents).
2. **Segment into sections** (contact, summary, experience, education, skills) using headings
   and layout cues; extract per section instead of chunking arbitrarily, so each job entry
   stays with its dates.
3. **Extract with a JSON schema** using structured output:

   ```json
   {
     "name": "string",
     "email": "string|null",
     "experiences": [{"company": "string", "title": "string", "start": "YYYY-MM|null", "end": "YYYY-MM|present|null"}],
     "education": [{"institution": "string", "degree": "string|null", "end": "YYYY|null"}],
     "skills": ["string"]
   }
   ```

4. **Normalize in code:** parse and validate dates, compute durations
   ([ADR prompt-003](003-specific-date.md)), deduplicate skills; reject output that fails
   schema validation and retry once.
5. **NER as a hint:** named entity recognition MAY be used to pre-tag names, organizations and
   dates passed to the model, and to cross-check the extracted name.
6. **Evaluate** on a labeled set of anonymized resumes, tracking field-level accuracy.

Resumes are personal data: they are processed only with approved providers, not used for
training, and retained according to the data-retention policy.

## Consequences

### Positive

- Reliable fields (name, dates, grouped experience) and context that fits smaller models.

### Negative / Trade-offs

- More pipeline components than a single prompt; a labeled evaluation set must be maintained.

## Alternatives Considered

- **Raw text into a single prompt:** poor accuracy, context limits.
- **Donut / document VQA models:** suited to forms and invoices, not free-form resumes.
