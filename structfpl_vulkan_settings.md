# fplVulkanSettings Struct Reference

Stores Vulkan video settings. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| const void \* | [allocator](#aa688e7efd8f6c0d0aedca78f5b2db3ff)<br>The Vulkan allocator (VkAllocationCallbacks). |
| [fplVersionInfo](structfpl_version_info) | [apiVersion](#a283b7a15fc28e5278a9993304b493e0b)<br>The preferred Vulkan API version (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null). |
| const char \* | [appName](#a6312154b5229cef431126fa80bd7c44d)<br>The application name (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null). |
| [fplVersionInfo](structfpl_version_info) | [appVersion](#a7954ca2e25ca400b1b59df7974cc47bd)<br>The application version (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null). |
| const char \* | [engineName](#a83827a7c6202bd9f86c5a955d76ade01)<br>The engine name (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null). |
| [fplVersionInfo](structfpl_version_info) | [engineVersion](#a024279e65de25c8d9a18da4d9eb0d7df)<br>The engine version (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null). |
| void \* | [instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3)<br>The Vulkan instance (VkInstance), when null it will be automatically created. |
| const char \* | [libraryFile](#a8a8dcbff0f7f68f9052740eada023918)<br>Custom Vulkan driver library file name/path (null = Default Vulkan library). |
| void \* | [userData](#a637ad645db8d43bd73f7ed81bc45779f)<br>Opaque user data that is passed to any validation layer callbacks. |
| [fplVulkanValidationLayerCallback](group___settings#gaaaff3c004b73d132c266955770b191a2) \* | [validationLayerCallback](#ab716e6f51f4595901a88030e52557bd4)<br>The validation layer callback [fplVulkanValidationLayerCallback](group___settings#gaaaff3c004b73d132c266955770b191a2). |
| [fplVulkanValidationLayerMode](group___settings#ga412ee2e3f118841596a96a64199b37dc) | [validationLayerMode](#a46399b53c1e0f5136faaaa9186ae38bb)<br>The validation layer mode [fplVulkanValidationLayerMode](group___settings#ga412ee2e3f118841596a96a64199b37dc). |
| [fplVulkanValidationSeverity](group___settings#gaf9255114ec4223d135b4f90963d89410) | [validationSeverity](#a9e2f8e32d8a8983811ea403f969ce774)<br>The validation severity [fplVulkanValidationSeverity](group___settings#gaf9255114ec4223d135b4f90963d89410). |

<a name="details"></a>
## Detailed Description

Stores Vulkan video settings.

Definition at line [5953](final__platform__layer_8h_source#l05953) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aa688e7efd8f6c0d0aedca78f5b2db3ff"></a>
## allocator

```c
const void* fplVulkanSettings::allocator
```

The Vulkan allocator (VkAllocationCallbacks).

Definition at line [5969](final__platform__layer_8h_source#l05969) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a283b7a15fc28e5278a9993304b493e0b"></a>
## apiVersion

```c
fplVersionInfo fplVulkanSettings::apiVersion
```

The preferred Vulkan API version (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null).

Definition at line [5959](final__platform__layer_8h_source#l05959) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a6312154b5229cef431126fa80bd7c44d"></a>
## appName

```c
const char* fplVulkanSettings::appName
```

The application name (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null).

Definition at line [5963](final__platform__layer_8h_source#l05963) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a7954ca2e25ca400b1b59df7974cc47bd"></a>
## appVersion

```c
fplVersionInfo fplVulkanSettings::appVersion
```

The application version (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null).

Definition at line [5955](final__platform__layer_8h_source#l05955) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a83827a7c6202bd9f86c5a955d76ade01"></a>
## engineName

```c
const char* fplVulkanSettings::engineName
```

The engine name (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null).

Definition at line [5965](final__platform__layer_8h_source#l05965) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a024279e65de25c8d9a18da4d9eb0d7df"></a>
## engineVersion

```c
fplVersionInfo fplVulkanSettings::engineVersion
```

The engine version (only required if [fplVulkanSettings::instanceHandle](#a708f1c04a3683b747a9bf8f427dda1d3) is null).

Definition at line [5957](final__platform__layer_8h_source#l05957) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a708f1c04a3683b747a9bf8f427dda1d3"></a>
## instanceHandle

```c
void* fplVulkanSettings::instanceHandle
```

The Vulkan instance (VkInstance), when null it will be automatically created.

Definition at line [5967](final__platform__layer_8h_source#l05967) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8a8dcbff0f7f68f9052740eada023918"></a>
## libraryFile

```c
const char* fplVulkanSettings::libraryFile
```

Custom Vulkan driver library file name/path (null = Default Vulkan library).

Definition at line [5961](final__platform__layer_8h_source#l05961) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a637ad645db8d43bd73f7ed81bc45779f"></a>
## userData

```c
void* fplVulkanSettings::userData
```

Opaque user data that is passed to any validation layer callbacks.

Definition at line [5973](final__platform__layer_8h_source#l05973) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab716e6f51f4595901a88030e52557bd4"></a>
## validationLayerCallback

```c
fplVulkanValidationLayerCallback* fplVulkanSettings::validationLayerCallback
```

The validation layer callback [fplVulkanValidationLayerCallback](group___settings#gaaaff3c004b73d132c266955770b191a2).

Definition at line [5971](final__platform__layer_8h_source#l05971) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a46399b53c1e0f5136faaaa9186ae38bb"></a>
## validationLayerMode

```c
fplVulkanValidationLayerMode fplVulkanSettings::validationLayerMode
```

The validation layer mode [fplVulkanValidationLayerMode](group___settings#ga412ee2e3f118841596a96a64199b37dc).

Definition at line [5975](final__platform__layer_8h_source#l05975) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9e2f8e32d8a8983811ea403f969ce774"></a>
## validationSeverity

```c
fplVulkanValidationSeverity fplVulkanSettings::validationSeverity
```

The validation severity [fplVulkanValidationSeverity](group___settings#gaf9255114ec4223d135b4f90963d89410).

Definition at line [5977](final__platform__layer_8h_source#l05977) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
