An IPv6 address in network byte order. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint8_t | [bytes](#a2d2ee1fed668fc305f63675e93b354c2) \[16\]<br>The sixteen bytes of the address, bytes\[0\] is the highest byte of the first group. |
| uint16_t | [groups](#a2d346465bed489550015d294657741b7) \[8\]<br>The eight 16-bit groups in network byte order, convert them with [fplNetworkNetToHostU16()](Network-byte-order-conversion#ga39fdbbc912145278adef16da8d7c2ba9) before reading them. |

<a name="details"></a>
## Detailed Description

An IPv6 address in network byte order.

Definition at line [12648](final-platform-layer-h#l12648) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a2d2ee1fed668fc305f63675e93b354c2"></a>
## bytes

```c
uint8_t fplNetworkAddressIPv6::bytes[16]
```

The sixteen bytes of the address, bytes\[0\] is the highest byte of the first group.

Definition at line [12650](final-platform-layer-h#l12650) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a2d346465bed489550015d294657741b7"></a>
## groups

```c
uint16_t fplNetworkAddressIPv6::groups[8]
```

The eight 16-bit groups in network byte order, convert them with [fplNetworkNetToHostU16()](Network-byte-order-conversion#ga39fdbbc912145278adef16da8d7c2ba9) before reading them.

Definition at line [12652](final-platform-layer-h#l12652) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this union was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
