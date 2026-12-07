# ADR golang-058: Multi-Dump Snapshots with txtar

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-014](014-http-snapshot-testing.md), [ADR golang-039](039-httpreplay.md)

## Context

Snapshot testing writes an artifact containing the data under test and compares it with a committed
golden file. Many tests produce several related snapshots: the input and output of an operation, the
request and response of an HTTP call, a sequence of events. Writing one file per snapshot scatters
related data across many files; squeezing everything into one JSON structure mixes formats and makes
diffs hard to read.

Go's [txtar](https://pkg.go.dev/golang.org/x/tools/txtar) format (used by the Go toolchain's own tests)
stores multiple named files in one plain-text archive:

```
-- input.json --
{"amount": 100}
-- output.json --
{"total": 110}
```

## Decision

Tests that produce more than one snapshot write them into **one txtar file per test**, through a
small dumper.

Rules:

1. A dumper is created per test and bound to `t`: `d := dump.New(t)`. The golden file path is derived
   from the test name: `testdata/<TestName>.txtar` (subtests use `/` → `_`).
2. Each snapshot is added with a named section: `d.JSON("input.json", in)`, `d.Text("query.sql", q)`,
   `d.HTTP("request.http", req)`. Section names are stable and ordered by call order.
3. At cleanup (`t.Cleanup`) the dumper compares the archive with the golden file and reports a
   per-section diff; with the `-update` flag it rewrites the golden file instead.
4. Content is normalized before writing (sorted JSON keys, indented, volatile fields such as IDs and
   timestamps replaced by placeholders), so snapshots are deterministic.
5. The same format is used by HTTP snapshot tests ([ADR golang-014](014-http-snapshot-testing.md)) and
   HTTP replay dumps ([ADR golang-039](039-httpreplay.md)).

```go
func TestPlaceOrder(t *testing.T) {
    d := dump.New(t)
    in := placeOrderInput{CustomerID: "c1", Items: items}
    d.JSON("input.json", in)

    out, err := uc.PlaceOrder(ctx, in)
    if err != nil {
        t.Fatal(err)
    }
    d.JSON("output.json", out)
    d.JSON("events.json", publisher.Events())
}
```

## Consequences

### Positive

- Input, output and side effects of one test are reviewed together in one file and one diff.
- Each section keeps its natural format (JSON, SQL, HTTP).
- No custom archive format; txtar is readable and supported by Go tooling.

### Negative / Trade-offs

- Sections containing a line starting with `-- ` must be escaped/avoided.
- Large archives become long; split tests rather than dumping everything.
