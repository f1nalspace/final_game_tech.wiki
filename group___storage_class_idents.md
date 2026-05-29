# Storage class identifiers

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

Definition at line [2602](final__platform__layer_8h_source#l02602) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gae9bde9249f833eb6612a18d8a86e0da2"></a>
## fpl_common_api

```c
#define fpl_common_api
```

Common API.

Definition at line [2627](final__platform__layer_8h_source#l02627) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaeb2d841243ddd9f704c4253708f0acc5"></a>
## fpl_dllexport

```c
#define fpl_dllexport
```

Link-library Export.

Definition at line [2578](final__platform__layer_8h_source#l02578) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga967daec4a0c7b8176c19861ac65c9b81"></a>
## fpl_dllimport

```c
#define fpl_dllimport
```

Link-library Import.

Definition at line [2573](final__platform__layer_8h_source#l02573) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gabce586a3ce073a92687fc3a4e6a97120"></a>
## fpl_dlllocal

```c
#define fpl_dlllocal
```

Link-library Local.

Definition at line [2583](final__platform__layer_8h_source#l02583) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga224a76bd3a7ad327fdf5e37a4f632dcd"></a>
## fpl_extern

```c
#define fpl_extern
```

External call.

Definition at line [2542](final__platform__layer_8h_source#l02542) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga5924ec8f714e3c9b43ba22b33ee112ee"></a>
## fpl_extern_inline

```c
#define fpl_extern_inline
```

Extern inline function.

Definition at line [2535](final__platform__layer_8h_source#l02535) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga564b4cab4c1dc7e61e19c7a9382dac21"></a>
## fpl_force_inline

```c
#define fpl_force_inline
```

Always inlines this function.

Definition at line [2647](final__platform__layer_8h_source#l02647) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga15247947df186e1a456e037388e619a7"></a>
## fpl_globalvar

```c
#define fpl_globalvar
```

Global persistent variable.

Definition at line [2516](final__platform__layer_8h_source#l02516) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gad67e19afe5bfc76f56e85436eac8cf4d"></a>
## fpl_inline

```c
#define fpl_inline
```

Inline function.

Definition at line [2522](final__platform__layer_8h_source#l02522) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga67f23c8cd88330bae25973edd2aaec80"></a>
## fpl_internal

```c
#define fpl_internal
```

Private/Internal function.

Definition at line [2520](final__platform__layer_8h_source#l02520) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga2cde79ef58944162158c81a4d5b754dd"></a>
## fpl_internal_inline

```c
#define fpl_internal_inline
```

Private/Internal inline function.

Definition at line [2528](final__platform__layer_8h_source#l02528) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga35d9d9c01a155af7d9328c48280335be"></a>
## fpl_localvar

```c
#define fpl_localvar
```

Local persistent variable.

Definition at line [2518](final__platform__layer_8h_source#l02518) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaaf1d07fc010ea500de2c0803fda706bd"></a>
## fpl_main

```c
#define fpl_main
```

Empty linkage marker for the user-defined main entry point.

Definition at line [2608](final__platform__layer_8h_source#l02608) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gadef85498cefb4a6f87c4042cd1cac9fd"></a>
## fpl_no_inline

```c
#define fpl_no_inline
```

Prevents inlining of this function.

Definition at line [2652](final__platform__layer_8h_source#l02652) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaa8f306dc44b7fa9ce8937e3c059483e0"></a>
## fpl_platform_api

```c
#define fpl_platform_api
```

Platform API.

Definition at line [2622](final__platform__layer_8h_source#l02622) of file [final_platform_layer.h](final__platform__layer_8h_source).
