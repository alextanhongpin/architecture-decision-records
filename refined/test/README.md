# Testing ADRs

How we test: behavior-focused use-case tests, real dependencies over mocks, snapshot testing
for large payloads, and table-driven tests throughout. See [CONVENTIONS](../CONVENTIONS.md);
database integration tests also follow [ADR database-004](../database/004-dockertest.md).

| ADR | Title | Original |
|---|---|---|
| [test-001](001-use-test-snapshot.md) | Snapshot Testing | `test/001-use-test-snapshot.md` + `test/014-snapshot-design.md` |
| [test-002](002-test-usecase.md) | Behavior-Driven Use Case Tests | `test/002-test-usecase.md` |
| [test-003](003-test-repository.md) | Testing Repositories Against a Real Database | `test/003-test-repository.md` |
| [test-004](004-testing-api.md) | Testing the API Layer | `test/004-testing-api.md` |
| [test-005](005-test-log.md) | Asserting Log Output in Tests | `test/005-test-log.md` |
| [test-006](006-test-redis.md) | Real or In-Memory Dependencies Instead of Mocks | `test/006-test-redis.md` |
| — | merged into [test-008](008-test-steps.md) | `test/007-test-inline.md` |
| [test-008](008-test-steps.md) | Test Steps, Not the Whole Implementation | `test/008-test-steps.md` |
| [test-009](009-covermode-count.md) | Coverage Profiles with Count Mode | `test/009-covermode-count.md` |
| [test-010](010-test-payload.md) | Provider Test Payloads for Third-Party Integrations | `test/010-test-payload.md` |
| — | merged into [test-008](008-test-steps.md) | `test/011-test-branching.md` |
| [test-012](012-test-json.md) | Comparing JSON with Schema and Data | `test/012-test-json.md` |
| [test-013](013-improve-performance.md) | Measuring Performance Improvements | `test/013-improve-perfirmance.md` |
| — | merged into [test-001](001-use-test-snapshot.md) | `test/014-snapshot-design.md` |
