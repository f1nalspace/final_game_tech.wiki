# fplFilePermissions Union Reference

[fplFilePermissionMasks](group___files#ga59c3af14b7a224261a59f25891a51477) operator overloads for C++. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="aa4634f5870bbe66b48930178ab6aed39"></a> struct { |  |
| uint8_t [group](#ae4a31032d53981aa2e21bf667b021491) | <br>Group flags. [More...](#ae4a31032d53981aa2e21bf667b021491) |
| uint8_t [owner](#a8b5e314d82c0b3e0d8daeaa2f977d57b) | <br>Owner flags. [More...](#a8b5e314d82c0b3e0d8daeaa2f977d57b) |
| uint8_t [unused](#a3c545e1462c2d00ee5d931fe0de63947) | <br>Unused. [More...](#a3c545e1462c2d00ee5d931fe0de63947) |
| uint8_t [user](#ab62c39db82e628d2d8d3cb9d9dce9a56) | <br>User flags. [More...](#ab62c39db82e628d2d8d3cb9d9dce9a56) |
| }; |  |
| uint32_t | [umask](#a71b20ec0c4f9c68d218c927218ab11ec)<br>UMask. |

<a name="details"></a>
## Detailed Description

[fplFilePermissionMasks](group___files#ga59c3af14b7a224261a59f25891a51477) operator overloads for C++.

A union containing the file permissions (UMask).

Definition at line [8174](final__platform__layer_8h_source#l08174) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ae4a31032d53981aa2e21bf667b021491"></a>
## group

```c
uint8_t fplFilePermissions::group
```

Group flags.

Definition at line [8179](final__platform__layer_8h_source#l08179) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8b5e314d82c0b3e0d8daeaa2f977d57b"></a>
## owner

```c
uint8_t fplFilePermissions::owner
```

Owner flags.

Definition at line [8181](final__platform__layer_8h_source#l08181) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a71b20ec0c4f9c68d218c927218ab11ec"></a>
## umask

```c
uint32_t fplFilePermissions::umask
```

UMask.

Definition at line [8186](final__platform__layer_8h_source#l08186) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3c545e1462c2d00ee5d931fe0de63947"></a>
## unused

```c
uint8_t fplFilePermissions::unused
```

Unused.

Definition at line [8183](final__platform__layer_8h_source#l08183) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab62c39db82e628d2d8d3cb9d9dce9a56"></a>
## user

```c
uint8_t fplFilePermissions::user
```

User flags.

Definition at line [8177](final__platform__layer_8h_source#l08177) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this union was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
