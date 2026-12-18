Stores log settings. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isInitialized](#aeb729f888a2e3753e26f2e7ebfed5191)<br>Is initialized (when set to false all values will be set to default values). |
| [fplLogLevel](Logging#ga179c7abfe9998d9bc45f75feffeccd9f) | [maxLevel](#ae768dfd41ed261a7f4a34cff34fb6092)<br>Maximum log level. |
| [fplLogWriter](fplLogWriter-Struct-Reference) | [writers](#a95ff6bcc82b6e71f96f165eb245a01bd) \[1\]<br>Single writer. |

<a name="details"></a>
## Detailed Description

Stores log settings.

Definition at line [7762](final-platform-layer-h#l07762) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aeb729f888a2e3753e26f2e7ebfed5191"></a>
## isInitialized

```c
fpl_b32 fplLogSettings::isInitialized
```

Is initialized (when set to false all values will be set to default values).

Definition at line [7791](final-platform-layer-h#l07791) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ae768dfd41ed261a7f4a34cff34fb6092"></a>
## maxLevel

```c
fplLogLevel fplLogSettings::maxLevel
```

Maximum log level.

Definition at line [7789](final-platform-layer-h#l07789) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a95ff6bcc82b6e71f96f165eb245a01bd"></a>
## writers

```c
fplLogWriter fplLogSettings::writers[1]
```

Single writer.

Definition at line [7786](final-platform-layer-h#l07786) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
