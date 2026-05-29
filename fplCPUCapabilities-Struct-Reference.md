Container storing the capabilities of a CPU. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="af1ab2173ce61404b779c31e6c23af2f4"></a> union { |  |
| [fplARMCPUCapabilities](fplARMCPUCapabilities-Struct-Reference) [arm](#ac43e92d13694d76eaccdc65fba59def3) | <br>ARM CPU capabilities. [More...](#ac43e92d13694d76eaccdc65fba59def3) |
| uint8_t [unused](#ac2b982a59c8277767110ac667272f86e) \[28\] | <br>Unused. [More...](#ac2b982a59c8277767110ac667272f86e) |
| [fplX86CPUCapabilities](fplX86CPUCapabilities-Struct-Reference) [x86](#a4f640d5c0a8929b871fc75a73d3be56e) | <br>x86 CPU capabilities. [More...](#a4f640d5c0a8929b871fc75a73d3be56e) |
| }; |  |
| [fplCPUCapabilitiesType](Hardware-Infos#gad4710b74944b08a2ee221a3496e8349a) | [type](#a4841010a52198db46c15591bff92ac10)<br>The capabilities type. |

<a name="details"></a>
## Detailed Description

Container storing the capabilities of a CPU.

Definition at line [5660](final-platform-layer-h#l05660) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ac43e92d13694d76eaccdc65fba59def3"></a>
## arm

```c
fplARMCPUCapabilities fplCPUCapabilities::arm
```

ARM CPU capabilities.

Definition at line [5667](final-platform-layer-h#l05667) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4841010a52198db46c15591bff92ac10"></a>
## type

```c
fplCPUCapabilitiesType fplCPUCapabilities::type
```

The capabilities type.

Definition at line [5662](final-platform-layer-h#l05662) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac2b982a59c8277767110ac667272f86e"></a>
## unused

```c
uint8_t fplCPUCapabilities::unused[28]
```

Unused.

Definition at line [5669](final-platform-layer-h#l05669) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4f640d5c0a8929b871fc75a73d3be56e"></a>
## x86

```c
fplX86CPUCapabilities fplCPUCapabilities::x86
```

x86 CPU capabilities.

Definition at line [5665](final-platform-layer-h#l05665) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
