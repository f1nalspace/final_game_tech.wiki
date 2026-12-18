### Table of Contents

- [Introduction to FPL](#section_intro)
  - [What is FPL?](#subsection_intro_whatisfpl)
  - [What is a single-header-file library and why is FPL based on that?](#subsection_intro_whatissingleheaderfilelibrary)
  - [Which platforms are supported by FPL?](#subsection_intro_supported_platforms)
  - [Which compilers are supported by FPL?](#subsection_intro_supported_compilers)
  - [What can FPL do?](#section_intro_features)
  - [Getting started with FPL](#section_intro_getstarted)

# <a name="section_intro"></a> Introduction to FPL

## <a name="subsection_intro_whatisfpl"></a> What is FPL?

Final Platform Layer is a Single-Header-File cross-platform **C99**/**C++** development library designed to abstract the underlying platform to a very simple and easy-to-use API - providing low level access to:

- Window creation and handling, a main window and additional windows
- Graphics Software or Hardware Rendering initialization.
- Asynchronous Playback of Audio Samples
- Accessing Input Devices (Keyboard, Mouse, Gamepad)
- IO handling (Files, Directories, Paths)
- Multithreading (Threads, Mutexes, Signals, Conditions)
- Processes (Starting and controlling child processes and scripts)
- Networking (TCP and UDP sockets over IPv4 and IPv6, local sockets, name resolution, ping)
- String conversions UTF8 &lt;-&gt; WideString
- Allocating Memory
- Retrieve Hardware &amp; OS Information

The main focus is game/media/simulation development, so the default settings will create a window, set up an OpenGL rendering context, and initialize audio playback on any platform.

Final Platform Layer is released under the [MIT License](License). This license allows you to use FPL freely in any software.

## <a name="subsection_intro_whatissingleheaderfilelibrary"></a> What is a single-header-file library and why is FPL based on that?

A single header file library (as the name implies) is a development library designed to be one file only.

Such a file contains the header (API) and the body (Implementation) in one file but separated and controlled by compiler conditions.

Due to the nature of a single-header-file library, all the sources come with it - so it is most likely licensed by a public domain license.

Also, such libraries mostly do not require any dependencies at all, making them more friendly to the user.

This makes it easy to use the library however you want (with source, Static-linked, As a DLL, Private use only).

So, why then is FPL based on that?

Because normal libraries typically have a lot of disadvantages:

- Force you to link to it dynamically or statically
- Force you to use build-systems just to compile it
- Requires specific CRT versions which make linking a madness
- Require or come with a ton of dependencies
- Are closed source or use an incompatible license
- Takes ages to compile because of its hundreds of translation units

## <a name="subsection_intro_supported_platforms"></a> Which platforms are supported by FPL?

- Windows XP SP3 or higher (x86/x64), functions of Windows Vista or higher are loaded at runtime
- Linux (x86/x64/arm)
- Unix/BSD (x86/x64)

> **Warning:** x86 needs an i586 or higher, i386/i486 are not supported!

> **Note:** Local network sockets need Windows 10 version 1803 or newer on Windows.

For more details see the page: [Support/Platform Status](Support-Platform-Status)

## <a name="subsection_intro_supported_compilers"></a> Which compilers are supported by FPL?

FPL should compile on any **C99** or **C++11** compliant compiler, such as **MSVC**, **GCC**, **Clang**, **MinGW-w64**, etc.

For the tested compilers and the Windows XP builds see the page [Support/Platform Status](Support-Platform-Status).

## <a name="section_intro_features"></a> What can FPL do?

Read below a detailed feature overview of FPL:

- Core
  - Compiler detection
  - Architecture detection
  - OS detection
  - Runtime/Static Linking Support
- Window
  - Create and handle the main window and additional windows
  - Fullscreen toggling
  - Event handling
  - Clipboard string reading and writing
  - Monitor-Info Iteration
  - Display modes and the current display mode, with the exact refresh rate in millihertz where the platform reports it
  - Keyboard grab and mouse grab
  - Relative mouse mode with raw deltas (Win32 raw input, X11 XInput2)
  - Cursor warp
- Input (Event-based or by Polling)
  - Text input (Event-based only)
  - Keyboard
  - Mouse
  - Gamepads
  - Backends:
    - Win32 Keyboard/Mouse
    - Win32 DirectInput
    - Win32 XInput
    - X11 Keyboard/Mouse
    - Linux Joystick
- Video:
  - Graphics initialization
  - Backends:
    - OpenGL 1.x (Legacy)
    - OpenGL 3.x or higher (Modern)
    - Vulkan
    - Software Backbuffer
- Audio
  - Raw audio asynchronous playback
  - Device iteration and selection
  - Backends:
    - WASAPI
    - DirectSound
    - ALSA
    - PulseAudio
    - PipeWire
    - OSS
- Memory
  - Allocation and Deallocation
  - Custom Alignment functions
  - Fast Clear/Set and Copy
- Atomics
  - Support for 8,16,32,64 bit signed and unsigned integer types
  - Support for void pointer type
  - Support for size type
  - Compare and Exchange (CAS)
  - Add / Exchange
  - Load / Store
  - Memory Barriers
- Shared library
  - Loading of Shared Libraries (DLL on Windows, .so on Linux)
  - Function Pointer Lookup
- IO
  - Path
    - Query User Home Directory
    - Query Executable Path
    - Extract Filename, Extension and Path
    - Combine Paths
    - Change File Extension
  - Files/Directories
    - Reading and Writing of Binary Files (32-bit and 64-bit)
    - Iterate over Files/Directories
    - Rename/Copy/Delete/Move operations
- Hardware Info
  - Query Processor Infos (Core count, Name)
  - Query Current Memory State (Physical size, Virtual Size, Page Size, etc.)
  - Query System Architecture
- OS Info
  - Query logged in Username
  - Query OS infos (Name, Version)
- Timings
  - Get number of seconds (Low and High precision) used for profiling and delta calculations
  - Get number of milliseconds (Low and High precision) used for simple measurement
  - Query current date time (Local or UTC)
- Strings
  - UTF-8 &lt;-&gt; Widestring
  - Copy
  - Comparing
  - Matching
  - Formatting
- Locales
  - Get keyboard/user/system locale
- Console
  - Standard/Error out
  - Formatted out
  - Char input
- Debug
  - DebugBreak for most compilers/platforms
  - DebugOut for limited compilers/platforms
- Threading
  - Threads
  - Mutexes
  - Signals
  - Condition-Variables
  - Semaphores
- Processes
  - Starting programs and scripts, with an argument array or an argument line
  - Waiting with a timeout, polling, graceful and forceful stopping
  - Capturing or redirecting the standard-output/error, merged or separated
  - Feeding the standard-input from a text, a callback or the caller itself
  - Running command lines through the default shell or a named interpreter
- Network
  - TCP and UDP sockets over IPv4 and IPv6, local stream sockets (AF_UNIX)
  - Blocking and non-blocking, polling of any number of sockets
  - Byte order conversion, parsing and formatting of addresses and endpoints
  - Name resolution and ping

## <a name="section_intro_getstarted"></a> Getting started with FPL

- You download the latest ["final_platform_layer.h"](https://github.com/f1nalspace/final_game_tech/blob/master/final_platform_layer.h) file.
- Drop it into your C/C++ project and use it in any place you want.
- Define **FPL_IMPLEMENTATION** in at least one translation-unit before including this header file!
- Ready to go.

For more details see the pages: [Getting started](Getting-started) / [Categories](Categories) / [Examples](Examples).
