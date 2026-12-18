### Table of Contents

- [Logging](#section_category_logging_logging)
  - [Example: Log everything to the standard console only](#subsection_category_logging_logging_example_console_only)
  - [Example: Log all errors to the error console only](#subsection_category_logging_logging_example_errors_only)
  - [Example: Log all errors to a custom logging function](#subsection_category_logging_logging_example_custom)
- [Debug](#section_category_logging_debug)
  - [Forced Breakpoint](#subsection_category_logging_debug_break)
  - [Output to the Debug-Console](#subsection_category_logging_debug_out)
- [Assertions](#section_category_assertions)
  - [Runtime assertion](#subsection_category_assertions_runtime)
  - [Compile-time / static assertion](#subsection_category_assertions_static)
  - [Enable/Disable assertions](#subsection_category_assertions_enabledisable)

# <a name="section_category_logging_logging"></a> Logging

FPL has an internal logging system built-in.

By default this logging system is disabled, but you can enable it by defining the preprocessor definition **FPL_LOGGING** before including the FPL header file.

You can change the maximum log-level using [fplSetMaxLogLevel()](Logging#ga2cf2cbb48d453ec7d30676eaef5942fb) . By default, this is set to [fplLogLevel_Critical](Logging#gga179c7abfe9998d9bc45f75feffeccd9fa850a98bc69d31ac92b3542072ec3e396) which means that only system-wide critical errors will be reported.

When the logging system is enabled, you can get or change the configuration using [fplGetLogSettings()](Logging#ga62fb5f5ea7def014935cd32aff78baa2) / [fplSetLogSettings()](Logging#ga557e94874ec8b59041256323616a6394) respectively.

This configuration has two modes: one shared writer used for every log level, or a separate writer for each log level. By default, it uses the first mode - one writer for all log levels.

To change this behavior, you can set the preprocessor definition **FPL_LOG_MULTIPLE_WRITERS**. With this, you can change the logging in every detail.

A log writer can be configured to log to multiple logging-targets.

FPL supports up to 4 log targets:

- Console standard output
- Console error output
- Debug console output
- Custom callback

> **Note:** Only Windows has a real debug console (OutputDebugString). On every other platform
> 
> [fplDebugOut()](Assertion-Debug#ga04670a3054e1d837a3130da0b888899d)
> writes into the standard-console, so the default writers there do not use that target at all - otherwise every log line would show up twice.

See [fplLogWriterFlags](Logging#gada7be80d5fbd8f53c95d6263a6cf5f9e) and [fplLogSettings](fplLogSettings-Struct-Reference) for more details.

## <a name="subsection_category_logging_logging_example_console_only"></a> Example: Log everything to the standard console only

```c
 logSettings = ;
logSettings. = ;
logSettings.[0]. = ;
(&logSettings);
```

## <a name="subsection_category_logging_logging_example_errors_only"></a> Example: Log all errors to the error console only

Log all errors, warnings, and criticals to the default error console.

```c
 logSettings = ;
logSettings. = ;
logSettings.[0]. = ;
(&logSettings);
```

## <a name="subsection_category_logging_logging_example_custom"></a> Example: Log all errors to a custom logging function

Log all errors, warnings, and criticals to a custom callback defined as [fpl_log_func_callback](Logging#gaa4063fedfcfa761b44f3d56c0eb3dbc4) .

```c
static void MyLogFunction(const  level, const char *message) {
    // ...
}

 logSettings = ;
logSettings. = ;
logSettings.[0]. = ;
logSettings.[0].. = MyLogFunction;
(&logSettings);
```

# <a name="section_category_logging_debug"></a> Debug

## <a name="subsection_category_logging_debug_break"></a> Forced Breakpoint

You can force to stop on a specific line of code always by calling the function [fplDebugBreak()](Assertion-Debug#gab824a68efaf8cca5331f8b8979fd3a11) .

It works exactly like a breakpoint, but it will always break until you remove the call to it.

Example:

```c
// ... code
(); // Debugger will always stop here
// ... code
```

## <a name="subsection_category_logging_debug_out"></a> Output to the Debug-Console

On IDE's such as visual studio you can use [fplDebugOut()](Assertion-Debug#ga04670a3054e1d837a3130da0b888899d) or [fplDebugFormatOut()](Assertion-Debug#gad2f0bbf8e6603f85e2fee84b30444c6b) to print out stuff in the console directly in your IDE.

Example:

```c
// Basic output
("Debug-Values:\n");

// or

// Formatted output
("Value of X: %f\n", xValue);
```

# <a name="section_category_assertions"></a> Assertions

FPL contains runtime and compile-time assertion macros, which you can use to ensure application state consistency.

## <a name="subsection_category_assertions_runtime"></a> Runtime assertion

You can use the macro function [fplAssert()](Assertion-Debug#ga966f7de1265d2a2114a2432f83ce7152) to trigger a runtime assertion in a debug-build.

When the condition in your assertion is false, your application will crash immediately.

Example:

```c
// When i is less than 5 this code will trigger an assertion that will crash your application immediately.
(i >= 5);

// Will trigger an assertion when the "str" pointer is null.
(str != );
```

> **Warning:** When you are building in release-mode, runtime assertions are compiled out entirely - unless you have specified
> 
> **FPL_FORCE_ASSERTIONS**
> !

Do not call any important functions inside an assertion statement, because it will get compiled out eventually.

## <a name="subsection_category_assertions_static"></a> Compile-time / static assertion

You can use the macro function [fplStaticAssert()](Assertion-Debug#ga7f62d3b323ce8b683c9d65f5d94ded1e) to trigger a compile-time assertion in a debug-build.

Example:

```c
typedef struct myStruct {
  int a;
  float b;
} myStruct;

// Will throw a compile error when "myStruct" is not of total size of 8-bytes
(sizeof(myStruct) == 8);
```

> **Warning:** When you are building in release-mode, compile-time assertions are compiled out entirely - unless you have specified
> 
> **FPL_FORCE_ASSERTIONS**
> !

Do not call any important functions inside an assertion statement, because it will get compiled out eventually.

## <a name="subsection_category_assertions_enabledisable"></a> Enable/Disable assertions

In Debug-Mode assertions are enabled, unless you have specified **FPL_NO_ASSERTIONS**.

In Release-Mode assertions are disabled, unless you have specified **FPL_FORCE_ASSERTIONS**.

You can use **FPL_DEBUG** or **FPL_RELEASE** to force either a "Release" or "Debug" mode.

See [Compiler Options](Compiler-Options) for more details.

> **Note:** I highly recommend never defining this in your code, but rather outside in your build-configuration.
