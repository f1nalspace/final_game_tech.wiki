[fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) operator overloads for C++ [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \* | [networkSocket](#aed5e355fac2652279d06642fc3567834)<br>Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference) or fpl_null for an entry that is skipped. |
| [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) | [requestedFlags](#a887ee2772cbcd84e6cbe8efe90b23930)<br>The [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) to wait for, only [fplNetworkPollFlags_Read](Network-polling#gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2) and [fplNetworkPollFlags_Write](Network-polling#gga9b364ddcbd48930fd847a0425275c780a3ae3fed577aed7b82ab5691d18e8f830) are used. |
| [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) | [returnedFlags](#ac7a0647cf268e9f8be01ac4460e4497b)<br>The [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) that occurred, written by [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7). |
| void \* | [userData](#a7ddf0efad47b3d763f66edc8a9b05ae7)<br>Opaque user data, not touched by FPL. |

<a name="details"></a>
## Detailed Description

[fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) operator overloads for C++

Stores one socket for [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7).

Definition at line [13093](final-platform-layer-h#l13093) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aed5e355fac2652279d06642fc3567834"></a>
## networkSocket

```c
const fplNetworkSocket* fplNetworkPollEntry::networkSocket
```

Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference) or fpl_null for an entry that is skipped.

Definition at line [13095](final-platform-layer-h#l13095) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a887ee2772cbcd84e6cbe8efe90b23930"></a>
## requestedFlags

```c
fplNetworkPollFlags fplNetworkPollEntry::requestedFlags
```

The [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) to wait for, only [fplNetworkPollFlags_Read](Network-polling#gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2) and [fplNetworkPollFlags_Write](Network-polling#gga9b364ddcbd48930fd847a0425275c780a3ae3fed577aed7b82ab5691d18e8f830) are used.

Definition at line [13099](final-platform-layer-h#l13099) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac7a0647cf268e9f8be01ac4460e4497b"></a>
## returnedFlags

```c
fplNetworkPollFlags fplNetworkPollEntry::returnedFlags
```

The [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) that occurred, written by [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7).

Definition at line [13101](final-platform-layer-h#l13101) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7ddf0efad47b3d763f66edc8a9b05ae7"></a>
## userData

```c
void* fplNetworkPollEntry::userData
```

Opaque user data, not touched by FPL.

Definition at line [13097](final-platform-layer-h#l13097) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
