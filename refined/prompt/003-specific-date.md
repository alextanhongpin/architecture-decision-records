# ADR prompt-003: Handling Dates in Prompts

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR prompt-002](002-agentic.md)

## Context

Dates are one of the most common needs when prompting, and models get them wrong: they do not
know today's date, are unreliable at date arithmetic, and have stale or incomplete knowledge of
holidays. Typical questions:

- list the public holidays in Malaysia in a given year;
- what is today's date; what date was 7 days ago (one week);
- since when did I do something; what is my availability;
- what time is it now in Australia.

Once dates are resolved, they are often used to plan events in a calendar, which requires a
proper scheduling system.

## Decision

The model never computes dates on its own. We **resolve dates in code and give them to the
model**:

- Every prompt includes the current date, time and the user's time zone (e.g.
  `Current time: 2026-12-06T10:00:00+08:00 (Asia/Kuala_Lumpur)`).
- Common relative dates are precomputed in code and injected as a lookup table (today,
  yesterday, 7 days ago, start/end of this week/month/year, next Monday, ...). This simple
  hard-coded table covers most questions without function calling.
- Anything beyond the table (arbitrary arithmetic, time zone conversion) is done through a date
  tool ([ADR prompt-002](002-agentic.md)), using a proper time zone database.
- Holidays come from an authoritative data source per country and year, not from model
  knowledge.
- The model outputs dates as ISO 8601 in structured output; code validates and normalizes them.
- Creating events and checking availability is delegated to the scheduling/calendar system;
  the model only proposes structured requests.

```text
Current time: 2026-12-06T10:00:00+08:00 (Asia/Kuala_Lumpur)
Reference dates:
- today: 2026-12-06 (Sunday)
- yesterday: 2026-12-05
- 7 days ago: 2026-11-29
- this week: 2026-11-30 to 2026-12-06
- next Monday: 2026-12-07
```

## Consequences

### Positive

- Correct, reproducible dates; no hallucinated holidays.

### Negative / Trade-offs

- Slightly longer prompts; the lookup table and holiday data must be maintained.
