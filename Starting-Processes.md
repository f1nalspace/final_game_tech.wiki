### Table of Contents

- [Start a program and wait for it](#section_category_process_basics_start)
- [Passing arguments](#section_category_process_basics_arguments)
- [Using a different work directory](#section_category_process_basics_workdir)
- [Exit codes and results](#section_category_process_basics_exitcode)
- [Starting without waiting](#section_category_process_basics_async)
- [Stopping a process](#section_category_process_basics_stop)
- [Creation flags](#section_category_process_basics_flags)

FPL can start other programs and scripts, wait for them, ask them to stop and read their exit code - on every supported platform with the same API.

Everything is controlled by one [fplProcessContext](fplProcessContext-Struct-Reference), which is passed to [fplProcessStart()](Process-functions#ga29aee2274bc4d7e0bf6405bb4fd88fb8).

# <a name="section_category_process_basics_start"></a> Start a program and wait for it

The simplest case is starting a program and waiting until it is finished. The flag [fplProcessFlags_AutoWait](Process-functions#gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3) does the waiting inside [fplProcessStart()](Process-functions#ga29aee2274bc4d7e0bf6405bb4fd88fb8), so the result is complete when the call returns.

```c
 context = ;
context. = "myprogram";
context. = "--verbose input.txt";
context. = ;

 handle = ;
 result = ;
if ((&context, &handle, &result)) {
    ("the program has exited with %d\n", result.);
}
(&result);
(&handle);
```

> **Note:** The handle must always be released with
> 
> [fplProcessClose()](Process-functions#ga33693f7c2569a4c39fe19b0cd21f74d0)
> , even when the process has exited already. On POSIX an unreleased child stays in the process table as a zombie.

The captured buffers in the result must always be released with
> 
> [fplProcessFreeResult()](Process-functions#gae4c9cd46e8d4b2c41875d7ee6a0bd23f)
> .

# <a name="section_category_process_basics_arguments"></a> Passing arguments

There are two ways to pass arguments and they exclude each other:

- [fplProcessContext::arguments](fplProcessContext-Struct-Reference#aa38d42075341a5c39374f3f4fad75a3d) is an array of single arguments and [fplProcessContext::argumentCount](fplProcessContext-Struct-Reference#a04709e5e07694a428da218ec722daa8f) is its length. FPL quotes every entry, so an argument with spaces or quotes arrives at the child exactly as it was written. This is the safe way.
- [fplProcessContext::argumentLine](fplProcessContext-Struct-Reference#aa57dff2b7e5d7ed4927f08036a9a3bd5) is one line that is passed on unchanged, its quoting is up to the caller. This is the convenient way for a fixed command.

The array wins when both are set.

```c
const char *arguments[] = { "--input", "a file with spaces.txt", "--title", "He said \"hello\"" };

 context = ;
context. = "myprogram";
context. = arguments;
context. = (arguments);
context. = ;
```

> **Note:** The program itself is never part of the argument array, FPL puts it in front on its own.

A
> 
> [fplProcessContext::name](fplProcessContext-Struct-Reference#a5fe625267c7c98ae22f3040221e5b6c5)
> without any path separator is searched in the PATH of the environment, exactly like a shell does it. A name with a separator is used as the path it is.

# <a name="section_category_process_basics_workdir"></a> Using a different work directory

[fplProcessContext::workDir](fplProcessContext-Struct-Reference#a0e5df3aa70713025ec98eb258e952f93) is applied to the child only, the work directory of the own process is never touched.

```c
 context = ;
context. = "myprogram";
context. = "/tmp";
context. = ;
```

# <a name="section_category_process_basics_exitcode"></a> Exit codes and results

[fplProcessResult::type](fplProcessResult-Struct-Reference#ae406ecb536f3ab92788740206bfbc4c4) tells what has happened, [fplProcessResult::exitCode](fplProcessResult-Struct-Reference#a1e7b42e25f5c95f42615b4f7137267f0) is the raw exit code of the child.

A non-zero exit code is **not** an error by default, because many programs use it to report a state. Only with [fplProcessFlags_TreatNonZeroExitAsError](Process-functions#gga8e53070a817e98f76c346e438c418dfba852dfa7b7af22980615708bfb60f5eb7) does it become [fplProcessResultType_FailedWithExitCode](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a1b6daa26f2f1521b4656fc7e3adfa6f7).

A process that was terminated by a signal is reported as [fplProcessResultType_Terminated](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a812b7165995ff91760563fb3fa71dd6f), with the signal number in [fplProcessResult::terminationSignal](fplProcessResult-Struct-Reference#a76d4dde18ac35cc6c79da8424fe8fabd) and 128 plus the signal as the exit code (POSIX only, Windows has no signals).

When the process could not be started at all, the type says why - [fplProcessResultType_NotFound](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a9c154f8c418da3fa7db1445140f3f37b), [fplProcessResultType_AccessDenied](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a79eecc65b194cd2aea730727e464bdbf) or [fplProcessResultType_FailedToStart](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a33233098ae7e147c80cd4c855f7f91fd) - and [fplProcessResult::nativeErrorCode](fplProcessResult-Struct-Reference#a0fefd9bd24a9b6001dd8ef4354683fe0) holds the raw errno or the raw GetLastError code.

# <a name="section_category_process_basics_async"></a> Starting without waiting

Without [fplProcessFlags_AutoWait](Process-functions#gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3) the call returns as soon as the child runs, so the own program can keep working.

[fplProcessIsRunning()](Process-functions#ga1760c1ab5049b72be675d23e2207971e) checks the state without blocking, [fplProcessWait()](Process-functions#ga1871c781bfa323e58238e85d131340e7) waits with a timeout and [fplProcessTryGetExitCode()](Process-functions#ga5a4c33b5d3ee16953fae2151079dd545) fetches the exit code once the child is done.

```c
 context = ;
context. = "myprogram";

 handle = ;
 startResult = ;
if ((&context, &handle, &startResult)) {
    while ((&handle)) {
        // ... do something else here
        (100);
    }
    int32_t exitCode = 0;
    (&handle, &exitCode);
}
(&startResult);
(&handle);
```

> **Note:** A wait without a timeout blocks until the child is done. Use
> 
> [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90)
> or zero for that on purpose only - a hanging child would block the own program forever.

# <a name="section_category_process_basics_stop"></a> Stopping a process

[fplProcessRequestStop()](Process-functions#gaec9235745bdf7d92707123590a355750) asks the child to stop and lets it clean up, [fplProcessStop()](Process-functions#ga5420235f54394865d0a85615b2c5e0cb) ends it forcefully.

```c
if (!(&handle)) {
    (&handle);
}
 stopResult = ;
(&handle, 2000, &stopResult);
(&stopResult);
(&handle);
```

> **Note:** On POSIX a graceful stop is a SIGTERM. Windows has no equivalent, so a console control event is sent instead - and that requires the child to have been started with
> 
> [fplProcessFlags_KillProcessTree](Process-functions#gga8e53070a817e98f76c346e438c418dfbaf9c201151d79a0def7220e33c42d1441)
> , otherwise it has no process group of its own to send the event to.

Stopping is not the same as releasing:
> 
> [fplProcessClose()](Process-functions#ga33693f7c2569a4c39fe19b0cd21f74d0)
> has to be called in any case.

# <a name="section_category_process_basics_flags"></a> Creation flags

[fplProcessContext::flags](fplProcessContext-Struct-Reference#add1f6394e01668a52551e667be8cc0a5) controls how the child is created:

- [fplProcessFlags_AutoWait](Process-functions#gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3) waits inside [fplProcessStart()](Process-functions#ga29aee2274bc4d7e0bf6405bb4fd88fb8).
- [fplProcessFlags_TreatNonZeroExitAsError](Process-functions#gga8e53070a817e98f76c346e438c418dfba852dfa7b7af22980615708bfb60f5eb7) makes a non-zero exit code a failure.
- [fplProcessFlags_NoWindow](Process-functions#gga8e53070a817e98f76c346e438c418dfba3328f4389044dbed9b531c8d8fd32732) starts a console program without a console window (Windows only).
- [fplProcessFlags_KillProcessTree](Process-functions#gga8e53070a817e98f76c346e438c418dfbaf9c201151d79a0def7220e33c42d1441) puts the child into a group/job of its own, so [fplProcessStop()](Process-functions#ga5420235f54394865d0a85615b2c5e0cb) ends the whole tree instead of the direct child only.
- [fplProcessFlags_Detached](Process-functions#gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64) detaches the child, so it survives the exit of the own process. On POSIX it gets its own session and is detached from the terminal, on Windows it gets no console.
- [fplProcessFlags_KillOnParentExit](Process-functions#gga8e53070a817e98f76c346e438c418dfba3ceec1033887920c3e6c13c62397bb2f) kills the child automatically when the own process exits. This works on Windows and Linux, on any other POSIX system it is not available and gets ignored with a warning.

> **Note:** [fplProcessFlags_Detached](Process-functions#gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64)
> and
> 
> [fplProcessFlags_KillOnParentExit](Process-functions#gga8e53070a817e98f76c346e438c418dfba3ceec1033887920c3e6c13c62397bb2f)
> contradict each other and are rejected as
> 
> [fplProcessResultType_InvalidArguments](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a0815d1c9e4ec5964b83ab9f2bd2067a3)
> .
