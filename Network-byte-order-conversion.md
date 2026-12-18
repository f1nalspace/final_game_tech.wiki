This category contains functions for converting values between the host byte order and the network byte order (big-endian). [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint16_t | [fplNetworkHostToNetU16](#gaaff049217f621d0bbe92ef3322762c34) (const uint16_t hostValue)<br>Converts a 16-bit unsigned integer from the host byte order into the network byte order (big-endian). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplNetworkHostToNetU32](#ga60b87ebf74879bc22e5c7db7b5921fca) (const uint32_t hostValue)<br>Converts a 32-bit unsigned integer from the host byte order into the network byte order (big-endian). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint64_t | [fplNetworkHostToNetU64](#ga3b27dfe6118976a8fb480c09a159525d) (const uint64_t hostValue)<br>Converts a 64-bit unsigned integer from the host byte order into the network byte order (big-endian). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint16_t | [fplNetworkNetToHostU16](#ga39fdbbc912145278adef16da8d7c2ba9) (const uint16_t networkValue)<br>Converts a 16-bit unsigned integer from the network byte order (big-endian) into the host byte order. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplNetworkNetToHostU32](#ga50a3af5840434aae85fc198e1b5ef0eb) (const uint32_t networkValue)<br>Converts a 32-bit unsigned integer from the network byte order (big-endian) into the host byte order. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint64_t | [fplNetworkNetToHostU64](#gadac63a089f26456e761a1dc71b1d6b64) (const uint64_t networkValue)<br>Converts a 64-bit unsigned integer from the network byte order (big-endian) into the host byte order. |

<a name="details"></a>
## Detailed Description

This category contains functions for converting values between the host byte order and the network byte order (big-endian).

> **Note:** These functions are pure: they need neither
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> nor
> 
> [fplInitFlags_Network](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daf5d018cc23ab7e332965395105ef7b9f)
> and are available even with FPL_NO_NETWORK.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaaff049217f621d0bbe92ef3322762c34"></a>
## fplNetworkHostToNetU16()

```c
fpl_common_api uint16_t fplNetworkHostToNetU16 ( const uint16_t hostValue)
```

Converts a 16-bit unsigned integer from the host byte order into the network byte order (big-endian).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | hostValue | The value in host byte order. |

> **Returns:** Returns the value in network byte order.

<a name="ga60b87ebf74879bc22e5c7db7b5921fca"></a>
## fplNetworkHostToNetU32()

```c
fpl_common_api uint32_t fplNetworkHostToNetU32 ( const uint32_t hostValue)
```

Converts a 32-bit unsigned integer from the host byte order into the network byte order (big-endian).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | hostValue | The value in host byte order. |

> **Returns:** Returns the value in network byte order.

<a name="ga3b27dfe6118976a8fb480c09a159525d"></a>
## fplNetworkHostToNetU64()

```c
fpl_common_api uint64_t fplNetworkHostToNetU64 ( const uint64_t hostValue)
```

Converts a 64-bit unsigned integer from the host byte order into the network byte order (big-endian).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | hostValue | The value in host byte order. |

> **Returns:** Returns the value in network byte order.

<a name="ga39fdbbc912145278adef16da8d7c2ba9"></a>
## fplNetworkNetToHostU16()

```c
fpl_common_api uint16_t fplNetworkNetToHostU16 ( const uint16_t networkValue)
```

Converts a 16-bit unsigned integer from the network byte order (big-endian) into the host byte order.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkValue | The value in network byte order. |

> **Returns:** Returns the value in host byte order.

<a name="ga50a3af5840434aae85fc198e1b5ef0eb"></a>
## fplNetworkNetToHostU32()

```c
fpl_common_api uint32_t fplNetworkNetToHostU32 ( const uint32_t networkValue)
```

Converts a 32-bit unsigned integer from the network byte order (big-endian) into the host byte order.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkValue | The value in network byte order. |

> **Returns:** Returns the value in host byte order.

<a name="gadac63a089f26456e761a1dc71b1d6b64"></a>
## fplNetworkNetToHostU64()

```c
fpl_common_api uint64_t fplNetworkNetToHostU64 ( const uint64_t networkValue)
```

Converts a 64-bit unsigned integer from the network byte order (big-endian) into the host byte order.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkValue | The value in network byte order. |

> **Returns:** Returns the value in host byte order.
