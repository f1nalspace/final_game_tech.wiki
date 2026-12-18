This category contains the endpoint type (an address with a port or the path of a local socket) and the name resolution. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference)<br>Stores an endpoint: an IPv4/IPv6 address with a port, or the path of a local socket. [More...](fplNetworkEndpoint-Struct-Reference#details) |
| union | [fplNetworkEndpoint::\[union\].__unnamed0__](fplNetworkEndpoint-union-unnamed0-Union-Reference) |
| struct | [fplNetworkResolveHints](fplNetworkResolveHints-Struct-Reference)<br>[fplNetworkResolveFlags](#gaf5e3c95f492207ee6f1f2a5d88a2bf94) operator overloads for C++ [More...](fplNetworkResolveHints-Struct-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_NETWORK_ENDPOINT_STRING_MAX_LENGTH](#gaa31161c9f62c130a700210305a62d3d7)<br>The maximum number of characters of any endpoint in text form, including the null-terminator; covers "\[address%scope\]:port" and every local socket path. |
| #define | [FPL_NETWORK_LOCAL_PATH_MAX_LENGTH](#ga799979827319311dcf3eddffa2e6956a)<br>The maximum number of characters of a local socket path, including the null-terminator (sun_path of Linux and Windows). |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplNetworkResolveFlags](#gaf5e3c95f492207ee6f1f2a5d88a2bf94) { [fplNetworkResolveFlags_None](#ggaf5e3c95f492207ee6f1f2a5d88a2bf94afc77aef0ea8d710dec38027c91728db6) , [fplNetworkResolveFlags_NumericOnly](#ggaf5e3c95f492207ee6f1f2a5d88a2bf94a057eae4527fa068745317d8c13b34e09) , [fplNetworkResolveFlags_Passive](#ggaf5e3c95f492207ee6f1f2a5d88a2bf94a6a206de4537501d2cf4edb797d63bca4) , [fplNetworkResolveFlags_ConfiguredOnly](#ggaf5e3c95f492207ee6f1f2a5d88a2bf94ada7253e9a26b08309ec592a84a7add51) }<br>An enumeration of name resolution flags. [More...](#gaf5e3c95f492207ee6f1f2a5d88a2bf94) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplNetworkFormatEndpoint](#gab3a93303772f1a75a8b67cee2306a88d) (const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*endpoint, char \*buffer, const size_t maxBufferLen)<br>Formats an endpoint in text form: "a.b.c.d:port", "\[ipv6\]:port", "\[ipv6%scope\]:port" or the path of a local socket. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplNetworkIsEndpointEqual](#ga3c419f463490727eeb5fa6a9b37ef436) (const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*a, const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*b)<br>Compares two endpoints: family, address, port and scope id, or the path for local sockets. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) | [fplNetworkMakeEndpointIPv4](#gac3fe1ce318023f06fb85095e819648ca) (const [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) address, const uint16_t port)<br>Makes an IPv4 endpoint. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) | [fplNetworkMakeEndpointIPv6](#ga16eaaa8534841af974f6df1fec26a231) (const [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) address, const uint16_t port, const uint32_t scopeId)<br>Makes an IPv6 endpoint. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplNetworkMakeEndpointLocal](#ga9a0075cc4e8457d227324df48104c347) (const char \*path, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outEndpoint)<br>Makes a local socket endpoint from a file system path, e.g. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplNetworkParseEndpoint](#ga285bd0c09bd93213d34f43a736b12721) (const char \*text, const size_t textLen, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outEndpoint)<br>Parses a numeric endpoint in text form: "a.b.c.d:port", "\[ipv6\]:port" or "\[ipv6%scope\]:port". |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkResolve](#ga50db770afea97aabab89dc43eeeb4fd7) (const char \*hostName, const uint16_t port, const [fplNetworkResolveHints](fplNetworkResolveHints-Struct-Reference) \*hints, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outEndpoints, const size_t maxEndpointCount, size_t \*outEndpointCount)<br>Resolves a host name or a numeric address into endpoints, using the name resolution of the operating system (getaddrinfo). |

<a name="details"></a>
## Detailed Description

This category contains the endpoint type (an address with a port or the path of a local socket) and the name resolution.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="gaa31161c9f62c130a700210305a62d3d7"></a>
## FPL_NETWORK_ENDPOINT_STRING_MAX_LENGTH

```c
#define FPL_NETWORK_ENDPOINT_STRING_MAX_LENGTH
```

The maximum number of characters of any endpoint in text form, including the null-terminator; covers "\[address%scope\]:port" and every local socket path.

Definition at line [12737](final-platform-layer-h#l12737) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga799979827319311dcf3eddffa2e6956a"></a>
## FPL_NETWORK_LOCAL_PATH_MAX_LENGTH

```c
#define FPL_NETWORK_LOCAL_PATH_MAX_LENGTH
```

The maximum number of characters of a local socket path, including the null-terminator (sun_path of Linux and Windows).

> **Note:** BSD and macOS allow only 104 characters including the null-terminator,
> 
> [fplNetworkMakeEndpointLocal()](#ga9a0075cc4e8457d227324df48104c347)
> checks the limit of the platform.

Definition at line [12731](final-platform-layer-h#l12731) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gaf5e3c95f492207ee6f1f2a5d88a2bf94"></a>
## fplNetworkResolveFlags

```c
enum fplNetworkResolveFlags
```

An enumeration of name resolution flags.

| Name | Description |
|---|---|
| <a name="ggaf5e3c95f492207ee6f1f2a5d88a2bf94afc77aef0ea8d710dec38027c91728db6"></a>fplNetworkResolveFlags_None | No flags. |
| <a name="ggaf5e3c95f492207ee6f1f2a5d88a2bf94a057eae4527fa068745317d8c13b34e09"></a>fplNetworkResolveFlags_NumericOnly | Accept numeric addresses only and never ask a name server (AI_NUMERICHOST). |
| <a name="ggaf5e3c95f492207ee6f1f2a5d88a2bf94a6a206de4537501d2cf4edb797d63bca4"></a>fplNetworkResolveFlags_Passive | A null host name gives the wildcard address for binding a server instead of the loopback address (AI_PASSIVE). |
| <a name="ggaf5e3c95f492207ee6f1f2a5d88a2bf94ada7253e9a26b08309ec592a84a7add51"></a>fplNetworkResolveFlags_ConfiguredOnly | Return only the families that have a configured address on this system (AI_ADDRCONFIG). |

Definition at line [12819](final-platform-layer-h#l12819) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gab3a93303772f1a75a8b67cee2306a88d"></a>
## fplNetworkFormatEndpoint()

```c
fpl_common_api size_t fplNetworkFormatEndpoint ( const fplNetworkEndpoint * endpoint, char * buffer, const size_t maxBufferLen )
```

Formats an endpoint in text form: "a.b.c.d:port", "\[ipv6\]:port", "\[ipv6%scope\]:port" or the path of a local socket.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | endpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |
| \[out\] | buffer | The target buffer or fpl_null for querying the required size. |
| \[in\] | maxBufferLen | The maximum number of characters of the buffer, including the null-terminator. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator, see the output buffer conventions.

> **Note:** IPv4 and IPv6 endpoints always carry the port, the scope is written only when it is not zero.

<a name="ga3c419f463490727eeb5fa6a9b37ef436"></a>
## fplNetworkIsEndpointEqual()

```c
fpl_common_api bool fplNetworkIsEndpointEqual ( const fplNetworkEndpoint * a, const fplNetworkEndpoint * b )
```

Compares two endpoints: family, address, port and scope id, or the path for local sockets.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | Reference to the first [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |
| \[in\] | b | Reference to the second [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |

> **Returns:** Returns true when both endpoints are equal, false otherwise.

> **Note:** An IPv4 endpoint and its IPv4-mapped IPv6 endpoint are not equal.

<a name="gac3fe1ce318023f06fb85095e819648ca"></a>
## fplNetworkMakeEndpointIPv4()

```c
fpl_common_api fplNetworkEndpoint fplNetworkMakeEndpointIPv4 ( const fplNetworkAddressIPv4 address, const uint16_t port )
```

Makes an IPv4 endpoint.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | address | The [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference). |
| \[in\] | port | The port in host byte order, zero lets the system choose one when binding. |

> **Returns:** Returns the
> 
> [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference)
> .

<a name="ga16eaaa8534841af974f6df1fec26a231"></a>
## fplNetworkMakeEndpointIPv6()

```c
fpl_common_api fplNetworkEndpoint fplNetworkMakeEndpointIPv6 ( const fplNetworkAddressIPv6 address, const uint16_t port, const uint32_t scopeId )
```

Makes an IPv6 endpoint.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | address | The [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference). |
| \[in\] | port | The port in host byte order, zero lets the system choose one when binding. |
| \[in\] | scopeId | The index of the network interface for link-local addresses, zero otherwise. |

> **Returns:** Returns the
> 
> [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference)
> .

<a name="ga9a0075cc4e8457d227324df48104c347"></a>
## fplNetworkMakeEndpointLocal()

```c
fpl_common_api bool fplNetworkMakeEndpointLocal ( const char * path, fplNetworkEndpoint * outEndpoint )
```

Makes a local socket endpoint from a file system path, e.g.

"/tmp/qmp.sock".

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | path | The null-terminated path of the socket file. |
| \[out\] | outEndpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |

> **Returns:** Returns true when the path fits the limit of the platform, false when it is empty or too long, which are argument errors.

> **Note:** The socket file stays after the listening socket is closed, delete it with
> 
> [fplFileDelete()](Files-IO-functions#gad9c42b4dedb357fd0297651a0f138571)
> before binding again.

<a name="ga285bd0c09bd93213d34f43a736b12721"></a>
## fplNetworkParseEndpoint()

```c
fpl_common_api bool fplNetworkParseEndpoint ( const char * text, const size_t textLen, fplNetworkEndpoint * outEndpoint )
```

Parses a numeric endpoint in text form: "a.b.c.d:port", "\[ipv6\]:port" or "\[ipv6%scope\]:port".

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The text to parse. |
| \[in\] | textLen | The number of characters or zero for computing the length automatically. |
| \[out\] | outEndpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |

> **Returns:** Returns true when the whole text is a valid endpoint, false otherwise.

> **Note:** A missing port ("a.b.c.d", "\[ipv6\]" or a bare IPv6 address without brackets) gives port zero. Port and scope are decimal numbers without leading zeros. Host names are not resolved here, see
> 
> [fplNetworkResolve()](#ga50db770afea97aabab89dc43eeeb4fd7)
> , and local paths are made with
> 
> [fplNetworkMakeEndpointLocal()](#ga9a0075cc4e8457d227324df48104c347)
> .

<a name="ga50db770afea97aabab89dc43eeeb4fd7"></a>
## fplNetworkResolve()

```c
fpl_platform_api fplNetworkResult fplNetworkResolve ( const char * hostName, const uint16_t port, const fplNetworkResolveHints * hints, fplNetworkEndpoint * outEndpoints, const size_t maxEndpointCount, size_t * outEndpointCount )
```

Resolves a host name or a numeric address into endpoints, using the name resolution of the operating system (getaddrinfo).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | hostName | The host name (e.g. "localhost") or a numeric IPv4/IPv6 address, or fpl_null for the loopback address or, with [fplNetworkResolveFlags_Passive](#ggaf5e3c95f492207ee6f1f2a5d88a2bf94a6a206de4537501d2cf4edb797d63bca4), the wildcard address. |
| \[in\] | port | The port written into every endpoint, in host byte order. |
| \[in\] | hints | Reference to the [fplNetworkResolveHints](fplNetworkResolveHints-Struct-Reference) or fpl_null for both IP families without flags. |
| \[out\] | outEndpoints | The target array or fpl_null for counting only. |
| \[in\] | maxEndpointCount | The number of entries of the target array. |
| \[out\] | outEndpointCount | Reference to the number of endpoints found, which can be larger than maxEndpointCount; only the first maxEndpointCount are written. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when at least one endpoint was found,
> 
> [fplNetworkResult_HostNotFound](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a948fb3067a35a571de9f0a93f8683e5e)
> when the name does not exist,
> 
> [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7)
> when the name server did not answer, another result otherwise.

> **Note:** Always blocks until the name server answers or gives up, which can take seconds. Call it from a thread of your own when the caller must not stall.

The endpoints keep the order of the operating system (RFC 6724) without duplicates, connecting to one after the other is the intended use.
