[fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) operator overloads for C++ [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| size_t | [argumentCount](#a04709e5e07694a428da218ec722daa8f)<br>The number of arguments. |
| const char \* | [argumentLine](#aa57dff2b7e5d7ed4927f08036a9a3bd5)<br>The full argument line, ignored when [fplProcessContext::arguments](#aa38d42075341a5c39374f3f4fad75a3d) is set. |
| const char \*\* | [arguments](#aa38d42075341a5c39374f3f4fad75a3d)<br>The arguments, without the executable itself. |
| [fplProcessCaptureFlags](Process-functions#ga3d525167e125d704e1704a6deef4ebef) | [captureFlags](#a58365b0e7dc2b2677071f82921155f92)<br>The [fplProcessCaptureFlags](Process-functions#ga3d525167e125d704e1704a6deef4ebef) used for capturing/redirecting the output/error streams. |
| [fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) | [flags](#add1f6394e01668a52551e667be8cc0a5)<br>The [fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) used for creating/controlling the process. |
| [fpl_process_input_callback](Process-functions#ga91efb56dcb49f883bcdd60c7c4599e5a) \* | [inputCallback](#a7fe73f49e7c5db17c86fae587f0854f9)<br>The [fpl_process_input_callback](Process-functions#ga91efb56dcb49f883bcdd60c7c4599e5a) that provides the standard-input text, used for [fplProcessInputMode_Callback](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a33e22555140e5b78d723b378bcb9a347). |
| [fplProcessInputMode](Process-functions#ga3896b8ad8c70f9ebc374031c5d108a46) | [inputMode](#af650c4f5c12259d33106a3b4c1900b9b)<br>The [fplProcessInputMode](Process-functions#ga3896b8ad8c70f9ebc374031c5d108a46) used for the standard-input. |
| const char \* | [inputText](#a2fe849a7c7668ba3b269873f592a6eb5)<br>The text written into the standard-input, used for [fplProcessInputMode_Text](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a8649e07fc93bb3e12fc71676ca117ecb). |
| size_t | [inputTextLen](#aa906808e55bda4e71567c1404f33297d)<br>The number of characters in [fplProcessContext::inputText](#a2fe849a7c7668ba3b269873f592a6eb5) or zero for computing the length automatically. |
| size_t | [maxCaptureSize](#a1cc1c4f2051b9487fc45e03fa33b3b4a)<br>The maximum number of bytes captured per buffer or zero for no limit. |
| const char \* | [name](#a5fe625267c7c98ae22f3040221e5b6c5)<br>The filename or the path of the executable or script to run. |
| [fpl_process_output_callback](Process-functions#ga23759dcdecd8b6c96955a50853c90304) \* | [outputCallback](#a306d3aa98b385f7630458d26a0393541)<br>The [fpl_process_output_callback](Process-functions#ga23759dcdecd8b6c96955a50853c90304) that receives the redirected output/error text. |
| const char \* | [shellArgument](#aa37ac9ddb3b42638818226901ed4c679)<br>The argument that tells the shell to execute the command line or fpl_null for using the default argument ("-c" on POSIX, "/s /c" for the default shell and "/c" for a custom shell on Windows). |
| [fplProcessShellMode](Process-functions#ga73f23ec83256ffc38bfb8782237dc7dd) | [shellMode](#adf1c1ece77485ec4ae8b7eb9b423fc09)<br>The [fplProcessShellMode](Process-functions#ga73f23ec83256ffc38bfb8782237dc7dd) used for executing the command line. |
| const char \* | [shellPath](#a72c5e573672c8745c5b59472bbddbadf)<br>The path of the shell or interpreter, used for [fplProcessShellMode_Custom](Process-functions#gga73f23ec83256ffc38bfb8782237dc7ddaf8aa9a41089b6fdf76c379b86885895d) (for example "/bin/bash" or "powershell.exe"). |
| void \* | [userData](#a3933f6e2830c714fa4ec9ba96d2c0e82)<br>The user data passed through the callbacks. |
| [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) | [waitTimeout](#a60e1419155130890de0a88a82863bf8c)<br>The timeout in milliseconds for [fplProcessFlags_AutoWait](Process-functions#gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3). Use [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90) or zero for waiting indefinitely. |
| const char \* | [workDir](#a0e5df3aa70713025ec98eb258e952f93)<br>The work directory path or fpl_null for using the current directory. |

<a name="details"></a>
## Detailed Description

[fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) operator overloads for C++

Stores the start parameters for [fplProcessStart()](Process-functions#ga29aee2274bc4d7e0bf6405bb4fd88fb8).

Definition at line [8096](final-platform-layer-h#l08096) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a04709e5e07694a428da218ec722daa8f"></a>
## argumentCount

```c
size_t fplProcessContext::argumentCount
```

The number of arguments.

Definition at line [8118](final-platform-layer-h#l08118) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa57dff2b7e5d7ed4927f08036a9a3bd5"></a>
## argumentLine

```c
const char* fplProcessContext::argumentLine
```

The full argument line, ignored when [fplProcessContext::arguments](#aa38d42075341a5c39374f3f4fad75a3d) is set.

Definition at line [8100](final-platform-layer-h#l08100) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa38d42075341a5c39374f3f4fad75a3d"></a>
## arguments

```c
const char** fplProcessContext::arguments
```

The arguments, without the executable itself.

Definition at line [8102](final-platform-layer-h#l08102) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a58365b0e7dc2b2677071f82921155f92"></a>
## captureFlags

```c
fplProcessCaptureFlags fplProcessContext::captureFlags
```

The [fplProcessCaptureFlags](Process-functions#ga3d525167e125d704e1704a6deef4ebef) used for capturing/redirecting the output/error streams.

Definition at line [8124](final-platform-layer-h#l08124) of file [final_platform_layer.h](final-platform-layer-h).

<a name="add1f6394e01668a52551e667be8cc0a5"></a>
## flags

```c
fplProcessFlags fplProcessContext::flags
```

The [fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) used for creating/controlling the process.

Definition at line [8130](final-platform-layer-h#l08130) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7fe73f49e7c5db17c86fae587f0854f9"></a>
## inputCallback

```c
fpl_process_input_callback* fplProcessContext::inputCallback
```

The [fpl_process_input_callback](Process-functions#ga91efb56dcb49f883bcdd60c7c4599e5a) that provides the standard-input text, used for [fplProcessInputMode_Callback](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a33e22555140e5b78d723b378bcb9a347).

Definition at line [8114](final-platform-layer-h#l08114) of file [final_platform_layer.h](final-platform-layer-h).

<a name="af650c4f5c12259d33106a3b4c1900b9b"></a>
## inputMode

```c
fplProcessInputMode fplProcessContext::inputMode
```

The [fplProcessInputMode](Process-functions#ga3896b8ad8c70f9ebc374031c5d108a46) used for the standard-input.

Definition at line [8126](final-platform-layer-h#l08126) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a2fe849a7c7668ba3b269873f592a6eb5"></a>
## inputText

```c
const char* fplProcessContext::inputText
```

The text written into the standard-input, used for [fplProcessInputMode_Text](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a8649e07fc93bb3e12fc71676ca117ecb).

Definition at line [8110](final-platform-layer-h#l08110) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa906808e55bda4e71567c1404f33297d"></a>
## inputTextLen

```c
size_t fplProcessContext::inputTextLen
```

The number of characters in [fplProcessContext::inputText](#a2fe849a7c7668ba3b269873f592a6eb5) or zero for computing the length automatically.

Definition at line [8120](final-platform-layer-h#l08120) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a1cc1c4f2051b9487fc45e03fa33b3b4a"></a>
## maxCaptureSize

```c
size_t fplProcessContext::maxCaptureSize
```

The maximum number of bytes captured per buffer or zero for no limit.

Definition at line [8122](final-platform-layer-h#l08122) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a5fe625267c7c98ae22f3040221e5b6c5"></a>
## name

```c
const char* fplProcessContext::name
```

The filename or the path of the executable or script to run.

Definition at line [8098](final-platform-layer-h#l08098) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a306d3aa98b385f7630458d26a0393541"></a>
## outputCallback

```c
fpl_process_output_callback* fplProcessContext::outputCallback
```

The [fpl_process_output_callback](Process-functions#ga23759dcdecd8b6c96955a50853c90304) that receives the redirected output/error text.

Definition at line [8112](final-platform-layer-h#l08112) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa37ac9ddb3b42638818226901ed4c679"></a>
## shellArgument

```c
const char* fplProcessContext::shellArgument
```

The argument that tells the shell to execute the command line or fpl_null for using the default argument ("-c" on POSIX, "/s /c" for the default shell and "/c" for a custom shell on Windows).

Definition at line [8108](final-platform-layer-h#l08108) of file [final_platform_layer.h](final-platform-layer-h).

<a name="adf1c1ece77485ec4ae8b7eb9b423fc09"></a>
## shellMode

```c
fplProcessShellMode fplProcessContext::shellMode
```

The [fplProcessShellMode](Process-functions#ga73f23ec83256ffc38bfb8782237dc7dd) used for executing the command line.

Definition at line [8128](final-platform-layer-h#l08128) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a72c5e573672c8745c5b59472bbddbadf"></a>
## shellPath

```c
const char* fplProcessContext::shellPath
```

The path of the shell or interpreter, used for [fplProcessShellMode_Custom](Process-functions#gga73f23ec83256ffc38bfb8782237dc7ddaf8aa9a41089b6fdf76c379b86885895d) (for example "/bin/bash" or "powershell.exe").

Definition at line [8106](final-platform-layer-h#l08106) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3933f6e2830c714fa4ec9ba96d2c0e82"></a>
## userData

```c
void* fplProcessContext::userData
```

The user data passed through the callbacks.

Definition at line [8116](final-platform-layer-h#l08116) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a60e1419155130890de0a88a82863bf8c"></a>
## waitTimeout

```c
fplTimeoutValue fplProcessContext::waitTimeout
```

The timeout in milliseconds for [fplProcessFlags_AutoWait](Process-functions#gga8e53070a817e98f76c346e438c418dfbad43bbd85fc105c3a90342ddf85fb31f3). Use [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90) or zero for waiting indefinitely.

Definition at line [8132](final-platform-layer-h#l08132) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0e5df3aa70713025ec98eb258e952f93"></a>
## workDir

```c
const char* fplProcessContext::workDir
```

The work directory path or fpl_null for using the current directory.

Definition at line [8104](final-platform-layer-h#l08104) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
