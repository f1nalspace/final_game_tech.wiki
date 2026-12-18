### Table of Contents

- [Download &amp; Setup](#section_usage_setup)
  - [Download](#subsection_usage_setup_download)
  - [Setup?](#subsection_usage_setup_setup)
- [Requirements](#section_usage_requirements)
  - [Win32](#usage_requirements_win32)
  - [Unix/Linux](#usage_requirements_unix)
  - [C-Runtime optional](#usage_requirements_crt)
- [How to use FPL?](#section_usage_howtouse)
- [How to use FPL in multiple translation units?](#section_usage_multiple_translation_units)
- [How to use FPL in a static library?](#section_usage_static_library)
- [How do I get the code-documentation to show up in the IDE?](#section_usage_codecomments)
- [Options](#section_usage_options)

# <a name="section_usage_setup"></a> Download &amp; Setup

## <a name="subsection_usage_setup_download"></a> Download

- You download the latest ["final_platform_layer.h"](https://github.com/f1nalspace/final_game_tech/blob/master/final_platform_layer.h) file.
- Drop it into your C/C++ project and use it in any place you want.

## <a name="subsection_usage_setup_setup"></a> Setup?

- No setup required

# <a name="section_usage_requirements"></a> Requirements

FPL uses built-in operating system libraries and requires a **C99** or **C++11** compliant compiler.

Depending on the compiler and platform - linking to one system library may be needed:

## <a name="usage_requirements_win32"></a> Win32

- Link against "kernel32.lib"

## <a name="usage_requirements_unix"></a> Unix/Linux

- Link against "libdl.so"
- Compiler parameter "-pthread" ([GCC Preprocessor Options](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html#Preprocessor-Options))

## <a name="usage_requirements_crt"></a> C-Runtime optional

By default, FPL uses the CRT (C-Runtime-Library) for functions such as vsnprintf(), but its usage is optional.

To learn how to use FPL without the CRT, see the page [How to disable the use of the CRT in FPL](How-to-disable-the-use-of-the-CRT-in-FPL)

# <a name="section_usage_howtouse"></a> How to use FPL?

In your main C/C++ translation-unit include the header file and call [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) and [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd) respectively:

```c
#define FPL_IMPLEMENTATION
#include "final_platform_layer.h"

int main(int argc, char **argv) {
    // Initialize the platform with default settings
    if ((, )) {

        // your code goes here

        // Release the platform
        ();
        return 0;
    } else {
        return -1;
    }
}
```

You can then include this file in any other C/C++ source or header file as you would with any other header file.

Provide the typical main entry point with at least the initialization and release of the platform:

# <a name="section_usage_multiple_translation_units"></a> How to use FPL in multiple translation units?

To use FPL in multiple translation units, it is recommended to create a separate "final_platform_layer.c" file in the same directory FPL is located and define the implementation there only.

> **Note:** It is very important that the features you define in the translation units matches the header inclusion! For example using
> 
> **FPL_NO_VIDEO**
> in one place, but not in the others will propably result in compile errors.

**final_platform_layer.c**:

```c
#define FPL_IMPLEMENTATION
#define FPL_NO_ENTRYPOINT // Disable the entry point inclusion
#include "final_platform_layer.h"
```

This way FPL implementation is compiled once and can be used everywhere.

In your main translation-unit, you just include the entry point only using the preprocessor define **FPL_ENTRYPOINT**.

**main.c**:

```c
#define FPL_ENTRYPOINT // Integrate entrypoint only
#include "final_platform_layer.h"
```

> **Note:** FPL itself needs no further define for multiple translation-units.
> 
> **FPL_MULTI_TRANSLATION_UNIT**
> only matters for C code that uses the public macro
> 
> [fpl_extern_inline](Storage-class-identifiers#ga5924ec8f714e3c9b43ba22b33ee112ee)
> , such as the helper headers in demos/additions: when such a header is included in more than one C translation-unit of the same program, define
> 
> **FPL_MULTI_TRANSLATION_UNIT**
> in all of them, so fpl_extern_inline becomes "static inline" instead of "extern inline" and the linker reports no duplicate symbols. C++ builds never need it. See
> 
> [Compiler Options](Compiler-Options)
> .

# <a name="section_usage_static_library"></a> How to use FPL in a static library?

To use FPL as a/in static library you do the same steps required for using FPL in multiple translation units.

See [How to use FPL in multiple translation units?](#section_usage_multiple_translation_units) for more details.

# <a name="section_usage_codecomments"></a> How do I get the code-documentation to show up in the IDE?

When FPL is compiled directly in your main translation-unit, some IDEs read the comments from the implementation bodies instead of from the header definitions.

This is wrong, but we can't help it. Those editors just aren't designed for single-header-file libraries :-(

But do not fear, you can get the comments to show up in your IDE properly, just compile the implementation into a separated translation-unit only.

This way the IDE will parse the comments from the API declaration only. See [How to use FPL in multiple translation units?](#section_usage_multiple_translation_units) for more details.

# <a name="section_usage_options"></a> Options

See [Compiler Options](Compiler-Options) for all compile-time options.
