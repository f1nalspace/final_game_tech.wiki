# fplCPUCapabilities Struct Reference

Container storing the capabilities of a CPU. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="af1ab2173ce61404b779c31e6c23af2f4"></a> union { |  |
| [fplARMCPUCapabilities](structfpl_a_r_m_c_p_u_capabilities) [arm](#ac43e92d13694d76eaccdc65fba59def3) | <br>ARM CPU capabilities. [More...](#ac43e92d13694d76eaccdc65fba59def3) |
| uint8_t [unused](#ac2b982a59c8277767110ac667272f86e) \[28\] | <br>Unused. [More...](#ac2b982a59c8277767110ac667272f86e) |
| [fplX86CPUCapabilities](structfpl_x86_c_p_u_capabilities) [x86](#a4f640d5c0a8929b871fc75a73d3be56e) | <br>x86 CPU capabilities. [More...](#a4f640d5c0a8929b871fc75a73d3be56e) |
| }; |  |
| [fplCPUCapabilitiesType](group___hardware#gad4710b74944b08a2ee221a3496e8349a) | [type](#a4841010a52198db46c15591bff92ac10)<br>The capabilities type. |

<a name="details"></a>
## Detailed Description

Container storing the capabilities of a CPU.

Definition at line [5660](final__platform__layer_8h_source#l05660) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ac43e92d13694d76eaccdc65fba59def3"></a>
## arm

```c
fplARMCPUCapabilities fplCPUCapabilities::arm
```

ARM CPU capabilities.

Definition at line [5667](final__platform__layer_8h_source#l05667) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a4841010a52198db46c15591bff92ac10"></a>
## type

```c
fplCPUCapabilitiesType fplCPUCapabilities::type
```

The capabilities type.

Definition at line [5662](final__platform__layer_8h_source#l05662) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ac2b982a59c8277767110ac667272f86e"></a>
## unused

```c
uint8_t fplCPUCapabilities::unused[28]
```

Unused.

Definition at line [5669](final__platform__layer_8h_source#l05669) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a4f640d5c0a8929b871fc75a73d3be56e"></a>
## x86

```c
fplX86CPUCapabilities fplCPUCapabilities::x86
```

x86 CPU capabilities.

Definition at line [5665](final__platform__layer_8h_source#l05665) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
