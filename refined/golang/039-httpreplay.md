# ADR golang-039: HTTP Replay

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-014](014-http-snapshot-testing.md), [ADR golang-058](058-multi-dump.md)

## Context

Integrations with external HTTP APIs are expensive to test against the real thing:

- calls cost money or time, and providers apply rate limits or per-call charges;
- results are not reproducible (calls that mutate data, time-dependent responses);
- when the provider is down, our tests and CI/CD pipeline break.

HTTP snapshot testing ([ADR golang-014](014-http-snapshot-testing.md), the `httpdump` helper) records
what *our* server sends and receives. We need the client-side counterpart: record a real
request/response pair once, then replay it in subsequent runs without touching the network.

## Decision

We provide an `httpreplay` test package that returns an `*http.Client` whose transport records
request/response pairs to a dump file on first use and replays them afterwards.

Rules:

1. The API is deliberately small; the only options are the dump file path and whether to overwrite
   (re-record) an existing dump:

   ```go
   client := httpreplay.Load(t, "testdata/stripe_create_charge.txtar",
       httpreplay.Overwrite(*update)) // -update flag re-records against the real API
   resp, err := client.Do(req)
   ```

2. Replay MUST be implemented as an `http.RoundTripper`, so any code that accepts an `*http.Client`
   (or a transport) can be tested without changes.
3. Behavior:
   - If the dump file does not exist (or overwrite is set), the request goes to the real API through
     the default transport and the pair is written to the file. The real API is called at most once
     per recorded pair.
   - If the dump file exists, no network call is made. The incoming request is compared with the
     recorded requests (method, URL, relevant headers, body). The first unconsumed matching entry is
     returned and marked consumed.
   - A request with no matching entry fails with `httpreplay.ErrRequestMismatch`, including a diff
     of the closest recorded request.
   - At test cleanup, unconsumed entries fail the test, so the expected sequence of calls is
     asserted too.
4. Multiple pairs for one test are stored in a single [txtar](https://pkg.go.dev/golang.org/x/tools/txtar)
   file, one section per request and response ([ADR golang-058](058-multi-dump.md)). Dump files
   MAY be written by hand to simulate responses that are hard to trigger (errors, edge cases).
5. Secrets (authorization headers, API keys, cookies) MUST be redacted before writing the dump and
   ignored when matching.
6. Dumps MUST be refreshed periodically (and whenever the provider changes its contract) by running
   the tests with overwrite enabled against a sandbox account.

## Consequences

### Positive

- Integration tests are fast, free, deterministic and run offline in CI.
- Dumps document the exact payloads exchanged with the provider, which is often overlooked.
- Hand-written dumps make it easy to cover error responses.

### Negative / Trade-offs

- Recorded dumps drift from the real API when the provider changes its contract; replay is a
  complement to, not a replacement for, occasional live tests.
- Request matching must ignore volatile fields (timestamps, nonces), which needs per-test
  configuration.
- Sequential consumption makes tests sensitive to call order and count, which is usually desired but
  can be brittle for concurrent clients.

## Alternatives Considered

- **Hand-written fakes/mocks of the provider client:** fast, but they encode our assumptions rather
  than real responses.
- **Third-party recorders (e.g. go-vcr):** viable; we prefer a minimal in-house helper that shares the
  dump format with `httpdump`.
