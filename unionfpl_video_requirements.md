# fplVideoRequirements Union Reference

Stores the video requirements for the desired video backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| int | [dummy](#acbcd48bd06e992090e46dcbb0e9fa976)<br>Padding field that prevents the union from being empty. |
| [fplVideoRequirementsVulkan](structfpl_video_requirements_vulkan) | [vulkan](#a735e8d13e13beaac44816e65fb303980)<br>The requirements for Vulkan backend. |

<a name="details"></a>
## Detailed Description

Stores the video requirements for the desired video backend.

Definition at line [10358](final__platform__layer_8h_source#l10358) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="acbcd48bd06e992090e46dcbb0e9fa976"></a>
## dummy

```c
int fplVideoRequirements::dummy
```

Padding field that prevents the union from being empty.

Definition at line [10364](final__platform__layer_8h_source#l10364) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a735e8d13e13beaac44816e65fb303980"></a>
## vulkan

```c
fplVideoRequirementsVulkan fplVideoRequirements::vulkan
```

The requirements for Vulkan backend.

Definition at line [10361](final__platform__layer_8h_source#l10361) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this union was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
