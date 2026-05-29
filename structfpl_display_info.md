# fplDisplayInfo Struct Reference

A struct containing information about a display. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| char | [id](#a1a6fea2c9d967a41ac9cd73c7a09b1af) \[[FPL_MAX_NAME_LENGTH](group___constants#ga4cf691631ae5a1194af899af9a131918)\]<br>ID of the display. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isPrimary](#a72c66cda5334f9e351b65165d5214732)<br>Is primary display. |
| [fplWindowSize](structfpl_window_size) | [physicalSize](#a7e5992be5830c4ab16df045227aae9ce)<br>Actual absolute size in screen coordinates. |
| [fplWindowPosition](structfpl_window_position) | [virtualPosition](#a74a2a49f44f148c0b26e9e9270dd10fc)<br>Virtual position in screen coordinates. |
| [fplWindowSize](structfpl_window_size) | [virtualSize](#a6e1bb656ccab696a97c3e375254d744a)<br>Virtual size in screen coordinates. |

<a name="details"></a>
## Detailed Description

A struct containing information about a display.

Definition at line [10094](final__platform__layer_8h_source#l10094) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a1a6fea2c9d967a41ac9cd73c7a09b1af"></a>
## id

```c
char fplDisplayInfo::id[FPL_MAX_NAME_LENGTH]
```

ID of the display.

Definition at line [10096](final__platform__layer_8h_source#l10096) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a72c66cda5334f9e351b65165d5214732"></a>
## isPrimary

```c
fpl_b32 fplDisplayInfo::isPrimary
```

Is primary display.

Definition at line [10104](final__platform__layer_8h_source#l10104) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a7e5992be5830c4ab16df045227aae9ce"></a>
## physicalSize

```c
fplWindowSize fplDisplayInfo::physicalSize
```

Actual absolute size in screen coordinates.

Definition at line [10102](final__platform__layer_8h_source#l10102) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a74a2a49f44f148c0b26e9e9270dd10fc"></a>
## virtualPosition

```c
fplWindowPosition fplDisplayInfo::virtualPosition
```

Virtual position in screen coordinates.

Definition at line [10100](final__platform__layer_8h_source#l10100) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a6e1bb656ccab696a97c3e375254d744a"></a>
## virtualSize

```c
fplWindowSize fplDisplayInfo::virtualSize
```

Virtual size in screen coordinates.

Definition at line [10098](final__platform__layer_8h_source#l10098) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
