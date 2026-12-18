Stores the reply of [fplNetworkPing()](Network-ICMP-ping#ga99e20d9b973fa95a31749225f1affe2b). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [replyPayloadSize](#a8b2f7e6377db35029ce163340acb8b6c)<br>The number of payload bytes of the reply. |
| [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) | [responder](#a8bc81a2009b5d28cc1edac32f6e18e52)<br>The [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) that has answered, the port is zero. |
| uint64_t | [roundTripMicroseconds](#ae3969eeb1d7ef00cde87e7015f7f702d)<br>The round trip time in microseconds, measured by FPL around the request. |
| uint8_t | [timeToLive](#ac072dd82f0ba53dcdf91dff0975d77e4)<br>The time-to-live (IPv4) or hop limit (IPv6) of the reply, zero when the platform does not report it. |

<a name="details"></a>
## Detailed Description

Stores the reply of [fplNetworkPing()](Network-ICMP-ping#ga99e20d9b973fa95a31749225f1affe2b).

Definition at line [13231](final-platform-layer-h#l13231) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a8b2f7e6377db35029ce163340acb8b6c"></a>
## replyPayloadSize

```c
uint32_t fplNetworkPingResult::replyPayloadSize
```

The number of payload bytes of the reply.

Definition at line [13237](final-platform-layer-h#l13237) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8bc81a2009b5d28cc1edac32f6e18e52"></a>
## responder

```c
fplNetworkEndpoint fplNetworkPingResult::responder
```

The [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) that has answered, the port is zero.

Definition at line [13233](final-platform-layer-h#l13233) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ae3969eeb1d7ef00cde87e7015f7f702d"></a>
## roundTripMicroseconds

```c
uint64_t fplNetworkPingResult::roundTripMicroseconds
```

The round trip time in microseconds, measured by FPL around the request.

Definition at line [13235](final-platform-layer-h#l13235) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac072dd82f0ba53dcdf91dff0975d77e4"></a>
## timeToLive

```c
uint8_t fplNetworkPingResult::timeToLive
```

The time-to-live (IPv4) or hop limit (IPv6) of the reply, zero when the platform does not report it.

Definition at line [13239](final-platform-layer-h#l13239) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
