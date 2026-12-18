This category contains functions for starting and controlling child processes. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [fplInternalProcessHandle](fplInternalProcessHandle-Union-Reference)<br>A union containing the internal process handle for any platform. [More...](fplInternalProcessHandle-Union-Reference#details) |
| struct | [fplProcessBuffer](fplProcessBuffer-Struct-Reference)<br>Stores a captured text block, allocated by FPL and released by [fplProcessFreeResult()](#gae4c9cd46e8d4b2c41875d7ee6a0bd23f). [More...](fplProcessBuffer-Struct-Reference#details) |
| struct | [fplProcessContext](fplProcessContext-Struct-Reference)<br>[fplProcessFlags](#ga8e53070a817e98f76c346e438c418dfb) operator overloads for C++ [More...](fplProcessContext-Struct-Reference#details) |
| struct | [fplProcessHandle](fplProcessHandle-Struct-Reference)<br>The process handle structure. [More...](fplProcessHandle-Struct-Reference#details) |
| struct | [fplProcessResult](fplProcessResult-Struct-Reference)<br>Stores the result of a process start/wait. [More...](fplProcessResult-Struct-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_FUNC_PROCESS_INPUT](#ga932fbd41802d7d1ce73152dec9e77a65)(name)<br>Defines a prototype for a function that provides the standard-input text for a process. |
| #define | [FPL_FUNC_PROCESS_OUTPUT](#ga5ad30ebdab751de199abb6ec5ddfa5a9)(name)<br>Defines a prototype for a function that receives redirected output/error text from a process. |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef size_t | [fpl_process_input_callback](#ga91efb56dcb49f883bcdd60c7c4599e5a)(const [fplProcessHandle](fplProcessHandle-Struct-Reference) \*process, char \*targetBuffer, const size_t maxTargetBufferLen, void \*userData)<br>A callback that provides the standard-input text of a process, see [fplProcessContext::inputCallback](fplProcessContext-Struct-Reference#a7fe73f49e7c5db17c86fae587f0854f9). |
| typedef void | [fpl_process_output_callback](#ga23759dcdecd8b6c96955a50853c90304)(const [fplProcessHandle](fplProcessHandle-Struct-Reference) \*process, const [fplProcessStreamType](#gac19e35adbcddda067e37d74ce21a4b53) stream, const char \*text, const size_t textLen, void \*userData)<br>A callback that receives the redirected output/error text of a process, see [fplProcessContext::outputCallback](fplProcessContext-Struct-Reference#a306d3aa98b385f7630458d26a0393541). |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplProcessCaptureFlags](#ga3d525167e125d704e1704a6deef4ebef) { <br> [fplProcessCaptureFlags_None](#gga3d525167e125d704e1704a6deef4ebefa6f3253410534b3723667b5a00f182245) , [fplProcessCaptureFlags_Output](#gga3d525167e125d704e1704a6deef4ebefaf1bc4f25662e54dda57f02f406f37b9f) , [fplProcessCaptureFlags_Error](#gga3d525167e125d704e1704a6deef4ebefa8d6024070a748a1eec4f2c9b44f0c998) , [fplProcessCaptureFlags_ToBuffer](#gga3d525167e125d704e1704a6deef4ebefa7ded283b9c687c219f6650f056e609f7) , <br> [fplProcessCaptureFlags_ToCallback](#gga3d525167e125d704e1704a6deef4ebefa7fa72b70e22a63eda34d6920a9ce436e) , [fplProcessCaptureFlags_Merged](#gga3d525167e125d704e1704a6deef4ebefab4d5e5a4007ae8ca4ab636f75605b682) , [fplProcessCaptureFlags_Both](#gga3d525167e125d704e1704a6deef4ebefa9c22bb78a580a421dd1bff3805808a40) , [fplProcessCaptureFlags_CaptureOutput](#gga3d525167e125d704e1704a6deef4ebefa58666ae1b18019ee79ada9d82c7262f9) , <br> [fplProcessCaptureFlags_CaptureError](#gga3d525167e125d704e1704a6deef4ebefafc558014e54617129e2ed1df954bb73f) , [fplProcessCaptureFlags_CaptureSeparate](#gga3d525167e125d704e1704a6deef4ebefaaaf4bb42f72e5e2edfc5c96129cdcaf4) , [fplProcessCaptureFlags_CaptureBoth](#gga3d525167e125d704e1704a6deef4ebefa51298e32d2aba249a2d60274d013b857) , [fplProcessCaptureFlags_RedirectOutput](#gga3d525167e125d704e1704a6deef4ebefae8c13d6ccf5bb310f56f98a1b602d860) , <br> [fplProcessCaptureFlags_RedirectError](#gga3d525167e125d704e1704a6deef4ebefa6bf967484b89c3cc33c669c45cb22a41) , [fplProcessCaptureFlags_RedirectBoth](#gga3d525167e125d704e1704a6deef4ebefadf1ae4503d5bbf1fe33831e13fc6c957) <br> }<br>An enumeration of capture/redirect flags for the output/error streams. [More...](#ga3d525167e125d704e1704a6deef4ebef) |
| enum | [fplProcessFlags](#ga8e53070a817e98f76c346e438c418dfb) { <br> [fplProcessFlags_None](#gga8e53070a817e98f76c346e438c418dfbae58d03a8ffef6aa38827bff5ccbc29aa) , [fplProcessFlags_AutoWait](#gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3) , [fplProcessFlags_NoWindow](#gga8e53070a817e98f76c346e438c418dfba3328f4389044dbed9b531c8d8fd32732) , [fplProcessFlags_Detached](#gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64) , <br> [fplProcessFlags_KillProcessTree](#gga8e53070a817e98f76c346e438c418dfbaf9c201151d79a0def7220e33c42d1441) , [fplProcessFlags_KillOnParentExit](#gga8e53070a817e98f76c346e438c418dfba3ceec1033887920c3e6c13c62397bb2f) , [fplProcessFlags_LineBuffered](#gga8e53070a817e98f76c346e438c418dfba2994a1848de6582503c395699f3464d0) , [fplProcessFlags_TreatNonZeroExitAsError](#gga8e53070a817e98f76c346e438c418dfba852dfa7b7af22980615708bfb60f5eb7) , <br> [fplProcessFlags_NoTerminal](#gga8e53070a817e98f76c346e438c418dfba930a2cd43237dbc838c3cfe081af848d) <br> }<br>An enumeration of process creation/control flags. [More...](#ga8e53070a817e98f76c346e438c418dfb) |
| enum | [fplProcessInputMode](#ga3896b8ad8c70f9ebc374031c5d108a46) { <br> [fplProcessInputMode_Inherit](#gga3896b8ad8c70f9ebc374031c5d108a46a9731ebcc13a39483a3a69d1a23e8ef12) , [fplProcessInputMode_None](#gga3896b8ad8c70f9ebc374031c5d108a46a9d03796f8695f1cc6039f27e5d9392db) , [fplProcessInputMode_Text](#gga3896b8ad8c70f9ebc374031c5d108a46a8649e07fc93bb3e12fc71676ca117ecb) , [fplProcessInputMode_Callback](#gga3896b8ad8c70f9ebc374031c5d108a46a33e22555140e5b78d723b378bcb9a347) , <br> [fplProcessInputMode_Stream](#gga3896b8ad8c70f9ebc374031c5d108a46acd4d470303ac7a7fc4ffadcefbe6db46) <br> }<br>[fplProcessCaptureFlags](#ga3d525167e125d704e1704a6deef4ebef) operator overloads for C++ [More...](#ga3896b8ad8c70f9ebc374031c5d108a46) |
| enum | [fplProcessResultType](#ga05e5eee86724cb3ab6f3a80988291e74) { <br> [fplProcessResultType_Unknown](#gga05e5eee86724cb3ab6f3a80988291e74a0059242fa9204f752499ea68be71a390) , [fplProcessResultType_Success](#gga05e5eee86724cb3ab6f3a80988291e74a13aa0af88b9a3b17f14fb2935df6ef42) , [fplProcessResultType_InvalidArguments](#gga05e5eee86724cb3ab6f3a80988291e74a0815d1c9e4ec5964b83ab9f2bd2067a3) , [fplProcessResultType_NotFound](#gga05e5eee86724cb3ab6f3a80988291e74a9c154f8c418da3fa7db1445140f3f37b) , <br> [fplProcessResultType_AccessDenied](#gga05e5eee86724cb3ab6f3a80988291e74a79eecc65b194cd2aea730727e464bdbf) , [fplProcessResultType_FailedToStart](#gga05e5eee86724cb3ab6f3a80988291e74a33233098ae7e147c80cd4c855f7f91fd) , [fplProcessResultType_FailedWithExitCode](#gga05e5eee86724cb3ab6f3a80988291e74a1b6daa26f2f1521b4656fc7e3adfa6f7) , [fplProcessResultType_Terminated](#gga05e5eee86724cb3ab6f3a80988291e74a812b7165995ff91760563fb3fa71dd6f) , <br> [fplProcessResultType_Timeout](#gga05e5eee86724cb3ab6f3a80988291e74a718a89603093e606ff2f195a0913885c) , [fplProcessResultType_OutOfMemory](#gga05e5eee86724cb3ab6f3a80988291e74aebae64f83c9968e805583dd6522a9517) , [fplProcessResultType_NotImplemented](#gga05e5eee86724cb3ab6f3a80988291e74a69f6a4ece980fa9449b6a12fe53578e4) <br> }<br>An enumeration of process result types. [More...](#ga05e5eee86724cb3ab6f3a80988291e74) |
| enum | [fplProcessShellMode](#ga73f23ec83256ffc38bfb8782237dc7dd) { [fplProcessShellMode_None](#gga73f23ec83256ffc38bfb8782237dc7ddac403889269a57951837dc3690384b6f7) , [fplProcessShellMode_Default](#gga73f23ec83256ffc38bfb8782237dc7ddabf23ecddbb80cc09c5fd0f984da540fb) , [fplProcessShellMode_Custom](#gga73f23ec83256ffc38bfb8782237dc7ddaf8aa9a41089b6fdf76c379b86885895d) }<br>An enumeration of shell execution modes. [More...](#ga73f23ec83256ffc38bfb8782237dc7dd) |
| enum | [fplProcessStreamType](#gac19e35adbcddda067e37d74ce21a4b53) { [fplProcessStreamType_None](#ggac19e35adbcddda067e37d74ce21a4b53a4ddc7ebb64c0ef5bc4b4a4b5b5002bf5) , [fplProcessStreamType_Output](#ggac19e35adbcddda067e37d74ce21a4b53abce1e0825ada681eb0f5a30f095d1030) , [fplProcessStreamType_Error](#ggac19e35adbcddda067e37d74ce21a4b53a53aa52d040a2743d45c69d084c27cc69) }<br>An enumeration of process stream types. [More...](#gac19e35adbcddda067e37d74ce21a4b53) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplProcessClose](#ga33693f7c2569a4c39fe19b0cd21f74d0) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle)<br>Releases all resources of the specified process handle and resets it to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplProcessCloseInput](#ga00b313362ddef2f8cdb850aa8262a95d) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle)<br>Closes the standard-input of the process, so the process gets an end-of-file. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplProcessFreeResult](#gae4c9cd46e8d4b2c41875d7ee6a0bd23f) ([fplProcessResult](fplProcessResult-Struct-Reference) \*result)<br>Releases the captured buffers from the specified result and resets it to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplProcessGetCurrentId](#gab8177d37ee8c1f7e84b238eee4ba90b3) (void)<br>Gets the id of the current process. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessIsRunning](#ga1760c1ab5049b72be675d23e2207971e) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle)<br>Is the specified process still running? |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessRequestStop](#gaec9235745bdf7d92707123590a355750) (const [fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle)<br>Asks the specified process to stop gracefully. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessStart](#ga29aee2274bc4d7e0bf6405bb4fd88fb8) (const [fplProcessContext](fplProcessContext-Struct-Reference) \*context, [fplProcessHandle](fplProcessHandle-Struct-Reference) \*outHandle, [fplProcessResult](fplProcessResult-Struct-Reference) \*outResult)<br>Starts a process with the specified context. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessStop](#ga5420235f54394865d0a85615b2c5e0cb) (const [fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle)<br>Tries to forcefully stop the process from the specified handle. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessTryGetExitCode](#ga5a4c33b5d3ee16953fae2151079dd545) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle, int32_t \*outExitCode)<br>Gets the exit code from the specified process, when it has exited already. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessUpdate](#ga018b40b4d4d3e509ee96e1c45534f48b) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle)<br>Pumps the redirected streams of the specified process, without blocking. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplProcessWait](#ga1871c781bfa323e58238e85d131340e7) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout, [fplProcessResult](fplProcessResult-Struct-Reference) \*outResult)<br>Waits for the specified process to be terminated, while pumping the redirected streams. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplProcessWriteInput](#ga6b59d78ce84b76c5942d259f84368435) ([fplProcessHandle](fplProcessHandle-Struct-Reference) \*handle, const char \*text, const size_t textLen)<br>Writes the specified text into the standard-input of the process. |

<a name="details"></a>
## Detailed Description

This category contains functions for starting and controlling child processes.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga932fbd41802d7d1ce73152dec9e77a65"></a>
## FPL_FUNC_PROCESS_INPUT

```c
#define FPL_FUNC_PROCESS_INPUT ( name)
```

Defines a prototype for a function that provides the standard-input text for a process.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | name | The name of the function. |

Definition at line [7984](final-platform-layer-h#l07984) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga5ad30ebdab751de199abb6ec5ddfa5a9"></a>
## FPL_FUNC_PROCESS_OUTPUT

```c
#define FPL_FUNC_PROCESS_OUTPUT ( name)
```

Defines a prototype for a function that receives redirected output/error text from a process.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | name | The name of the function. |

Definition at line [7964](final-platform-layer-h#l07964) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="ga91efb56dcb49f883bcdd60c7c4599e5a"></a>
## fpl_process_input_callback

```c
typedef size_t fpl_process_input_callback(const fplProcessHandle *process, char *targetBuffer, const size_t maxTargetBufferLen, void *userData)
```

A callback that provides the standard-input text of a process, see [fplProcessContext::inputCallback](fplProcessContext-Struct-Reference#a7fe73f49e7c5db17c86fae587f0854f9).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | process | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |
| \[out\] | targetBuffer | The target buffer to write the next input chunk into. |
| \[in\] | maxTargetBufferLen | The maximum number of characters the target buffer can hold. |
| \[in\] | userData | Reference to the opaque user data from [fplProcessContext::userData](fplProcessContext-Struct-Reference#a3933f6e2830c714fa4ec9ba96d2c0e82). |

> **Returns:** Returns the number of characters written into the target buffer or zero for closing the standard-input.

Definition at line [7995](final-platform-layer-h#l07995) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga23759dcdecd8b6c96955a50853c90304"></a>
## fpl_process_output_callback

```c
typedef void fpl_process_output_callback(const fplProcessHandle *process, const fplProcessStreamType stream, const char *text, const size_t textLen, void *userData)
```

A callback that receives the redirected output/error text of a process, see [fplProcessContext::outputCallback](fplProcessContext-Struct-Reference#a306d3aa98b385f7630458d26a0393541).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | process | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |
| \[in\] | stream | The [fplProcessStreamType](#gac19e35adbcddda067e37d74ce21a4b53) the text was read from. |
| \[in\] | text | The null-terminated text that was read. |
| \[in\] | textLen | The number of characters, without the null-terminator. |
| \[in\] | userData | Reference to the opaque user data from [fplProcessContext::userData](fplProcessContext-Struct-Reference#a3933f6e2830c714fa4ec9ba96d2c0e82). |

> **Note:** The text is only valid for the duration of the call, copy it when you need to keep it.

The callback is called from the thread that calls
> 
> [fplProcessWait()](#ga1871c781bfa323e58238e85d131340e7)
> or
> 
> [fplProcessUpdate()](#ga018b40b4d4d3e509ee96e1c45534f48b)
> , never from a thread of its own.

Definition at line [7977](final-platform-layer-h#l07977) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga3d525167e125d704e1704a6deef4ebef"></a>
## fplProcessCaptureFlags

```c
enum fplProcessCaptureFlags
```

An enumeration of capture/redirect flags for the output/error streams.

| Name | Description |
|---|---|
| <a name="gga3d525167e125d704e1704a6deef4ebefa6f3253410534b3723667b5a00f182245"></a>fplProcessCaptureFlags_None | Do not capture anything, the child process inherits the streams of the parent process. |
| <a name="gga3d525167e125d704e1704a6deef4ebefaf1bc4f25662e54dda57f02f406f37b9f"></a>fplProcessCaptureFlags_Output | Capture the standard-output stream. |
| <a name="gga3d525167e125d704e1704a6deef4ebefa8d6024070a748a1eec4f2c9b44f0c998"></a>fplProcessCaptureFlags_Error | Capture the standard-error stream. |
| <a name="gga3d525167e125d704e1704a6deef4ebefa7ded283b9c687c219f6650f056e609f7"></a>fplProcessCaptureFlags_ToBuffer | Store the captured text in the buffers of [fplProcessResult](fplProcessResult-Struct-Reference). |
| <a name="gga3d525167e125d704e1704a6deef4ebefa7fa72b70e22a63eda34d6920a9ce436e"></a>fplProcessCaptureFlags_ToCallback | Push the captured text into the [fpl_process_output_callback](#ga23759dcdecd8b6c96955a50853c90304). |
| <a name="gga3d525167e125d704e1704a6deef4ebefab4d5e5a4007ae8ca4ab636f75605b682"></a>fplProcessCaptureFlags_Merged | Merge the error stream into the output stream, the same as "2&gt;&amp;1". |
| <a name="gga3d525167e125d704e1704a6deef4ebefa9c22bb78a580a421dd1bff3805808a40"></a>fplProcessCaptureFlags_Both | Both the output and the error stream. |
| <a name="gga3d525167e125d704e1704a6deef4ebefa58666ae1b18019ee79ada9d82c7262f9"></a>fplProcessCaptureFlags_CaptureOutput | Capture only the output stream into the output buffer of the result. |
| <a name="gga3d525167e125d704e1704a6deef4ebefafc558014e54617129e2ed1df954bb73f"></a>fplProcessCaptureFlags_CaptureError | Capture only the error stream into the error buffer of the result. |
| <a name="gga3d525167e125d704e1704a6deef4ebefaaaf4bb42f72e5e2edfc5c96129cdcaf4"></a>fplProcessCaptureFlags_CaptureSeparate | Capture the output stream into the output buffer and the error stream into the error buffer of the result. Only the order inside one stream is kept, not the order between the two. |
| <a name="gga3d525167e125d704e1704a6deef4ebefa51298e32d2aba249a2d60274d013b857"></a>fplProcessCaptureFlags_CaptureBoth | Capture both streams merged into the output buffer of the result. |
| <a name="gga3d525167e125d704e1704a6deef4ebefae8c13d6ccf5bb310f56f98a1b602d860"></a>fplProcessCaptureFlags_RedirectOutput | Redirect only the output stream to the output callback. |
| <a name="gga3d525167e125d704e1704a6deef4ebefa6bf967484b89c3cc33c669c45cb22a41"></a>fplProcessCaptureFlags_RedirectError | Redirect only the error stream to the output callback. |
| <a name="gga3d525167e125d704e1704a6deef4ebefadf1ae4503d5bbf1fe33831e13fc6c957"></a>fplProcessCaptureFlags_RedirectBoth | Redirect both streams merged to the output callback. |

Definition at line [8001](final-platform-layer-h#l08001) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga8e53070a817e98f76c346e438c418dfb"></a>
## fplProcessFlags

```c
enum fplProcessFlags
```

An enumeration of process creation/control flags.

| Name | Description |
|---|---|
| <a name="gga8e53070a817e98f76c346e438c418dfbae58d03a8ffef6aa38827bff5ccbc29aa"></a>fplProcessFlags_None | No flags. |
| <a name="gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3"></a>fplProcessFlags_AutoWait | Wait for the process to be terminated, before returning from [fplProcessStart()](#ga29aee2274bc4d7e0bf6405bb4fd88fb8). |
| <a name="gga8e53070a817e98f76c346e438c418dfba3328f4389044dbed9b531c8d8fd32732"></a>fplProcessFlags_NoWindow | Do not create a console window for the child process (Windows only). Has no effect together with [fplProcessFlags_Detached](#gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64). |
| <a name="gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64"></a>fplProcessFlags_Detached | Detach the child process, so it survives the exit of the parent process. On Windows the child gets no console, on POSIX it gets its own session and is detached from the terminal. |
| <a name="gga8e53070a817e98f76c346e438c418dfbaf9c201151d79a0def7220e33c42d1441"></a>fplProcessFlags_KillProcessTree | Stop the entire process tree instead of the direct child process only. |
| <a name="gga8e53070a817e98f76c346e438c418dfba3ceec1033887920c3e6c13c62397bb2f"></a>fplProcessFlags_KillOnParentExit | Kill the child process automatically, when the parent process exits. Cannot be combined with [fplProcessFlags_Detached](#gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64) and is supported on Windows and Linux only. |
| <a name="gga8e53070a817e98f76c346e438c418dfba2994a1848de6582503c395699f3464d0"></a>fplProcessFlags_LineBuffered | Push the redirected text into the [fpl_process_output_callback](#ga23759dcdecd8b6c96955a50853c90304) as complete lines only. Has no effect on the captured buffers. |
| <a name="gga8e53070a817e98f76c346e438c418dfba852dfa7b7af22980615708bfb60f5eb7"></a>fplProcessFlags_TreatNonZeroExitAsError | Report a non-zero exit code as [fplProcessResultType_FailedWithExitCode](#gga05e5eee86724cb3ab6f3a80988291e74a1b6daa26f2f1521b4656fc7e3adfa6f7). |
| <a name="gga8e53070a817e98f76c346e438c418dfba930a2cd43237dbc838c3cfe081af848d"></a>fplProcessFlags_NoTerminal | Start the child without a controlling terminal (POSIX only), so a prompt it opens on /dev/tty fails right away instead of waiting in the terminal the parent was started from. The child gets a session of its own the way [fplProcessFlags_Detached](#gga8e53070a817e98f76c346e438c418dfba2e75efef78693c964e935ef408b34f64) gives it one, and stays everything else a child is: captured, waited for, stopped and killed on parent exit. Has no effect on Windows, which has no /dev/tty. |

Definition at line [8069](final-platform-layer-h#l08069) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga3896b8ad8c70f9ebc374031c5d108a46"></a>
## fplProcessInputMode

```c
enum fplProcessInputMode
```

[fplProcessCaptureFlags](#ga3d525167e125d704e1704a6deef4ebef) operator overloads for C++

An enumeration of standard-input modes.

| Name | Description |
|---|---|
| <a name="gga3896b8ad8c70f9ebc374031c5d108a46a9731ebcc13a39483a3a69d1a23e8ef12"></a>fplProcessInputMode_Inherit | The child process inherits the standard-input of the parent process. |
| <a name="gga3896b8ad8c70f9ebc374031c5d108a46a9d03796f8695f1cc6039f27e5d9392db"></a>fplProcessInputMode_None | The child process gets an immediate end-of-file on the standard-input. |
| <a name="gga3896b8ad8c70f9ebc374031c5d108a46a8649e07fc93bb3e12fc71676ca117ecb"></a>fplProcessInputMode_Text | Write the text from [fplProcessContext::inputText](fplProcessContext-Struct-Reference#a2fe849a7c7668ba3b269873f592a6eb5) into the standard-input and close it afterwards. |
| <a name="gga3896b8ad8c70f9ebc374031c5d108a46a33e22555140e5b78d723b378bcb9a347"></a>fplProcessInputMode_Callback | Pull the standard-input in chunks from the [fpl_process_input_callback](#ga91efb56dcb49f883bcdd60c7c4599e5a), until it returns zero. |
| <a name="gga3896b8ad8c70f9ebc374031c5d108a46acd4d470303ac7a7fc4ffadcefbe6db46"></a>fplProcessInputMode_Stream | Keep the standard-input open, so the caller can write into it with [fplProcessWriteInput()](#ga6b59d78ce84b76c5942d259f84368435). |

Definition at line [8039](final-platform-layer-h#l08039) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga05e5eee86724cb3ab6f3a80988291e74"></a>
## fplProcessResultType

```c
enum fplProcessResultType
```

An enumeration of process result types.

| Name | Description |
|---|---|
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a0059242fa9204f752499ea68be71a390"></a>fplProcessResultType_Unknown | Unknown result or error. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a13aa0af88b9a3b17f14fb2935df6ef42"></a>fplProcessResultType_Success | The process was started and has exited normally, regardless of the exit code. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a0815d1c9e4ec5964b83ab9f2bd2067a3"></a>fplProcessResultType_InvalidArguments | Any argument passed to a fplProcess\* function is invalid (not the arguments of the process!). |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a9c154f8c418da3fa7db1445140f3f37b"></a>fplProcessResultType_NotFound | The executable or script was not found. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a79eecc65b194cd2aea730727e464bdbf"></a>fplProcessResultType_AccessDenied | The executable or script is not allowed to be executed. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a33233098ae7e147c80cd4c855f7f91fd"></a>fplProcessResultType_FailedToStart | The process failed to start. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a1b6daa26f2f1521b4656fc7e3adfa6f7"></a>fplProcessResultType_FailedWithExitCode | The process exited with a non-zero exit code and [fplProcessFlags_TreatNonZeroExitAsError](#gga8e53070a817e98f76c346e438c418dfba852dfa7b7af22980615708bfb60f5eb7) was set. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a812b7165995ff91760563fb3fa71dd6f"></a>fplProcessResultType_Terminated | The process was terminated by a signal (POSIX only). |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a718a89603093e606ff2f195a0913885c"></a>fplProcessResultType_Timeout | The process did not exit within the timeout. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74aebae64f83c9968e805583dd6522a9517"></a>fplProcessResultType_OutOfMemory | Not enough memory available. |
| <a name="gga05e5eee86724cb3ab6f3a80988291e74a69f6a4ece980fa9449b6a12fe53578e4"></a>fplProcessResultType_NotImplemented | The function is not implemented on this platform. |

Definition at line [8139](final-platform-layer-h#l08139) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga73f23ec83256ffc38bfb8782237dc7dd"></a>
## fplProcessShellMode

```c
enum fplProcessShellMode
```

An enumeration of shell execution modes.

| Name | Description |
|---|---|
| <a name="gga73f23ec83256ffc38bfb8782237dc7ddac403889269a57951837dc3690384b6f7"></a>fplProcessShellMode_None | Execute the process directly, without any shell. |
| <a name="gga73f23ec83256ffc38bfb8782237dc7ddabf23ecddbb80cc09c5fd0f984da540fb"></a>fplProcessShellMode_Default | Execute the command line through the default system shell (the ComSpec of the environment or cmd.exe on Windows, /bin/sh on POSIX). |
| <a name="gga73f23ec83256ffc38bfb8782237dc7ddaf8aa9a41089b6fdf76c379b86885895d"></a>fplProcessShellMode_Custom | Execute the command line through the shell or interpreter from [fplProcessContext::shellPath](fplProcessContext-Struct-Reference#a72c5e573672c8745c5b59472bbddbadf). |

Definition at line [8056](final-platform-layer-h#l08056) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gac19e35adbcddda067e37d74ce21a4b53"></a>
## fplProcessStreamType

```c
enum fplProcessStreamType
```

An enumeration of process stream types.

| Name | Description |
|---|---|
| <a name="ggac19e35adbcddda067e37d74ce21a4b53a4ddc7ebb64c0ef5bc4b4a4b5b5002bf5"></a>fplProcessStreamType_None | No stream. |
| <a name="ggac19e35adbcddda067e37d74ce21a4b53abce1e0825ada681eb0f5a30f095d1030"></a>fplProcessStreamType_Output | The standard-output stream. |
| <a name="ggac19e35adbcddda067e37d74ce21a4b53a53aa52d040a2743d45c69d084c27cc69"></a>fplProcessStreamType_Error | The standard-error stream. |

Definition at line [7950](final-platform-layer-h#l07950) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga33693f7c2569a4c39fe19b0cd21f74d0"></a>
## fplProcessClose()

```c
fpl_platform_api void fplProcessClose ( fplProcessHandle * handle)
```

Releases all resources of the specified process handle and resets it to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |

> **Note:** This does not stop the process, it just releases the resources of the handle.

On POSIX the exit status of a still running process cannot be collected anymore after this call.

<a name="ga00b313362ddef2f8cdb850aa8262a95d"></a>
## fplProcessCloseInput()

```c
fpl_platform_api void fplProcessCloseInput ( fplProcessHandle * handle)
```

Closes the standard-input of the process, so the process gets an end-of-file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |

<a name="gae4c9cd46e8d4b2c41875d7ee6a0bd23f"></a>
## fplProcessFreeResult()

```c
fpl_common_api void fplProcessFreeResult ( fplProcessResult * result)
```

Releases the captured buffers from the specified result and resets it to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | result | Reference to the process result [fplProcessResult](fplProcessResult-Struct-Reference). |

<a name="gab8177d37ee8c1f7e84b238eee4ba90b3"></a>
## fplProcessGetCurrentId()

```c
fpl_platform_api uint64_t fplProcessGetCurrentId ( void )
```

Gets the id of the current process.

> **Returns:** Returns the id of the current process.

<a name="ga1760c1ab5049b72be675d23e2207971e"></a>
## fplProcessIsRunning()

```c
fpl_platform_api bool fplProcessIsRunning ( fplProcessHandle * handle)
```

Is the specified process still running?

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |

> **Returns:** Returns true when the process is still running, false otherwise.

> **Note:** This does not read from any redirected stream. When streams are captured, call
> 
> [fplProcessUpdate()](#ga018b40b4d4d3e509ee96e1c45534f48b)
> in the same loop, otherwise the process blocks as soon as it has filled the pipe buffer.

<a name="gaec9235745bdf7d92707123590a355750"></a>
## fplProcessRequestStop()

```c
fpl_platform_api bool fplProcessRequestStop ( const fplProcessHandle * handle)
```

Asks the specified process to stop gracefully.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |

> **Returns:** Returns true when the request was sent, false otherwise.

> **Note:** On POSIX this sends a SIGTERM. Windows has no equivalent, so a console control event is sent instead, which requires
> 
> [fplProcessFlags_KillProcessTree](#gga8e53070a817e98f76c346e438c418dfbaf9c201151d79a0def7220e33c42d1441)
> to be set.

On Windows the control event only reaches processes on the console of the caller, so the calling process needs a console: without one, e.g. in a GUI application, the request fails.

On Windows the control event only reaches a child that is already attached to the console, so it must not be sent right after
> 
> [fplProcessStart](#ga29aee2274bc4d7e0bf6405bb4fd88fb8)
> . A child that is not attached yet either never sees the event and keeps running, or it is ended while it is still initializing with 0xC0000142 (STATUS_DLL_INIT_FAILED) instead of the control-event exit code, and Windows shows an error dialog that keeps it alive until somebody closes it. Ask for a stop only once the child runs, for example after its first output.

<a name="ga29aee2274bc4d7e0bf6405bb4fd88fb8"></a>
## fplProcessStart()

```c
fpl_platform_api bool fplProcessStart ( const fplProcessContext * context, fplProcessHandle * outHandle, fplProcessResult * outResult )
```

Starts a process with the specified context.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | context | Reference to the process context [fplProcessContext](fplProcessContext-Struct-Reference). |
| \[out\] | outHandle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |
| \[out\] | outResult | Reference to the process result [fplProcessResult](fplProcessResult-Struct-Reference) or fpl_null when the result is not needed. |

> **Returns:** Returns true when the process was started, false otherwise.

> **Note:** The handle must be released with
> 
> [fplProcessClose()](#ga33693f7c2569a4c39fe19b0cd21f74d0)
> , even when the process has exited already.

The captured buffers in the result must be released with
> 
> [fplProcessFreeResult()](#gae4c9cd46e8d4b2c41875d7ee6a0bd23f)
> .

Without a shell mode, a
> 
> [fplProcessContext::name](fplProcessContext-Struct-Reference#a5fe625267c7c98ae22f3040221e5b6c5)
> without any path separator is searched in the PATH of the environment.

A shell mode composes exactly one command line:
> 
> [fplProcessContext::name](fplProcessContext-Struct-Reference#a5fe625267c7c98ae22f3040221e5b6c5)
> and
> 
> [fplProcessContext::argumentLine](fplProcessContext-Struct-Reference#aa57dff2b7e5d7ed4927f08036a9a3bd5)
> are taken over unchanged, so both may use shell syntax or be the source code of an interpreter, while the entries of
> 
> [fplProcessContext::arguments](fplProcessContext-Struct-Reference#aa38d42075341a5c39374f3f4fad75a3d)
> are quoted. A program path containing spaces has to be quoted by the caller in that case.

<a name="ga5420235f54394865d0a85615b2c5e0cb"></a>
## fplProcessStop()

```c
fpl_platform_api bool fplProcessStop ( const fplProcessHandle * handle)
```

Tries to forcefully stop the process from the specified handle.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |

> **Returns:** Returns true when the process was stopped, false otherwise.

<a name="ga5a4c33b5d3ee16953fae2151079dd545"></a>
## fplProcessTryGetExitCode()

```c
fpl_platform_api bool fplProcessTryGetExitCode ( fplProcessHandle * handle, int32_t * outExitCode )
```

Gets the exit code from the specified process, when it has exited already.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |
| \[out\] | outExitCode | Reference to the exit code. |

> **Returns:** Returns true when the process has exited and the exit code was written, false otherwise.

<a name="ga018b40b4d4d3e509ee96e1c45534f48b"></a>
## fplProcessUpdate()

```c
fpl_platform_api bool fplProcessUpdate ( fplProcessHandle * handle)
```

Pumps the redirected streams of the specified process, without blocking.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |

> **Returns:** Returns true when at least one stream is still open, false otherwise.

> **Note:** Any
> 
> [fpl_process_output_callback](#ga23759dcdecd8b6c96955a50853c90304)
> is called from the thread that calls this function.

<a name="ga1871c781bfa323e58238e85d131340e7"></a>
## fplProcessWait()

```c
fpl_platform_api bool fplProcessWait ( fplProcessHandle * handle, const fplTimeoutValue timeout, fplProcessResult * outResult )
```

Waits for the specified process to be terminated, while pumping the redirected streams.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |
| \[in\] | timeout | The timeout in milliseconds. Use [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90) or zero for waiting indefinitely. |
| \[out\] | outResult | Reference to the process result [fplProcessResult](fplProcessResult-Struct-Reference) or fpl_null when the result is not needed. |

> **Returns:** Returns true when the process has exited, false when the timeout was exceeded or the wait has failed.

> **Note:** Use
> 
> [fplProcessIsRunning()](#ga1760c1ab5049b72be675d23e2207971e)
> when you just want to check the state without blocking.

<a name="ga6b59d78ce84b76c5942d259f84368435"></a>
## fplProcessWriteInput()

```c
fpl_platform_api size_t fplProcessWriteInput ( fplProcessHandle * handle, const char * text, const size_t textLen )
```

Writes the specified text into the standard-input of the process.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the process handle [fplProcessHandle](fplProcessHandle-Struct-Reference). |
| \[in\] | text | The text to write into the standard-input. |
| \[in\] | textLen | The number of characters or zero for computing the length automatically. |

> **Returns:** Returns the number of characters written.

> **Note:** This requires
> 
> [fplProcessInputMode_Stream](#gga3896b8ad8c70f9ebc374031c5d108a46acd4d470303ac7a7fc4ffadcefbe6db46)
> .
