Stores the video requirements for the desired video backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| int | [dummy](#acbcd48bd06e992090e46dcbb0e9fa976)<br>Padding field that prevents the union from being empty. |
| [fplVideoRequirementsVulkan](fplVideoRequirementsVulkan-Struct-Reference) | [vulkan](#a735e8d13e13beaac44816e65fb303980)<br>The requirements for Vulkan backend. |

<a name="details"></a>
## Detailed Description

Stores the video requirements for the desired video backend.

Definition at line [11926](final-platform-layer-h#l11926) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="acbcd48bd06e992090e46dcbb0e9fa976"></a>
## dummy

```c
int fplVideoRequirements::dummy
```

Padding field that prevents the union from being empty.

Definition at line [11932](final-platform-layer-h#l11932) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a735e8d13e13beaac44816e65fb303980"></a>
## vulkan

```c
fplVideoRequirementsVulkan fplVideoRequirements::vulkan
```

The requirements for Vulkan backend.

Definition at line [11929](final-platform-layer-h#l11929) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this union was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
