# Go ADRs

These are architecture decisions specific to Go: language features, standard-library
usage and Go libraries. Cross-cutting decisions (JSON casing, logging, errors, response
envelope, configuration, and more) are summarized in
[CONVENTIONS.md](../CONVENTIONS.md#3-canonical-cross-cutting-decisions), and every ADR here is
consistent with them. All ADRs listed are **Accepted**.

We prefer general practices over language-specific tricks (breadth over depth). These ADRs
cover the depth where Go needs it.

## Index

| ADR | Title |
|---|---|
| [golang-002](002-data-types-and-package-organization.md) | Data Types and Package Organization |
| [golang-003](003-constructors-and-factories.md) | Constructors and Factory Patterns |
| [golang-004](004-logger-management.md) | Logger Management (No Global Mutable Logger) |
| [golang-005](005-graceful-shutdown.md) | Graceful Shutdown |
| [golang-006](006-repository-pattern.md) | Repository Pattern |
| [golang-007](007-timeouts.md) | Timeouts |
| [golang-008](008-unit-of-work.md) | Unit of Work |
| [golang-009](009-distributed-lock.md) | Distributed Lock |
| [golang-010](010-domain-layer.md) | Domain Layer (Pragmatic DDD) |
| [golang-011](011-pseudo-code-use-cases.md) | Write Use Cases as Pseudo Code |
| [golang-012](012-constants-and-enums.md) | Constants and Enums |
| [golang-013](013-state-machine.md) | State Machines for Entity Lifecycles |
| [golang-014](014-http-snapshot-testing.md) | HTTP Snapshot Testing |
| [golang-015](015-external-api-clients.md) | External API Client Integration |
| [golang-016](016-saga.md) | Saga Orchestration |
| [golang-017](017-locking-strategy.md) | Choosing a Locking Strategy |
| [golang-018](018-errors-management.md) | Error Management |
| [golang-019](019-grpc-integration-testing.md) | gRPC Integration Testing with bufconn and Snapshots |
| [golang-020](020-idempotency.md) | Idempotency in Go Services |
| [golang-021](021-derived-status.md) | Derived (Computed) Status |
| [golang-022](022-outbox-pattern.md) | Transactional Outbox (Go API) |
| [golang-023](023-global-builder.md) | Build Globals Explicitly at the Composition Root |
| [golang-024](024-concrete-dependencies.md) | Use Concrete Dependencies Over Interfaces for External Services |
| [golang-025](025-circular-buffer-logs.md) | Request-Scoped Circular Buffer Logs |
| [golang-026](026-dual-types.md) | Dual Types (Typed Names for Untyped Payloads) |
| [golang-027](027-retry-mechanism.md) | Retry Mechanism |
| [golang-028](028-adaptive-vacuum.md) | Adaptive Vacuum for Periodic Cleanup |
| [golang-029](029-ttl.md) | TTL Expiry for Local Caches |
| [golang-030](030-events-library.md) | Events Library for Instrumentation |
| [golang-031](031-dataloader.md) | DataLoader |
| [golang-032](032-expvars.md) | Expvar for Application Metrics and Debugging |
| [golang-033](033-custom-types.md) | Custom Types |
| [golang-034](034-handler-interface.md) | Handler Interface |
| [golang-035](035-constructor.md) | Constructors |
| [golang-036](036-batch-idempotency.md) | Batch Idempotency |
| [golang-037](037-anonymous-struct.md) | Anonymous Structs as DTOs |
| [golang-038](038-use-strict-layering.md) | Use Strict Layering |
| [golang-039](039-httpreplay.md) | HTTP Replay |
| [golang-040](040-mapper-layer.md) | Mapper Layer |
| [golang-041](041-simulate.md) | Traffic Simulation with Agents |
| [golang-042](042-cache-patterns.md) | Cache Patterns and Anti-Patterns |
| [golang-043](043-variable-unit.md) | Variable Units (Weighted Counting) |
| [golang-044](044-local-vs-remote-state.md) | Local vs Remote (Distributed) State |
| [golang-045](045-batching.md) | Even Batch Sizes |
| [golang-046](046-distributed-store.md) | Packaging Distributed State (`dsync`) |
| [golang-047](047-long-running-task-healthcheck.md) | Long-Running Task Health Checks |
| [golang-048](048-logging-errors.md) | Logging Errors |
| [golang-049](049-semaphore-bulkhead.md) | Semaphores and Bulkheads for Concurrency Limits |
| [golang-050](050-singleflight.md) | Singleflight (Duplicate Call Suppression) |
| [golang-051](051-dry-run.md) | Dry Run Support |
| [golang-052](052-testing-private.md) | Testing Private Functions and Fields |
| [golang-053](053-load-balancer.md) | Application-Level Load Balancing and Autoswitch |
| [golang-054](054-llm.md) | LLM Retrieval Pipeline Architecture |
| [golang-055](055-factories-vs-fixtures.md) | Test Factories vs Fixtures |
| [golang-057](057-struct-tag-parsing.md) | Struct Tag Parsing |
| [golang-058](058-multi-dump.md) | Multi-Dump Snapshots with txtar |
| [golang-059](059-flow.md) | Application Flow Introspection |
| [golang-060](060-context.md) | Use Context for Timeouts and Cleanup |
| [golang-061](061-fallback-pattern.md) | Fallback Pattern for Non-Critical Infrastructure Errors |
| [golang-062](062-zero-downtime.md) | Zero-Downtime Deployment on Bare Metal |
| [golang-063](063-functional-option.md) | Configuration Options and Functional Options |
| [golang-064](064-wrapping-errors.md) | Wrapping Errors in Libraries |
| [golang-066](066-validation-errors.md) | Validation Errors |
| [golang-067](067-test-main.md) | TestMain for Integration Test Infrastructure |
| [golang-068](068-pipeline.md) | Concurrent Pipelines |
| [golang-069](069-dataloader-external-cache.md) | DataLoader With an External Cache |
| [golang-070](070-background.md) | In-Process Background Batch Processing |
| [golang-071](071-errors-passing-data.md) | Do Not Pass Internal Data Back in Errors |
| [golang-072](072-dependency-injection.md) | Dependency Injection |
| [golang-073](073-generic-handler.md) | Generic HTTP Handler via Request Decoder and Response Writer Interfaces |
| [golang-074](074-generic-registry.md) | Generic Type Registry |
| [golang-075](075-monad.md) | Result and Option Types (Monadic Helpers) |
| [golang-076](076-public-fields.md) | Public Fields |
| [golang-077](077-clean-handler.md) | Clean HTTP Handlers |
| [golang-078](078-error-tags.md) | Error Tags |
| [golang-079](079-jwt-middleware.md) | Authenticate With a Function, Not JWT Middleware |
| [golang-080](080-error-namespace.md) | Error Namespaces |
| [golang-083](083-api-server.md) | Writing an API Server |
| [golang-085](085-container.md) | Centralized Container |
| [golang-086](086-remove-constructor.md) | Remove Constructors |
| [golang-088](088-working-with-forms.md) | Working With Forms |
| [golang-089](089-grouping.md) | Grouping Structs by Feature |
| [golang-090](090-with-options.md) | Derived Instances With `WithOptions` |
| [golang-091](091-flock.md) | File Locking With flock |
| [golang-092](092-dynamic-usecase.md) | Naming Use-Case Methods |
| [golang-093](093-test-suite.md) | Stateful Test Suite for Use Cases |
| [golang-095](095-rate-limit.md) | Rate Limiting in Go |
| [golang-096](096-package.md) | Package Design |

## Merged and renumbered ADRs

| Original | Merged into |
|---|---|
| golang-001 Use centralized errors | [golang-018](018-errors-management.md) |
| golang-056 Mapper | [golang-040](040-mapper-layer.md) |
| golang-065 Distributed vs local state | [golang-044](044-local-vs-remote-state.md) |
| golang-081 Semaphore | [golang-049](049-semaphore-bulkhead.md) |
| golang-084 Public fields | [golang-076](076-public-fields.md) |
| golang-087 Singleflight | [golang-050](050-singleflight.md) |
| golang-094 Forms | [golang-088](088-working-with-forms.md) |
| golang-047 Rate limit (duplicate number) | renumbered [golang-095](095-rate-limit.md) |
| golang-063 Package (duplicate number) | renumbered [golang-096](096-package.md) |
