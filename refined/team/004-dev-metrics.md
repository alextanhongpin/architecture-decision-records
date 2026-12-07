# ADR team-004: Developer Activity Metrics

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-007](007-documentation.md)

## Context

It is hard to improve what we cannot measure. Activity metrics (which repositories change, how
much, in which languages, how much documentation is written) give us insight into where effort
goes and how codebases evolve.

These metrics are easily misused. Commit counts and lines of code say nothing about the value
of a change, and comparing individuals by them encourages gaming. Managers using them must
understand how the metrics relate to each engineer's scope.

## Decision

We collect **repository activity metrics** with a small scheduled job, store them, and show
them on an internal dashboard. Metrics describe *codebases and teams over time*; they are
never used to rank or compare individual developers.

Rules:

- Metrics MUST NOT be used for performance reviews or to compare developers.
- Metrics are aggregated per repository and per team by default; per-person views are visible
  only to that person.
- Collection is automated and reproducible; the raw data is kept so new metrics can be
  computed retroactively.

What we capture, per time window (a day, 00:00 to 00:00 UTC):

- repositories impacted (created, modified, deleted);
- merged commits since the last window and the diff stats of each (lines added/removed,
  files changed);
- languages touched (by file extension), with documentation files (README, `*.md`) tracked
  separately, including word count changes;
- pull requests and issues created.

Data model:

```text
stats {
  start_date: date
  end_date: date
  repositories: repository[]
}

repository {
  name: string
  action: created | modified | deleted
  commits: commit[]
}

commit {
  sha: string
  added: int
  removed: int
  files_changed: int
  language: string
}
```

Collection and storage:

- Source: the Git hosting API (e.g. GitHub REST/GraphQL) lists repositories of the
  organization and the commits merged to the default branch within the window; per-commit
  stats come from the API or locally via `git diff --numstat <sha>~1 <sha>`.
- Schedule: a daily job (e.g. a GitHub Actions cron workflow) collects the previous day.
- Storage: Postgres (or SQLite for a single-team setup), one row per commit plus daily
  aggregates.
- Visualization: an internal web dashboard.

Derived metrics, each available daily, weekly, monthly, yearly and all-time, both cumulative
and as rate of change:

- most active repositories and languages;
- number of repositories touched, commits, PRs and issues;
- lines added/removed, files changed, file types changed;
- documentation word count.

Rate of change between two windows:

```text
rate_of_change = (new_value - old_value) / old_value * 100%
```

## Consequences

### Positive

- Visibility into where effort goes (e.g. a legacy repo still absorbing most changes, docs not
  keeping up with code).
- Cheap to build and run; raw data allows new questions later.

### Negative / Trade-offs

- Activity is not impact; metrics can be misread without context.
- Large generated changes (lockfiles, vendored code, migrations of formatting) skew line
  counts; generated paths must be excluded.

## Alternatives Considered

- **DORA metrics** (deployment frequency, lead time, change failure rate, time to restore):
  better measures of delivery performance; complementary and preferred for team health. This
  ADR covers codebase activity only.
- **Commercial engineering analytics tools:** richer, but costly and prone to per-developer
  scoring that conflicts with our rules.
