Stores settings for memory allocation usage. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_memory_allocate_callback](Settings-Configurations#ga96104e051a5b0214b64104163dcf5894) \* | [allocateCallback](#ae7d27406821a91a2144cba273c5ccf6a)<br>Callback for allocating memory. |
| [fplMemoryAllocationMode](Settings-Configurations#ga66afd44b120695731984f654a77d38b8) | [mode](#ae948dd2e7f1500af93a16c9c30fa0f7c)<br>Memory allocation mode. |
| [fpl_memory_release_callback](Settings-Configurations#ga517f19ef3e432b7e2b7758c77548053d) \* | [releaseCallback](#a0752b64103bfccb549ee8eae50edfe16)<br>Callback for releasing memory. |
| void \* | [userData](#a695239792955fa116b579b256d06f44a)<br>User data passed through callbacks. |

<a name="details"></a>
## Detailed Description

Stores settings for memory allocation usage.

Definition at line [7528](final-platform-layer-h#l07528) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ae7d27406821a91a2144cba273c5ccf6a"></a>
## allocateCallback

```c
fpl_memory_allocate_callback* fplMemoryAllocationSettings::allocateCallback
```

Callback for allocating memory.

Definition at line [7532](final-platform-layer-h#l07532) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ae948dd2e7f1500af93a16c9c30fa0f7c"></a>
## mode

```c
fplMemoryAllocationMode fplMemoryAllocationSettings::mode
```

Memory allocation mode.

Definition at line [7530](final-platform-layer-h#l07530) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0752b64103bfccb549ee8eae50edfe16"></a>
## releaseCallback

```c
fpl_memory_release_callback* fplMemoryAllocationSettings::releaseCallback
```

Callback for releasing memory.

Definition at line [7534](final-platform-layer-h#l07534) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a695239792955fa116b579b256d06f44a"></a>
## userData

```c
void* fplMemoryAllocationSettings::userData
```

User data passed through callbacks.

Definition at line [7536](final-platform-layer-h#l07536) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
