[fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367) operator overloads for C++ [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394) | [family](#a60afa1aaf556486ae1d0a78f43726968)<br>The [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394) the socket was created with. |
| [fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367) | [flags](#a77910f945af8cb3652143a3c8d6d6092)<br>The [fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367), [fplNetworkSocketFlags_NonBlocking](Network-sockets#gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d) follows [fplNetworkSocketSetBlocking()](Network-sockets#ga0f7bdd50cea2516d366ccd1b1669cb76). |
| [fplInternalSocketHandle](fplInternalSocketHandle-Union-Reference) | [internalHandle](#a75eb7258dd379cacf67059d4bce11881)<br>The internal socket handle. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isValid](#a69346f43187c49a763ad964f0a1a8253)<br>The socket is valid. |
| [fplNetworkSocketType](Network-basics#ga43cc6906cbac5639d2b64809d8a64f1f) | [type](#a79afd30eec42bc8d2b1df597ac929903)<br>The [fplNetworkSocketType](Network-basics#ga43cc6906cbac5639d2b64809d8a64f1f) the socket was created with. |

<a name="details"></a>
## Detailed Description

[fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367) operator overloads for C++

The socket handle structure.

> **Note:** Sockets are never inherited by child processes started with
> 
> [fplProcessStart()](Process-functions#ga29aee2274bc4d7e0bf6405bb4fd88fb8)
> .

Definition at line [12903](final-platform-layer-h#l12903) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a60afa1aaf556486ae1d0a78f43726968"></a>
## family

```c
fplNetworkAddressFamily fplNetworkSocket::family
```

The [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394) the socket was created with.

Definition at line [12907](final-platform-layer-h#l12907) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a77910f945af8cb3652143a3c8d6d6092"></a>
## flags

```c
fplNetworkSocketFlags fplNetworkSocket::flags
```

The [fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367), [fplNetworkSocketFlags_NonBlocking](Network-sockets#gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d) follows [fplNetworkSocketSetBlocking()](Network-sockets#ga0f7bdd50cea2516d366ccd1b1669cb76).

Definition at line [12911](final-platform-layer-h#l12911) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a75eb7258dd379cacf67059d4bce11881"></a>
## internalHandle

```c
fplInternalSocketHandle fplNetworkSocket::internalHandle
```

The internal socket handle.

Definition at line [12905](final-platform-layer-h#l12905) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a69346f43187c49a763ad964f0a1a8253"></a>
## isValid

```c
fpl_b32 fplNetworkSocket::isValid
```

The socket is valid.

Definition at line [12913](final-platform-layer-h#l12913) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a79afd30eec42bc8d2b1df597ac929903"></a>
## type

```c
fplNetworkSocketType fplNetworkSocket::type
```

The [fplNetworkSocketType](Network-basics#ga43cc6906cbac5639d2b64809d8a64f1f) the socket was created with.

Definition at line [12909](final-platform-layer-h#l12909) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
