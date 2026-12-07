# ADR golang-091: File Locking With flock

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-009](009-distributed-lock.md) (cross-host locks), [ADR golang-017](017-locking-strategy.md)

## Context

Some processes run on a single host and must not run concurrently, or must not write the same
file at the same time. Examples are CLI tools, cron jobs, local migrations of file-based
state, and caches on disk. An in-process mutex doesn't cover separate processes, and a
distributed lock (Redis/Postgres) is unnecessary infrastructure for single-host coordination.
The original note was a single line: "use Linux file lock to lock file".

## Decision

For **single-host, cross-process** mutual exclusion we use an advisory **`flock(2)`** lock on a
dedicated lock file, via `golang.org/x/sys/unix` (or `github.com/gofrs/flock` where portability
to Windows is needed).

Rules:

- Lock a dedicated `<name>.lock` file, not the data file itself, so atomic rename-based writes
  of the data file don't drop the lock.
- Use `LOCK_EX|LOCK_NB` for "run once" jobs: exit with a clear message if the lock is held.
  Use a blocking lock with a timeout loop for "wait your turn" cases.
- The kernel releases the lock when the file descriptor is closed or the process dies, so
  there are no stale locks. Keep the `*os.File` open for the whole critical section.
- `flock` is advisory: every cooperating process must use it. It MUST NOT be used across
  hosts or on network filesystems (NFS semantics vary). Use ADR golang-009 for those cases.
- Don't write a PID into the lock file as a substitute for the lock. A PID is for diagnostics
  only.

```go
func TryLock(path string) (unlock func() error, err error) {
	f, err := os.OpenFile(path, os.O_CREATE|os.O_RDWR, 0o600)
	if err != nil {
		return nil, fmt.Errorf("opening lock file: %w", err)
	}
	if err := unix.Flock(int(f.Fd()), unix.LOCK_EX|unix.LOCK_NB); err != nil {
		f.Close()
		if errors.Is(err, unix.EWOULDBLOCK) {
			return nil, ErrLocked
		}
		return nil, fmt.Errorf("flock: %w", err)
	}
	return func() error {
		_ = unix.Flock(int(f.Fd()), unix.LOCK_UN)
		return f.Close()
	}, nil
}
```

## Consequences

### Positive
- Locks are released automatically on crash, with no extra infrastructure.
- Very cheap, and correct for local cross-process coordination.

### Negative / Trade-offs
- Advisory only, and limited to a single host and local filesystems.
- Behavior differs on non-Linux platforms unless a portable library is used.

## Alternatives Considered
- **PID files:** stale after crashes, and the check-then-create step is racy.
- **Distributed locks:** correct across hosts, but overkill for a single host.
