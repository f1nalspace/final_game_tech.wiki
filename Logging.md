This category contains functions and types for controlling logging output. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplLogSettings](fplLogSettings-Struct-Reference)<br>Stores log settings. [More...](fplLogSettings-Struct-Reference#details) |
| struct | [fplLogWriter](fplLogWriter-Struct-Reference)<br>Stores log writer settings. [More...](fplLogWriter-Struct-Reference#details) |
| struct | [fplLogWriterConsole](fplLogWriterConsole-Struct-Reference)<br>Log writer flags enumeration operators. [More...](fplLogWriterConsole-Struct-Reference#details) |
| struct | [fplLogWriterCustom](fplLogWriterCustom-Struct-Reference)<br>Stores custom logging properties. [More...](fplLogWriterCustom-Struct-Reference#details) |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef void | [fpl_log_func_callback](#gaa4063fedfcfa761b44f3d56c0eb3dbc4)(const char \*funcName, const int lineNumber, const [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f) level, const char \*message)<br>A function definition for a callback for printing a log message. |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f) { <br> [fplLogLevel_All](#gga179c7abfe9998d9bc45f75feffeccd9fa3e226f7b25dffb30b024f1e02e73bafb) , [fplLogLevel_Critical](#gga179c7abfe9998d9bc45f75feffeccd9fa850a98bc69d31ac92b3542072ec3e396) , [fplLogLevel_Error](#gga179c7abfe9998d9bc45f75feffeccd9fa88da758daa6bb6dabe4ac7d3cc13232e) , [fplLogLevel_Warning](#gga179c7abfe9998d9bc45f75feffeccd9fa12b2e06670ce1c78b9183e0f7c5f377f) , <br> [fplLogLevel_Info](#gga179c7abfe9998d9bc45f75feffeccd9fa716ffc01b96abba87fa8f5c11daf473d) , [fplLogLevel_Verbose](#gga179c7abfe9998d9bc45f75feffeccd9fa6ac608371a0966e686c2952e2f2937ed) , [fplLogLevel_Debug](#gga179c7abfe9998d9bc45f75feffeccd9fa7eabbf103cd21ad64001e1a8bb77cc7e) , [fplLogLevel_Trace](#gga179c7abfe9998d9bc45f75feffeccd9fa179c81f08338ba0e12a3aceb7412e869) , <br> [fplLogLevel_First](#gga179c7abfe9998d9bc45f75feffeccd9fac4e88a33ed60c299ba19ae0ac6ccb23a) , [fplLogLevel_Last](#gga179c7abfe9998d9bc45f75feffeccd9fa16f2f427bbd72ec5af76911c74a31db0) <br> }<br>An enumeration of log levels. [More...](#ga179c7abfe9998d9bc45f75feffeccd9f) |
| enum | [fplLogWriterFlags](#gada7be80d5fbd8f53c95d6263a6cf5f9e) { <br> [fplLogWriterFlags_None](#ggada7be80d5fbd8f53c95d6263a6cf5f9ea9ad7b89e18cf24045b2f280336c59320) , [fplLogWriterFlags_StandardConsole](#ggada7be80d5fbd8f53c95d6263a6cf5f9eab35670eeedc9a2d680342fbeb71ebdc5) , [fplLogWriterFlags_ErrorConsole](#ggada7be80d5fbd8f53c95d6263a6cf5f9ea061be175f0c4493cb0858a7278f692e3) , [fplLogWriterFlags_DebugOut](#ggada7be80d5fbd8f53c95d6263a6cf5f9ea0872785bc8ff6c411d5319a5c5ad77a9) , <br> [fplLogWriterFlags_Custom](#ggada7be80d5fbd8f53c95d6263a6cf5f9ea5084cf4adda51a9f23d96df2213e5acf) <br> }<br>An enumeration of log writer flags. [More...](#gada7be80d5fbd8f53c95d6263a6cf5f9e) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const [fplLogSettings](fplLogSettings-Struct-Reference) \* | [fplGetLogSettings](#ga62fb5f5ea7def014935cd32aff78baa2) (void)<br>Gets the current log settings. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f) | [fplGetMaxLogLevel](#gaf0624c1fc3983a9b3262c6124833fcb7) (void)<br>Gets the current maximum allowed log level. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetLogSettings](#ga557e94874ec8b59041256323616a6394) (const [fplLogSettings](fplLogSettings-Struct-Reference) \*params)<br>Overwrites the current log settings. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetMaxLogLevel](#ga2cf2cbb48d453ec7d30676eaef5942fb) (const [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f) maxLevel)<br>Changes the current maximum log level to the given value. |

<a name="details"></a>
## Detailed Description

This category contains functions and types for controlling logging output.

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="gaa4063fedfcfa761b44f3d56c0eb3dbc4"></a>
## fpl_log_func_callback

```c
typedef void fpl_log_func_callback(const char *funcName, const int lineNumber, const fplLogLevel level, const char *message)
```

A function definition for a callback for printing a log message.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | funcName | The function name. |
| \[in\] | lineNumber | The line number. |
| \[in\] | level | The log level [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f). |
| \[in\] | message | The log message string. |

> **See also:** [Example: Log all errors to a custom logging function](Debug-Logging#subsection_category_logging_logging_example_custom)

Definition at line [7706](final-platform-layer-h#l07706) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga179c7abfe9998d9bc45f75feffeccd9f"></a>
## fplLogLevel

```c
enum fplLogLevel
```

An enumeration of log levels.

| Name | Description |
|---|---|
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa3e226f7b25dffb30b024f1e02e73bafb"></a>fplLogLevel_All | All. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa850a98bc69d31ac92b3542072ec3e396"></a>fplLogLevel_Critical | Critical. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa88da758daa6bb6dabe4ac7d3cc13232e"></a>fplLogLevel_Error | Error. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa12b2e06670ce1c78b9183e0f7c5f377f"></a>fplLogLevel_Warning | Warning. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa716ffc01b96abba87fa8f5c11daf473d"></a>fplLogLevel_Info | Info. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa6ac608371a0966e686c2952e2f2937ed"></a>fplLogLevel_Verbose | Verbose. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa7eabbf103cd21ad64001e1a8bb77cc7e"></a>fplLogLevel_Debug | Debug. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa179c81f08338ba0e12a3aceb7412e869"></a>fplLogLevel_Trace | Trace. |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fac4e88a33ed60c299ba19ae0ac6ccb23a"></a>fplLogLevel_First | First [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f). |
| <a name="gga179c7abfe9998d9bc45f75feffeccd9fa16f2f427bbd72ec5af76911c74a31db0"></a>fplLogLevel_Last | Last [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f). |

Definition at line [7672](final-platform-layer-h#l07672) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gada7be80d5fbd8f53c95d6263a6cf5f9e"></a>
## fplLogWriterFlags

```c
enum fplLogWriterFlags
```

An enumeration of log writer flags.

| Name | Description |
|---|---|
| <a name="ggada7be80d5fbd8f53c95d6263a6cf5f9ea9ad7b89e18cf24045b2f280336c59320"></a>fplLogWriterFlags_None | No appender flags. |
| <a name="ggada7be80d5fbd8f53c95d6263a6cf5f9eab35670eeedc9a2d680342fbeb71ebdc5"></a>fplLogWriterFlags_StandardConsole | Standard-Console output. |
| <a name="ggada7be80d5fbd8f53c95d6263a6cf5f9ea061be175f0c4493cb0858a7278f692e3"></a>fplLogWriterFlags_ErrorConsole | Error-Console output. |
| <a name="ggada7be80d5fbd8f53c95d6263a6cf5f9ea0872785bc8ff6c411d5319a5c5ad77a9"></a>fplLogWriterFlags_DebugOut | Debug output. Only Windows has a real one (OutputDebugString), on any other platform [fplDebugOut()](Assertion-Debug#ga04670a3054e1d837a3130da0b888899d) writes into the standard-console instead. |
| <a name="ggada7be80d5fbd8f53c95d6263a6cf5f9ea5084cf4adda51a9f23d96df2213e5acf"></a>fplLogWriterFlags_Custom | Custom output. |

Definition at line [7712](final-platform-layer-h#l07712) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga62fb5f5ea7def014935cd32aff78baa2"></a>
## fplGetLogSettings()

```c
fpl_common_api const fplLogSettings * fplGetLogSettings ( void )
```

Gets the current log settings.

> **Returns:** Returns a reference to the current log settings structure
> 
> [fplLogSettings](fplLogSettings-Struct-Reference)
> .

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Logging](Debug-Logging#section_category_logging_logging)

<a name="gaf0624c1fc3983a9b3262c6124833fcb7"></a>
## fplGetMaxLogLevel()

```c
fpl_common_api fplLogLevel fplGetMaxLogLevel ( void )
```

Gets the current maximum allowed log level.

> **Returns:** Returns the current maximum log level
> 
> [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f)
> .

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Logging](Debug-Logging#section_category_logging_logging)

<a name="ga557e94874ec8b59041256323616a6394"></a>
## fplSetLogSettings()

```c
fpl_common_api void fplSetLogSettings ( const fplLogSettings * params)
```

Overwrites the current log settings.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | params | Reference to the source log settings structure [fplLogSettings](fplLogSettings-Struct-Reference). |

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Logging](Debug-Logging#section_category_logging_logging)

<a name="ga2cf2cbb48d453ec7d30676eaef5942fb"></a>
## fplSetMaxLogLevel()

```c
fpl_common_api void fplSetMaxLogLevel ( const fplLogLevel maxLevel)
```

Changes the current maximum log level to the given value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | maxLevel | The new maximum log level [fplLogLevel](#ga179c7abfe9998d9bc45f75feffeccd9f). |

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Logging](Debug-Logging#section_category_logging_logging)
