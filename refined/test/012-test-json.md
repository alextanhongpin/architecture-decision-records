# ADR test-012: Comparing JSON with Schema and Data

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-001](001-use-test-snapshot.md)

## Context

We compare JSON in tests because it is human-readable. A plain equality diff on JSON checks
values but not structure: it cannot express "this field is any RFC 3339 timestamp" or "this is
a UUID". CUE can define a JSON schema concisely, and Go types can be converted to CUE. There is
no direct way to generate CUE validations from JSON data, but we can still use the data for an
equality check.

## Decision

JSON snapshots ([ADR test-001](001-use-test-snapshot.md)) MAY carry a **CUE schema** alongside
the **example data**, stored together in one `txtar` file. Tests validate the received JSON
against the schema (structure and formats) and diff it against the data (values).

File layout (`testdata/TestGetUser.txtar`):

```text
-- schema.cue --
id:        string & =~"^[0-9a-f-]{36}$"
email:     string & =~"@"
createdAt: string // RFC 3339, checked by the test helper
-- data.json --
{"id": "6f1c...", "email": "a@example.com", "createdAt": "2026-12-06T10:00:00Z"}
```

Algorithm:

1. If the file does not exist, create it with the generated schema (from the Go type) and the
   received data.
2. Otherwise load the schema and data sections.
3. If a schema is present, validate the received JSON against it; on failure, show the CUE
   validation error.
4. If data is present, compare it with the received JSON (ignoring configured dynamic paths);
   on mismatch, show the diff.

## Consequences

### Positive

- Dynamic fields are validated by type/format rather than ignored entirely.
- Schema and example live together and are reviewed together.

### Negative / Trade-offs

- Adds CUE as a test dependency and something to learn.
- Generated schemas may need manual tightening.

## References

- https://github.com/alextanhongpin/learn-cuelang/blob/master/go/validate.go
- https://github.com/alextanhongpin/learn-cuelang/blob/master/go/go-to-cue.go
