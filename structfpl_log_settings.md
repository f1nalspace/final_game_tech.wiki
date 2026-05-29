# fplLogSettings Struct Reference

Stores log settings. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isInitialized](#aeb729f888a2e3753e26f2e7ebfed5191)<br>Is initialized (when set to false all values will be set to default values). |
| [fplLogLevel](group___logging#ga179c7abfe9998d9bc45f75feffeccd9f) | [maxLevel](#ae768dfd41ed261a7f4a34cff34fb6092)<br>Maximum log level. |
| [fplLogWriter](structfpl_log_writer) | [writers](#a95ff6bcc82b6e71f96f165eb245a01bd) \[1\]<br>Single writer. |

<a name="details"></a>
## Detailed Description

Stores log settings.

Definition at line [7066](final__platform__layer_8h_source#l07066) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aeb729f888a2e3753e26f2e7ebfed5191"></a>
## isInitialized

```c
fpl_b32 fplLogSettings::isInitialized
```

Is initialized (when set to false all values will be set to default values).

Definition at line [7093](final__platform__layer_8h_source#l07093) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ae768dfd41ed261a7f4a34cff34fb6092"></a>
## maxLevel

```c
fplLogLevel fplLogSettings::maxLevel
```

Maximum log level.

Definition at line [7091](final__platform__layer_8h_source#l07091) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a95ff6bcc82b6e71f96f165eb245a01bd"></a>
## writers

```c
fplLogWriter fplLogSettings::writers[1]
```

Single writer.

Definition at line [7088](final__platform__layer_8h_source#l07088) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
