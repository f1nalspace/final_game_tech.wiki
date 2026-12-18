Stores an endpoint: an IPv4/IPv6 address with a port, or the path of a local socket. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [\[union\].__unnamed0__](fplNetworkEndpoint-union-unnamed0-Union-Reference) |

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="adad5be6566fe3e4ff9e37b2b23a27c88"></a> [union](fplNetworkEndpoint-union-unnamed0-Union-Reference) |  |
| [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394) | [family](#a670a4d1ad395396d0161aee9743ccf3b)<br>The [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394). |
| uint16_t | [port](#a304d3af91d8dda632c5171dec7c6ae66)<br>The port in host byte order, unused for [fplNetworkAddressFamily_Local](Network-basics#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce). |
| uint32_t | [scopeId](#ac8154d415b92c39711b147aef140889f)<br>The IPv6 scope id (the index of the network interface) for link-local addresses, zero otherwise. |

<a name="details"></a>
## Detailed Description

Stores an endpoint: an IPv4/IPv6 address with a port, or the path of a local socket.

Definition at line [12743](final-platform-layer-h#l12743) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a670a4d1ad395396d0161aee9743ccf3b"></a>
## family

```c
fplNetworkAddressFamily fplNetworkEndpoint::family
```

The [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394).

Definition at line [12755](final-platform-layer-h#l12755) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a304d3af91d8dda632c5171dec7c6ae66"></a>
## port

```c
uint16_t fplNetworkEndpoint::port
```

The port in host byte order, unused for [fplNetworkAddressFamily_Local](Network-basics#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce).

Definition at line [12757](final-platform-layer-h#l12757) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac8154d415b92c39711b147aef140889f"></a>
## scopeId

```c
uint32_t fplNetworkEndpoint::scopeId
```

The IPv6 scope id (the index of the network interface) for link-local addresses, zero otherwise.

Definition at line [12753](final-platform-layer-h#l12753) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
