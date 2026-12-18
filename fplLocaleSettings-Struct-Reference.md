Stores locale specific settings that may control how any string formatting is handled. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isCultureInvariant](#a2d53abb217fb737315a042df896d330f)<br>A flag indicating whether any string formatting should be culture invariant or not. Setting this to true, may overwrite the user locales such LC_ALL, LC_NUMERIC, LC_TIME temporary. |

<a name="details"></a>
## Detailed Description

Stores locale specific settings that may control how any string formatting is handled.

Definition at line [7554](final-platform-layer-h#l07554) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a2d53abb217fb737315a042df896d330f"></a>
## isCultureInvariant

```c
fpl_b32 fplLocaleSettings::isCultureInvariant
```

A flag indicating whether any string formatting should be culture invariant or not. Setting this to true, may overwrite the user locales such LC_ALL, LC_NUMERIC, LC_TIME temporary.

Definition at line [7556](final-platform-layer-h#l07556) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
