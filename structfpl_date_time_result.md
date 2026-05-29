# fplDateTimeResult Struct Reference

Stores the components for a date and time, that may be computed from a date time stamp. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint8_t | [day](#ac4d374dd36e59ff6d32265d5683fc8ae)<br>Day in range of 1-31. |
| uint8_t | [hour](#ab90b09aaba8535e65dd961ba8853554c)<br>Hour in range of 0-23. |
| uint16_t | [millisecond](#acf3cbce969ff045440faec8b10e65366)<br>Millisecond in range of 0-999. |
| uint8_t | [minute](#a027563a919cb3891be9d143277620456)<br>Minute in range of 0-59. |
| uint8_t | [month](#a8ded889eaf229d95dfe599887825bfc1)<br>Month in range of 1-12. |
| uint8_t | [padding](#aca0394e33a9d8a9e74f1f2daa7c94fff) \[7\]<br>Padding to align to 16-bytes. |
| uint8_t | [second](#aa40b01cace23e14cfc3859d979819e4e)<br>Second in range of 0-59. |
| uint16_t | [year](#a876efed25b084d4072b0da071d16f7a0)<br>Year in range of 0-9999. |

<a name="details"></a>
## Detailed Description

Stores the components for a date and time, that may be computed from a date time stamp.

Definition at line [4782](final__platform__layer_8h_source#l04782) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ac4d374dd36e59ff6d32265d5683fc8ae"></a>
## day

```c
uint8_t fplDateTimeResult::day
```

Day in range of 1-31.

Definition at line [4790](final__platform__layer_8h_source#l04790) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab90b09aaba8535e65dd961ba8853554c"></a>
## hour

```c
uint8_t fplDateTimeResult::hour
```

Hour in range of 0-23.

Definition at line [4792](final__platform__layer_8h_source#l04792) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="acf3cbce969ff045440faec8b10e65366"></a>
## millisecond

```c
uint16_t fplDateTimeResult::millisecond
```

Millisecond in range of 0-999.

Definition at line [4786](final__platform__layer_8h_source#l04786) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a027563a919cb3891be9d143277620456"></a>
## minute

```c
uint8_t fplDateTimeResult::minute
```

Minute in range of 0-59.

Definition at line [4794](final__platform__layer_8h_source#l04794) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8ded889eaf229d95dfe599887825bfc1"></a>
## month

```c
uint8_t fplDateTimeResult::month
```

Month in range of 1-12.

Definition at line [4788](final__platform__layer_8h_source#l04788) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aca0394e33a9d8a9e74f1f2daa7c94fff"></a>
## padding

```c
uint8_t fplDateTimeResult::padding[7]
```

Padding to align to 16-bytes.

Definition at line [4798](final__platform__layer_8h_source#l04798) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa40b01cace23e14cfc3859d979819e4e"></a>
## second

```c
uint8_t fplDateTimeResult::second
```

Second in range of 0-59.

Definition at line [4796](final__platform__layer_8h_source#l04796) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a876efed25b084d4072b0da071d16f7a0"></a>
## year

```c
uint16_t fplDateTimeResult::year
```

Year in range of 0-9999.

Definition at line [4784](final__platform__layer_8h_source#l04784) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
