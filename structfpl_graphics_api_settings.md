# fplGraphicsApiSettings Struct Reference

Stores graphics API settings. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| int | [dummy](#aaffa2ffd507b3f8cb31d40ff5816a025)<br>Padding field that prevents the struct from being empty when no graphics backends are enabled. |
| [fplOpenGLSettings](structfpl_open_g_l_settings) | [opengl](#a06b656ab5c577e834460b6ba71adfbea)<br>OpenGL settings. |
| [fplVulkanSettings](structfpl_vulkan_settings) | [vulkan](#aa058e729c389317f8839f718e1c03543)<br>Vulkan settings. |

<a name="details"></a>
## Detailed Description

Stores graphics API settings.

Definition at line [5985](final__platform__layer_8h_source#l05985) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aaffa2ffd507b3f8cb31d40ff5816a025"></a>
## dummy

```c
int fplGraphicsApiSettings::dummy
```

Padding field that prevents the struct from being empty when no graphics backends are enabled.

Definition at line [5995](final__platform__layer_8h_source#l05995) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a06b656ab5c577e834460b6ba71adfbea"></a>
## opengl

```c
fplOpenGLSettings fplGraphicsApiSettings::opengl
```

OpenGL settings.

Definition at line [5988](final__platform__layer_8h_source#l05988) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa058e729c389317f8839f718e1c03543"></a>
## vulkan

```c
fplVulkanSettings fplGraphicsApiSettings::vulkan
```

Vulkan settings.

Definition at line [5992](final__platform__layer_8h_source#l05992) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
