An IPv4 address in network byte order. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint8_t | [bytes](#aebd05e56433f5b2d737404ec9f6f875f) \[4\]<br>The four numbers of the address, bytes\[0\] is the first number of the text form (127 for "127.0.0.1"). |
| uint32_t | [value](#a5e8f3744293e3b028f6548eff57cbe00)<br>The same four bytes as one 32-bit value in network byte order, convert it with [fplNetworkNetToHostU32()](Network-byte-order-conversion#ga50a3af5840434aae85fc198e1b5ef0eb) before doing arithmetic. |

<a name="details"></a>
## Detailed Description

An IPv4 address in network byte order.

Definition at line [12574](final-platform-layer-h#l12574) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aebd05e56433f5b2d737404ec9f6f875f"></a>
## bytes

```c
uint8_t fplNetworkAddressIPv4::bytes[4]
```

The four numbers of the address, bytes\[0\] is the first number of the text form (127 for "127.0.0.1").

Definition at line [12576](final-platform-layer-h#l12576) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a5e8f3744293e3b028f6548eff57cbe00"></a>
## value

```c
uint32_t fplNetworkAddressIPv4::value
```

The same four bytes as one 32-bit value in network byte order, convert it with [fplNetworkNetToHostU32()](Network-byte-order-conversion#ga50a3af5840434aae85fc198e1b5ef0eb) before doing arithmetic.

Definition at line [12578](final-platform-layer-h#l12578) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this union was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
