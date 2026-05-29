# fplDateTimeCreationResult Struct Reference

Stores the result of a date time creation. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplDateTime](structfpl_date_time) | [dateTime](#a906cf43fc0620b66b704c02260e63cd6)<br>The resulting date time. |
| [fplDateTimeErrors](group___timings#gac4fcb2442ccecf56701ce972c62c5ab7) | [errors](#a3ae6a09cd70c803cb41fbfcb03ada8a3)<br>The creation error flags. |
| uint8_t | [padding](#ac33e7a9c26efdfb4eb4e22d0c9eff08b) \[3\]<br>Alignment padding. |
| bool | [success](#a7ced8e6b9841146b814f4ee999e398b9)<br>A value indicating whether the creation was successful or not. |

<a name="details"></a>
## Detailed Description

Stores the result of a date time creation.

Definition at line [4752](final__platform__layer_8h_source#l04752) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a906cf43fc0620b66b704c02260e63cd6"></a>
## dateTime

```c
fplDateTime fplDateTimeCreationResult::dateTime
```

The resulting date time.

Definition at line [4754](final__platform__layer_8h_source#l04754) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3ae6a09cd70c803cb41fbfcb03ada8a3"></a>
## errors

```c
fplDateTimeErrors fplDateTimeCreationResult::errors
```

The creation error flags.

Definition at line [4756](final__platform__layer_8h_source#l04756) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ac33e7a9c26efdfb4eb4e22d0c9eff08b"></a>
## padding

```c
uint8_t fplDateTimeCreationResult::padding[3]
```

Alignment padding.

Definition at line [4760](final__platform__layer_8h_source#l04760) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a7ced8e6b9841146b814f4ee999e398b9"></a>
## success

```c
bool fplDateTimeCreationResult::success
```

A value indicating whether the creation was successful or not.

Definition at line [4758](final__platform__layer_8h_source#l04758) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
