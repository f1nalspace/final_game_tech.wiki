# fplMemoryAllocationSettings Struct Reference

Stores settings for memory allocation usage. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_memory_allocate_callback](group___settings#ga96104e051a5b0214b64104163dcf5894) \* | [allocateCallback](#ae7d27406821a91a2144cba273c5ccf6a)<br>Callback for allocating memory. |
| [fplMemoryAllocationMode](group___settings#ga66afd44b120695731984f654a77d38b8) | [mode](#ae948dd2e7f1500af93a16c9c30fa0f7c)<br>Memory allocation mode. |
| [fpl_memory_release_callback](group___settings#ga517f19ef3e432b7e2b7758c77548053d) \* | [releaseCallback](#a0752b64103bfccb549ee8eae50edfe16)<br>Callback for releasing memory. |
| void \* | [userData](#a695239792955fa116b579b256d06f44a)<br>User data passed through callbacks. |

<a name="details"></a>
## Detailed Description

Stores settings for memory allocation usage.

Definition at line [6844](final__platform__layer_8h_source#l06844) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ae7d27406821a91a2144cba273c5ccf6a"></a>
## allocateCallback

```c
fpl_memory_allocate_callback* fplMemoryAllocationSettings::allocateCallback
```

Callback for allocating memory.

Definition at line [6848](final__platform__layer_8h_source#l06848) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ae948dd2e7f1500af93a16c9c30fa0f7c"></a>
## mode

```c
fplMemoryAllocationMode fplMemoryAllocationSettings::mode
```

Memory allocation mode.

Definition at line [6846](final__platform__layer_8h_source#l06846) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0752b64103bfccb549ee8eae50edfe16"></a>
## releaseCallback

```c
fpl_memory_release_callback* fplMemoryAllocationSettings::releaseCallback
```

Callback for releasing memory.

Definition at line [6850](final__platform__layer_8h_source#l06850) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a695239792955fa116b579b256d06f44a"></a>
## userData

```c
void* fplMemoryAllocationSettings::userData
```

User data passed through callbacks.

Definition at line [6852](final__platform__layer_8h_source#l06852) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
