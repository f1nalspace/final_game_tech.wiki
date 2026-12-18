Stores the result of a process start/wait. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplProcessBuffer](fplProcessBuffer-Struct-Reference) | [error](#a1a487c4f23352bedb8ea6b7df4b2bf61)<br>The captured standard-error, see [fplProcessBuffer](fplProcessBuffer-Struct-Reference). |
| int32_t | [exitCode](#a1e7b42e25f5c95f42615b4f7137267f0)<br>The raw exit code from the process. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [hasExited](#ad0ab359c445e46bbd7ad49704f3969a8)<br>The process has exited normally. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isTruncated](#a722d0e3d3833d466ce9fcae2c3268788)<br>The captured text was truncated, because [fplProcessContext::maxCaptureSize](fplProcessContext-Struct-Reference#a1cc1c4f2051b9487fc45e03fa33b3b4a) was exceeded. |
| uint32_t | [nativeErrorCode](#a0fefd9bd24a9b6001dd8ef4354683fe0)<br>The raw error code from the operating system (errno or GetLastError). |
| [fplProcessBuffer](fplProcessBuffer-Struct-Reference) | [output](#a7819bef1c7092547dd9414367b7833a5)<br>The captured standard-output, see [fplProcessBuffer](fplProcessBuffer-Struct-Reference). |
| int32_t | [terminationSignal](#a76d4dde18ac35cc6c79da8424fe8fabd)<br>The signal number that has terminated the process or zero (POSIX only). |
| [fplProcessResultType](Process-functions#ga05e5eee86724cb3ab6f3a80988291e74) | [type](#ae406ecb536f3ab92788740206bfbc4c4)<br>The [fplProcessResultType](Process-functions#ga05e5eee86724cb3ab6f3a80988291e74). |

<a name="details"></a>
## Detailed Description

Stores the result of a process start/wait.

Definition at line [8179](final-platform-layer-h#l08179) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a1a487c4f23352bedb8ea6b7df4b2bf61"></a>
## error

```c
fplProcessBuffer fplProcessResult::error
```

The captured standard-error, see [fplProcessBuffer](fplProcessBuffer-Struct-Reference).

Definition at line [8183](final-platform-layer-h#l08183) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a1e7b42e25f5c95f42615b4f7137267f0"></a>
## exitCode

```c
int32_t fplProcessResult::exitCode
```

The raw exit code from the process.

Definition at line [8185](final-platform-layer-h#l08185) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad0ab359c445e46bbd7ad49704f3969a8"></a>
## hasExited

```c
fpl_b32 fplProcessResult::hasExited
```

The process has exited normally.

Definition at line [8193](final-platform-layer-h#l08193) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a722d0e3d3833d466ce9fcae2c3268788"></a>
## isTruncated

```c
fpl_b32 fplProcessResult::isTruncated
```

The captured text was truncated, because [fplProcessContext::maxCaptureSize](fplProcessContext-Struct-Reference#a1cc1c4f2051b9487fc45e03fa33b3b4a) was exceeded.

Definition at line [8195](final-platform-layer-h#l08195) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0fefd9bd24a9b6001dd8ef4354683fe0"></a>
## nativeErrorCode

```c
uint32_t fplProcessResult::nativeErrorCode
```

The raw error code from the operating system (errno or GetLastError).

Definition at line [8189](final-platform-layer-h#l08189) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7819bef1c7092547dd9414367b7833a5"></a>
## output

```c
fplProcessBuffer fplProcessResult::output
```

The captured standard-output, see [fplProcessBuffer](fplProcessBuffer-Struct-Reference).

Definition at line [8181](final-platform-layer-h#l08181) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a76d4dde18ac35cc6c79da8424fe8fabd"></a>
## terminationSignal

```c
int32_t fplProcessResult::terminationSignal
```

The signal number that has terminated the process or zero (POSIX only).

Definition at line [8187](final-platform-layer-h#l08187) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ae406ecb536f3ab92788740206bfbc4c4"></a>
## type

```c
fplProcessResultType fplProcessResult::type
```

The [fplProcessResultType](Process-functions#ga05e5eee86724cb3ab6f3a80988291e74).

Definition at line [8191](final-platform-layer-h#l08191) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
