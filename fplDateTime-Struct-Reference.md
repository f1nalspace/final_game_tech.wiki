Stores a date and time with milliseconds, including the UTC offset. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint64_t | [epoch](#a2c73c779c189efdbf31dab2a875b88c6)<br>Unix epoch in seconds since 1970-01-01 00:00:00. Unsigned because pre-1970 dates are not supported. |
| uint32_t | [milliseconds](#acc81ee6290bfbabbbd2926dbca901dbb)<br>Milliseconds that are added after the epoch. |
| int32_t | [utcOffset](#a1772e0a81d59462567d2432b386bb4d4)<br>UTC offset in minutes, to convert back into UTC format. This is zero when the date time is UTC or +0. |

<a name="details"></a>
## Detailed Description

Stores a date and time with milliseconds, including the UTC offset.

> **Note:** Pre-1970 dates are intentionally not supported —
> 
> [epoch](#a2c73c779c189efdbf31dab2a875b88c6)
> is unsigned and
> 
> [fplDateTimeCreate](Timing-functions#ga19fc45fb6928f176a23341e51bc0f20f)
> rejects
> 
> year &lt; 1970
> .

Definition at line [5311](final-platform-layer-h#l05311) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a2c73c779c189efdbf31dab2a875b88c6"></a>
## epoch

```c
uint64_t fplDateTime::epoch
```

Unix epoch in seconds since 1970-01-01 00:00:00. Unsigned because pre-1970 dates are not supported.

Definition at line [5313](final-platform-layer-h#l05313) of file [final_platform_layer.h](final-platform-layer-h).

<a name="acc81ee6290bfbabbbd2926dbca901dbb"></a>
## milliseconds

```c
uint32_t fplDateTime::milliseconds
```

Milliseconds that are added after the epoch.

Definition at line [5315](final-platform-layer-h#l05315) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a1772e0a81d59462567d2432b386bb4d4"></a>
## utcOffset

```c
int32_t fplDateTime::utcOffset
```

UTC offset in minutes, to convert back into UTC format. This is zero when the date time is UTC or +0.

Definition at line [5317](final-platform-layer-h#l05317) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
