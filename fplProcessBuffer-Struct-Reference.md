Stores a captured text block, allocated by FPL and released by [fplProcessFreeResult()](Process-functions#gae4c9cd46e8d4b2c41875d7ee6a0bd23f). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| size_t | [len](#a558af8a2c9282fc7fb72ebcd027d7d14)<br>The number of characters, without the null-terminator. |
| char \* | [text](#a2f88bf3d77a1ab8915be3ea3076363b4)<br>The null-terminated text or fpl_null when nothing was captured. |

<a name="details"></a>
## Detailed Description

Stores a captured text block, allocated by FPL and released by [fplProcessFreeResult()](Process-functions#gae4c9cd46e8d4b2c41875d7ee6a0bd23f).

Definition at line [8168](final-platform-layer-h#l08168) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a558af8a2c9282fc7fb72ebcd027d7d14"></a>
## len

```c
size_t fplProcessBuffer::len
```

The number of characters, without the null-terminator.

Definition at line [8172](final-platform-layer-h#l08172) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a2f88bf3d77a1ab8915be3ea3076363b4"></a>
## text

```c
char* fplProcessBuffer::text
```

The null-terminated text or fpl_null when nothing was captured.

Definition at line [8170](final-platform-layer-h#l08170) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
