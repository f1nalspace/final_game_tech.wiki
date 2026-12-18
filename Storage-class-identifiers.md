This category contains storage class identifiers, such as static, extern, inline, etc. [More...](#details)

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [fpl_api](#gaafa1d3d90febf9826c55c1318f98b27d)<br>API call. |
| #define | [fpl_common_api](#gae9bde9249f833eb6612a18d8a86e0da2)<br>Common API. |
| #define | [fpl_dllexport](#gaeb2d841243ddd9f704c4253708f0acc5)<br>Link-library Export. |
| #define | [fpl_dllimport](#ga967daec4a0c7b8176c19861ac65c9b81)<br>Link-library Import. |
| #define | [fpl_dlllocal](#gabce586a3ce073a92687fc3a4e6a97120)<br>Link-library Local. |
| #define | [fpl_extern](#ga224a76bd3a7ad327fdf5e37a4f632dcd)<br>External call. |
| #define | [fpl_extern_inline](#ga5924ec8f714e3c9b43ba22b33ee112ee)<br>Extern inline function. |
| #define | [fpl_force_inline](#ga564b4cab4c1dc7e61e19c7a9382dac21)<br>Always inlines this function. |
| #define | [fpl_globalvar](#ga15247947df186e1a456e037388e619a7)<br>Global persistent variable. |
| #define | [fpl_inline](#gad67e19afe5bfc76f56e85436eac8cf4d)<br>Inline function. |
| #define | [fpl_internal](#ga67f23c8cd88330bae25973edd2aaec80)<br>Private/Internal function. |
| #define | [fpl_internal_inline](#ga2cde79ef58944162158c81a4d5b754dd)<br>Private/Internal inline function. |
| #define | [fpl_localvar](#ga35d9d9c01a155af7d9328c48280335be)<br>Local persistent variable. |
| #define | [fpl_main](#gaaf1d07fc010ea500de2c0803fda706bd)<br>Empty linkage marker for the user-defined main entry point. |
| #define | [fpl_no_inline](#gadef85498cefb4a6f87c4042cd1cac9fd)<br>Prevents inlining of this function. |
| #define | [fpl_platform_api](#gaa8f306dc44b7fa9ce8937e3c059483e0)<br>Platform API. |
| #define | [FPL_VERSION_MAJOR](#gadd3e6a4ca448794a8d98d08a1d60a2e6)<br>Major version of this library, so an application can report which build it was compiled against. |
| #define | [FPL_VERSION_MINOR](#ga594e6b387f6e70053c47b48c98de02e3)<br>Minor version of this library. |
| #define | [FPL_VERSION_PATCH](#gaf0ed18b5e6c12074d08573e59f07deae)<br>Patch version of this library. |
| #define | [FPL_VERSION_STRING](#gadbf2223ba8b7de518fa01820c9d632e2)<br>Full version as a string literal, in the form of "major.minor.patch". |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetVersion](#ga0a0ef1b721bc6f22993f2c645d5dc00d) (void)<br>Gets the version of this library, built from the major/minor/patch constants. |

<a name="details"></a>
## Detailed Description

This category contains storage class identifiers, such as static, extern, inline, etc.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="gaafa1d3d90febf9826c55c1318f98b27d"></a>
## fpl_api

```c
#define fpl_api
```

API call.

Definition at line [2912](final-platform-layer-h#l02912) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gae9bde9249f833eb6612a18d8a86e0da2"></a>
## fpl_common_api

```c
#define fpl_common_api
```

Common API.

Definition at line [2937](final-platform-layer-h#l02937) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaeb2d841243ddd9f704c4253708f0acc5"></a>
## fpl_dllexport

```c
#define fpl_dllexport
```

Link-library Export.

Definition at line [2888](final-platform-layer-h#l02888) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga967daec4a0c7b8176c19861ac65c9b81"></a>
## fpl_dllimport

```c
#define fpl_dllimport
```

Link-library Import.

Definition at line [2883](final-platform-layer-h#l02883) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gabce586a3ce073a92687fc3a4e6a97120"></a>
## fpl_dlllocal

```c
#define fpl_dlllocal
```

Link-library Local.

Definition at line [2893](final-platform-layer-h#l02893) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga224a76bd3a7ad327fdf5e37a4f632dcd"></a>
## fpl_extern

```c
#define fpl_extern
```

External call.

Definition at line [2852](final-platform-layer-h#l02852) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga5924ec8f714e3c9b43ba22b33ee112ee"></a>
## fpl_extern_inline

```c
#define fpl_extern_inline
```

Extern inline function.

> **Note:** FPL itself does not use it, it is meant for inline functions in other headers, such as the ones in demos/additions.

In C++ it is always "inline". In C it is "extern inline" by default, so every C translation-unit that includes such a header emits an external definition, which gives duplicate symbol linker errors when the header is included in more than one C translation-unit of a program. Define FPL_MULTI_TRANSLATION_UNIT to make it "static inline" then.

Definition at line [2845](final-platform-layer-h#l02845) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga564b4cab4c1dc7e61e19c7a9382dac21"></a>
## fpl_force_inline

```c
#define fpl_force_inline
```

Always inlines this function.

Definition at line [2981](final-platform-layer-h#l02981) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga15247947df186e1a456e037388e619a7"></a>
## fpl_globalvar

```c
#define fpl_globalvar
```

Global persistent variable.

Definition at line [2818](final-platform-layer-h#l02818) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gad67e19afe5bfc76f56e85436eac8cf4d"></a>
## fpl_inline

```c
#define fpl_inline
```

Inline function.

Definition at line [2824](final-platform-layer-h#l02824) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga67f23c8cd88330bae25973edd2aaec80"></a>
## fpl_internal

```c
#define fpl_internal
```

Private/Internal function.

Definition at line [2822](final-platform-layer-h#l02822) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga2cde79ef58944162158c81a4d5b754dd"></a>
## fpl_internal_inline

```c
#define fpl_internal_inline
```

Private/Internal inline function.

Definition at line [2830](final-platform-layer-h#l02830) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga35d9d9c01a155af7d9328c48280335be"></a>
## fpl_localvar

```c
#define fpl_localvar
```

Local persistent variable.

Definition at line [2820](final-platform-layer-h#l02820) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaaf1d07fc010ea500de2c0803fda706bd"></a>
## fpl_main

```c
#define fpl_main
```

Empty linkage marker for the user-defined main entry point.

Definition at line [2918](final-platform-layer-h#l02918) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gadef85498cefb4a6f87c4042cd1cac9fd"></a>
## fpl_no_inline

```c
#define fpl_no_inline
```

Prevents inlining of this function.

Definition at line [2986](final-platform-layer-h#l02986) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaa8f306dc44b7fa9ce8937e3c059483e0"></a>
## fpl_platform_api

```c
#define fpl_platform_api
```

Platform API.

Definition at line [2932](final-platform-layer-h#l02932) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gadd3e6a4ca448794a8d98d08a1d60a2e6"></a>
## FPL_VERSION_MAJOR

```c
#define FPL_VERSION_MAJOR
```

Major version of this library, so an application can report which build it was compiled against.

Definition at line [2944](final-platform-layer-h#l02944) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga594e6b387f6e70053c47b48c98de02e3"></a>
## FPL_VERSION_MINOR

```c
#define FPL_VERSION_MINOR
```

Minor version of this library.

Definition at line [2946](final-platform-layer-h#l02946) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaf0ed18b5e6c12074d08573e59f07deae"></a>
## FPL_VERSION_PATCH

```c
#define FPL_VERSION_PATCH
```

Patch version of this library.

Definition at line [2948](final-platform-layer-h#l02948) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gadbf2223ba8b7de518fa01820c9d632e2"></a>
## FPL_VERSION_STRING

```c
#define FPL_VERSION_STRING
```

Full version as a string literal, in the form of "major.minor.patch".

Definition at line [2955](final-platform-layer-h#l02955) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga0a0ef1b721bc6f22993f2c645d5dc00d"></a>
## fplGetVersion()

```c
fpl_common_api const char * fplGetVersion ( void )
```

Gets the version of this library, built from the major/minor/patch constants.

> **Returns:** Returns the null-terminated version string in the form of "major.minor.patch".
