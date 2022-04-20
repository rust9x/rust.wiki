A lot of APIs have limitations on older systems - refer to old MSDN Libraries (e.g. from VS 2005,
the last one to have full information about 9x/ME compatibility and proper system requirements per
API) and various old KB articles for more information.

## File handling

- `std::fs::canonicalize` uses `GetFinalPathNameByHandleW`, which is only supported starting with
  Vista/Server 2008. Systems that don't support this function also don't support symlinks, so a
  fallback to `GetFullPathName` is used. Note that this **changes the documented behavior** of this
  function (does not check for existence, does not convert into extended length syntax).
- `std::fs::soft_link` uses `CreateSymbolicLinkW` and will `Err` on systems before Vista/Server
  2008.
- `std::fs::hard_link` uses `CreateHardLinkW` and will `Err` on systems before Windows 2000.
- `std::fs::File::set_permissions` will `Err` on systems before Vista/Server 2008.
  - This needs `SetFileInformationByHandle`. See notes on `fileextd.lib` above.
  - The easy workaround is to use `std::fs::set_permissions` instead.
- The recursive directory removal implementation falls back to the old one if the necessary APIs are
  not available (`NtCreateFile`, `GetFileInformationByHandleEx`, `SetFileInformationByHandle`). The
  APIs are available on Vista/Server 2008.
  - See notes on `fileextd.lib` above to extend the support to Windows XP/Server 2003.
  - **This might cause security issues**, see https://github.com/rust-lang/rust/pull/93112
- `OpenOptions`:
  - 9x/ME only supports a limited number of access rights. This means that we can't use the special
    append-only behavior (atomic appends). Additionally, files opened with `append(true)` *will* be
    able to seek back and overwrite existing data on these systems.
    - The fallback impl will seek to the end of the file on open.
  - 9x/ME does not support `FILE_SHARE_DELETE`. Opened files cannot be opened to request a delete at
    the same time (if that even existed back then).
- 9x/ME does not support `FILE_FLAG_BACKUP_SEMANTICS` and symbolic links, so `stat`/`fs::metatada`,
  `try_exists`, and `remove_dir_all` have various fallback implementations, working around the
  limitation of not being able to open folders as files.

## Processes/Environment

- TLS: The number of TLS indices is limited:
  - Windows 2000 and newer: 1088 indices per process
  - Windows Me/98: 80 indices per process
  - Windows NT and Windows 95: 64 indices per process
- If `CompareStringOrdinal` is not available (before Vista/Server 2008) the impl falls back to old
  env arg behavior
  - See https://github.com/rust-lang/rust/pull/85270 and https://github.com/rust-lang/rust/pull/87863
- `FreeEnvironmentStringsW` doesn't exist on NT 3.1, so `env::vars` and `env::vars_os` leak the
  OS-allocated buffers.

## Networking

- As WinSock 2 is not supported on NT 3.51 and below, networking is entirely unsupported on those systems.
  - Socket handles would be inherited on NT versions before 3.51, as neither
    `WSA_FLAG_NO_HANDLE_INHERIT` nor `SetHandleInformation` are supported.
  - On 9X/ME, socket handles are [non-inheritable by
      default](https://www.betaarchive.com/wiki/index.php/Microsoft_KB_Archive/150523#MORE_INFORMATION).

## Synchronization

- `std::thread::park` is currently unsupported on systems before Windows XP/Server 2003.
  - A fallback to the generic parker should be possible.

`Mutex`, `CondVar` and `RwLock` have fallback implementations for every windows version.

- `Mutex`: SRW locks (Win 7+), critical sections (NT4+), CreateMutex (all)
  - As the stdlib-internal `StaticMutex` type doesn't need `try_lock`, it uses the critical section
    fallback on all Windows versions that don't support SRW locks (same with `StaticRWLock`).
- `CondVar`: CondVarSRW (Win 7+), CreateEvent (all)
  - Limitation: the `CreateEvent`-based fallback implementation always wakes up all waiting threads.
  - **SAFETY LIMITATION**: The `CreateEvent`-based fallback implementation uses `PulseEvent`, which
    may cause deadlocks. See [Old New
    Thing](https://devblogs.microsoft.com/oldnewthing/20050105-00/?p=36803) and the [MSDN
    docs](https://docs.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-pulseevent) for more
    information.
    - If anyone can think of how to improve the fallback implementation while still being compatible
      with all mutex fallbacks on their respective systems, please reach out/create an issue!
- `RwLock`: SRWLocks (Win 7+), Mutex (all; based on mutex impl above)
  - Limitation: fallback impl does not actually allow mutliple readers at the same time, so there is
    no performance benefit over a Mutex

## Other

- `hash_map::RandomState` initialization: If both `BCryptGenRandom` and
  `RtlGenRandom`/`SystemFunction036` (>= XP/Server 2003) are not available, the two seed `u64`s are
  filled with data from `GetTickCount`, `GetSystemTimeAsFileTime` and `GetCurrentThreadId`. This is
  *not* random data!
