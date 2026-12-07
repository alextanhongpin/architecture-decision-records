# ADR golang-019: gRPC Integration Testing with bufconn and Snapshots

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-014](014-http-snapshot-testing.md), [ADR golang-067](067-test-main.md), [ADR golang-058](058-multi-dump.md)

## Context

For gRPC services we want to verify the real client/server interaction, including interceptors
(auth, request ID, logging, error mapping) and streaming. For each call the interesting surface
is large:

- request message and request metadata;
- response message(s), response header and trailer metadata;
- status code, message and details.

Asserting each of these by hand duplicates code across tests with small variations. Stubbing the
client or server skips the interceptor chain and the streaming machinery.

## Decision

gRPC integration tests run a real `grpc.Server` (with production interceptors) over an in-memory
`bufconn` listener, call it through a real generated client, and snapshot the whole exchange to a
readable dump file ("grpcdump"). A small test package ("grpctest") provides the setup.

Rules:

- Use `google.golang.org/grpc/test/bufconn` instead of a TCP port or stubs. The server MAY be
  started once in `TestMain` ([ADR golang-067](067-test-main.md)) or per test when tests need
  different server options.
- Register the same interceptors as production; dependencies of the service implementation are
  faked at the use-case interface.
- Capture the exchange with a client interceptor (unary and stream) that records full method,
  request metadata, messages in order, header, trailer and status.
- Snapshot format: a `txtar`-style or `.grpc` text file under `testdata/`, with messages rendered
  by `protojson` (multiline, stable field order) and sections for metadata, messages, header,
  trailer and status (`code`, `message`, `details`).
- Dynamic values (timestamps, IDs, request IDs) are made deterministic or masked by field path or
  metadata key; secrets in metadata (`authorization`) are always masked.
- Snapshots update only with `-update`; CI fails on diff (same rules as
  [ADR golang-014](014-http-snapshot-testing.md)).
- Error tests assert the status code via `status.Code(err)` in addition to the snapshot.

### Setup

```go
func newTestClient(t *testing.T, svc pb.UserServiceServer) pb.UserServiceClient {
	t.Helper()
	lis := bufconn.Listen(1 << 20)

	srv := grpc.NewServer(grpc.ChainUnaryInterceptor(server.Interceptors()...))
	pb.RegisterUserServiceServer(srv, svc)
	go func() { _ = srv.Serve(lis) }()
	t.Cleanup(srv.GracefulStop)

	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()),
		grpc.WithChainUnaryInterceptor(grpcdump.UnaryClientInterceptor()),
		grpc.WithChainStreamInterceptor(grpcdump.StreamClientInterceptor()),
	)
	require.NoError(t, err)
	t.Cleanup(func() { conn.Close() })
	return pb.NewUserServiceClient(conn)
}
```

### Test

```go
func TestGetUser(t *testing.T) {
	client := newTestClient(t, &server.UserService{Users: fakeUsers{"u1": {Email: "a@example.com"}}})

	ctx := grpcdump.NewContext(t.Context()) // collects the dump for this test
	ctx = metadata.AppendToOutgoingContext(ctx, "x-request-id", "req-1")

	_, err := client.GetUser(ctx, &pb.GetUserRequest{Id: "u1"})
	require.NoError(t, err)

	grpcdump.Snapshot(t, ctx, grpcdump.MaskMetadata("authorization"))
}
```

Resulting `testdata/TestGetUser.grpc`:

```
-- method --
/user.v1.UserService/GetUser
-- metadata --
x-request-id: req-1
-- request --
{"id": "u1"}
-- header --
x-request-id: req-1
-- response --
{"user": {"id": "u1", "email": "a@example.com"}}
-- trailer --
-- status --
code: OK
```

## Consequences

### Positive
- Tests cover the real transport, interceptors and streaming without network ports.
- One snapshot asserts messages, metadata and status together; far less assertion code.
- Dumps document the gRPC contract with real examples.

### Negative / Trade-offs
- Requires maintaining the small `grpctest`/`grpcdump` helpers.
- Snapshot discipline (review diffs, mask dynamic values) is required.

## Alternatives Considered
- **Mocking the generated client/server** — fast, but skips interceptors and streaming.
- **TCP listener on a random port** — works, but slower and flakier in parallel CI.

## References
- [bufconn](https://pkg.go.dev/google.golang.org/grpc/test/bufconn)
- [protojson](https://pkg.go.dev/google.golang.org/protobuf/encoding/protojson)
- [txtar](https://pkg.go.dev/golang.org/x/tools/txtar)
