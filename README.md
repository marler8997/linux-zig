# linux-zig

linux-zig provides typed Zig wrappers around Linux syscalls. It also provides
helpers built on them that make the correct thing convenient, such as
`FileSync`, which saves a file so its contents reach storage.

```zig
const fd = switch (linux.open(.cwd, "config", .{ .ACCMODE = .RDONLY }, 0)) {
    .fd => |fd| fd,
    .errno => |e| switch (e) {
        .NOENT => return null,
        else => std.debug.panic("open config failed, errno {d}", .{e}),
    },
};
defer linux.close(.ignore_flush_error, fd);
```

## API rules

Every wrapper follows these rules. Check new and changed wrappers against them.

### Rule: Errno

If a syscall fails, the wrapper returns the errno as `std.os.linux.E`. A
wrapper that also returns a value returns a tagged union with an arm for the
errno.

Document each errno a caller might act on, such as `EAGAIN` or `EADDRINUSE`.

#### Why not use Zig errors?

Zig errors are useful when the caller wants an exhaustive list of every error,
so each one can go to a specific code path. But when a filesystem or driver
chooses the errno, a syscall can return hundreds of different values: a FUSE
server can reply to `close`, `fsync` or `read` with any errno up to 511. An
exhaustive list is impractical. In practice, almost every errno takes the same
code path, and a caller can opt in to handling the few that take another.

### Rule: Unexpected errnos

Some wrappers don't return an errno, because correct use can't make their
syscall fail. If one gets an errno anyway, and it isn't misuse, pass it to
`panicUnexpectedErrno`, which panics in every build mode.

#### Why panic in release builds?

An unexpected errno means one of two things. Either the caller misused the
underlying API, or linux-zig is wrong and correct use can fail. A correct
program can hit the second case, so treating the errno as unreachable would make
correct use undefined behavior.

### Rule: Release

Releasing a resource can't fail, so don't report a release as failing. An errno
from a release is either misuse, or a report about something else, such as
`close` reporting a flush error after releasing the fd.

#### Why can't a release fail?

There's nothing to recover: the resource is gone either way. `close` releases
the fd even when it returns an errno, so retrying it would close whatever fd
reused the number.

### Rule: Misuse

Pass an errno to `apiMisuse` only if it means the caller misused the API: the
wrapper's documented contract, or the underlying syscall's. Document any
contract the wrapper adds. Never do it for an errno that correct use can
produce, such as one that:

- a filesystem, driver or security module chooses;
- an fd from another process causes, such as an `O_PATH` fd;
- a resource limit causes, which another process can lower.

Check each case against the kernel source.

#### Why only errnos that correct use can't produce?

`apiMisuse` panics in safe builds and is unreachable in release builds.
Catching misuse doesn't justify crashing a correct program, or making it
undefined behavior. "Why EBADF isn't always misuse" below walks through a real
case.

### Rule: Comptime kinds

Take a comptime kind only if it removes a code path, or picks the type of an
argument or of the result. Make it the first parameter. If the kind describes
an fd, give it a `fromFdKind` and a declaration for each `FdKind`, so a caller
can name what the fd is.

For example, a file without a flush operation can't fail to close, so
`close(.flush_unreachable, fd)` returns nothing, and `close(.pipe, fd)` says the
same thing by naming the fd. `bind` and `connect` take a domain that picks the
address type.

#### Why only then, and why first?

A kind that only changes which errnos are possible doesn't change what the
caller does, and every kind is more API to learn. A kind that picks an
argument's type has to come first, because a parameter's type can only depend
on the parameters before it. Every kind comes first for consistency.

### Rule: Variations

Zig has a choice between using suffixes for function variations, such as `send`
and `sendWithFds`, and using a comptime parameter, such as
`waitpid(.nohang, pid)`. Use a comptime parameter if a caller could pick the
wrong variation without knowing another exists, such as `close(.pipe, fd)` or
`execve(.fd, memfd, argv, envp)`. Otherwise use suffixes: a caller who needs to
send fds can't do it by accident with `send`.

#### Why a comptime parameter then?

An editor lists every variation as soon as the caller types `waitpid(.`. A
caller who doesn't know about a variation uses another one, and the mistake can
go unnoticed. They might handle results that can't happen, such as a flush
error from closing a pipe. Or the call works in testing and fails later: a
blocking `waitpid` after `SIGTERM` hangs forever on a child that ignores it.

#### Why suffixes otherwise?

Separate functions keep each signature simple: `send` doesn't take an fds
argument it never uses.

### Rule: Paths

If a wrapper takes a path, it takes a `DirFd` before it, as the `*at` syscalls
do. A caller passes `.cwd`, `.fromFd(dir)`, or `undefined` for a literal
absolute path.

#### Why a DirFd?

One wrapper then covers both forms of the syscall, such as open(2) and
openat(2), and `.cwd` names what `AT_FDCWD` means. `undefined` is safe for a
literal absolute path, because the kernel never reads the dir fd. A path built
at runtime could turn out to be relative, so it gets `.cwd`.

### Rule: EINTR

Retry `EINTR`, with three exceptions:

- A call whose purpose is to wait for a signal returns it, as a result such as
  `.interrupted`. Examples are `pause`, `sigsuspend`, `sigtimedwait`, and
  `ppoll`, `pselect` or `epoll_pwait` with a signal mask.
- A call with a timeout, such as `poll` or `nanosleep`, retries against a fixed
  deadline, so the time it already waited still counts.
- `close` never retries. It has already released the fd, so a retry could close
  an fd that another thread just opened.

When a retried call creates or deletes something, it may already be done, so
treat the errno that means "already done" as success where that's unambiguous.
For example, `unlink` treats `ENOENT` as success, and `makePath` treats `EEXIST`
as success. Where it's ambiguous, as with `open` and `EXCL`, document it.

#### Why retry?

A syscall fails with `EINTR` when a signal handler runs while it waits. Some
fail with it even when the handler was installed with `SA_RESTART`, as
`signal(7)` lists: `poll`, `epoll_wait`, `nanosleep`, and socket calls on a
socket with `SO_RCVTIMEO` or `SO_SNDTIMEO`. A FUSE server can also reply
`EINTR` to any request. Returning it would make every caller write a retry
loop, or fail far from the code that installed the handler. std's readers and
writers also retry.

Stopping a wait by interrupting it with a signal is also unreliable. A signal
that arrives just before the syscall starts waiting interrupts nothing, and the
syscall then waits as if the signal never came.

Retrying has two costs:

- `SO_RCVTIMEO` and `SO_SNDTIMEO` limit each attempt, not the whole call. A
  signal that keeps arriving, such as a profiling timer, can restart the
  timeout forever. Use `poll` for a deadline.
- A FUSE server that replies `EINTR` to every request makes a wrapper retry
  forever instead of failing. As with `EBADF`, the filesystem chooses the
  errno.

#### What if I need to stop a blocked syscall?

Don't block where you might need to stop. Wait in `poll` or `epoll` instead,
on the fd you need plus one that becomes readable when it's time to stop:

- an eventfd that another thread writes, or that a signal handler writes
  (`write` is safe to call in a handler);
- a signalfd, which delivers signals as reads instead of running a handler;
- a pidfd from `pidfd_open`, which becomes readable when the process exits, to
  wait for a child with a timeout.

linux-zig doesn't wrap `signalfd` yet. There are also:

- `shutdown` from another thread, which stops a blocked `accept` or `recv`;
- `LOCK_NB` in a loop, to take a lock;
- `NONBLOCK`, to open a FIFO or a tty without waiting for the other end.

An operation on a local filesystem finishes on its own, so waiting for it is
fine. To cancel any syscall, use an I/O library with cancellation, such as
`std.Io`.

### Rule: Printing errnos

Print an errno as `errno {d}`.

#### Why not `{t}`?

`std.os.linux.E` is non-exhaustive, and `{t}` panics on an errno that has no
name.

## Why EBADF isn't always misuse

Correct use can produce `EBADF` in three ways, so most wrappers return it
instead of treating it as misuse.

The NFS client returns `EBADF` on a valid fd once it loses the file's open
state. That happens when a server reboot or an expired lease can't be recovered
(`nfs_page_create` in `fs/nfs/pagelist.c`). Every operation that uses that
state can then fail with it: reads, writes, truncating, locking, and the
`fsync` or `close` that reports a failed write back.

A FUSE server can reply to any request with `EBADF`, and the kernel passes it
through (`fuse_dev_do_write` in `fs/fuse/dev.c`). So any syscall that reaches a
filesystem can fail with it, such as `statx`, `getdents64`, `mmap`, or an
`openat`, `mkdirat`, `unlinkat` or `readlinkat` relative to a directory fd.

An fd from another process can cause it too. A peer can send an `O_PATH` fd
over a unix socket, or a parent can leave one open, and most syscalls reject an
`O_PATH` fd with `EBADF`: reads, writes, `mmap`, epoll and every socket call
(`fdget` in `fs/file.c`).

Only these wrappers still treat `EBADF` as misuse:

- `dup`, `getfl`, `setCloexec`, `dup2` with equal fds, and `close` with a kind
  that can't flush, which accept any open fd;
- `epoll.del`, whose fd must already be in the set.

`dup2` with different fds returns `EBADF`, because it can also mean the new fd
is at or above `RLIMIT_NOFILE`.

The cost is that using an fd after closing it is no longer caught where it
happens. It returns the same errno, and the caller handles it like any other
failure. Nothing can tell the two apart. linux-zig chooses not to crash correct
programs, and leaves closed-fd bugs to ownership discipline, such as
`FileSync` closing its fd exactly once.

std chooses the other way: `std.Io.Threaded` passes `EBADF` to `errnoBug`,
which panics in Debug builds and returns `error.Unexpected` otherwise. That
catches use-after-close, the far more common cause of `EBADF`, at the cost of
a Debug build crashing when an NFS server reboots.

## Why writev sanitizes iovecs

The kernel checks every iovec's base before it writes anything, even the base
of an empty iovec (`__import_iovec` in `lib/iov_iter.c`). A base outside the
range of user addresses fails the whole write with `EFAULT`.

In Zig an empty slice often has such a ptr, because nothing reads through it:

- a zero-length allocation's is `maxInt(usize)`, such as what
  `allocator.alloc(u8, 0)` or `allocator.dupe(u8, "")` returns;
- `&.{}`'s is undefined, which is `0xaaaaaaaaaaaaaaaa` in a Debug build. An
  empty `ArrayList`'s `items` is one.

So an iovec built from a slice, as `.{ .base = slice.ptr, .len = slice.len }`,
works until the slice is empty. The failure depends on the data, and for `&.{}`
on the build mode, so testing can miss it.

`writev` and `writevAll` sanitize their iovecs first: they set the base of each
empty iovec to the iovec's own address, which always passes the check. An empty
iovec's base means nothing, so the iovecs still describe the same bytes. This
is why they take iovecs that aren't const.

`writevSanitized` and `writevAllSanitized` skip that step, for iovecs that
can't have such a base. `writevSanitized` takes const iovecs, such as a
literal. `writevAllSanitized` still modifies its iovecs, to resume a partial
write.

`FdWriter` builds its own iovecs, and leaves empty slices out.
