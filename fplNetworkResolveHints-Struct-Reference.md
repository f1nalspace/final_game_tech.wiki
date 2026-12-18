[fplNetworkResolveFlags](Network-endpoints-and-name-resolution#gaf5e3c95f492207ee6f1f2a5d88a2bf94) operator overloads for C++ [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394) | [family](#a79a261c39f039a711b23f7bb9414bf85)<br>Only this family or [fplNetworkAddressFamily_None](Network-basics#ggae27d3e673a5d721a82e93fc824e53394a2166053cfe07f034f3dc0997764b81b9) for IPv4 and IPv6, [fplNetworkAddressFamily_Local](Network-basics#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce) is not allowed. |
| [fplNetworkResolveFlags](Network-endpoints-and-name-resolution#gaf5e3c95f492207ee6f1f2a5d88a2bf94) | [flags](#ac99ea57f63d44a66cb6791891da3d7c6)<br>The [fplNetworkResolveFlags](Network-endpoints-and-name-resolution#gaf5e3c95f492207ee6f1f2a5d88a2bf94). |

<a name="details"></a>
## Detailed Description

[fplNetworkResolveFlags](Network-endpoints-and-name-resolution#gaf5e3c95f492207ee6f1f2a5d88a2bf94) operator overloads for C++

Stores the hints for [fplNetworkResolve()](Network-endpoints-and-name-resolution#ga50db770afea97aabab89dc43eeeb4fd7).

Definition at line [12836](final-platform-layer-h#l12836) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a79a261c39f039a711b23f7bb9414bf85"></a>
## family

```c
fplNetworkAddressFamily fplNetworkResolveHints::family
```

Only this family or [fplNetworkAddressFamily_None](Network-basics#ggae27d3e673a5d721a82e93fc824e53394a2166053cfe07f034f3dc0997764b81b9) for IPv4 and IPv6, [fplNetworkAddressFamily_Local](Network-basics#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce) is not allowed.

Definition at line [12838](final-platform-layer-h#l12838) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac99ea57f63d44a66cb6791891da3d7c6"></a>
## flags

```c
fplNetworkResolveFlags fplNetworkResolveHints::flags
```

The [fplNetworkResolveFlags](Network-endpoints-and-name-resolution#gaf5e3c95f492207ee6f1f2a5d88a2bf94).

Definition at line [12840](final-platform-layer-h#l12840) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
