This category contains the IPv6 address type and its functions. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference)<br>An IPv6 address in network byte order. [More...](fplNetworkAddressIPv6-Union-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_NETWORK_IPV6_STRING_MAX_LENGTH](#ga5bd893d0623fd39a234a15f0c96dd215)<br>The maximum number of characters of an IPv6 address in text form ("ffff:ffff:ffff:ffff:ffff:ffff:255.255.255.255"), including the null-terminator, without a scope id. |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplNetworkFormatAddressIPv6](#ga6247a008f902d3bb0b85541340abecab) (const [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) \*address, char \*buffer, const size_t maxBufferLen)<br>Formats an IPv6 address in the canonical text form of RFC 5952. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) | [fplNetworkMakeAddressIPv6](#gaa9fd739ac41c8339ead8d435930def46) (const uint16_t a, const uint16_t b, const uint16_t c, const uint16_t d, const uint16_t e, const uint16_t f, const uint16_t g, const uint16_t h)<br>Makes an IPv6 address from its eight 16-bit groups, in host byte order and in the order of the text form. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) | [fplNetworkMakeAddressIPv6Any](#ga5fdab5940d364fff86123e6a7907f834) (void)<br>Makes the IPv6 wildcard address "::" (in6addr_any), which binds a socket to every local interface. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) | [fplNetworkMakeAddressIPv6Loopback](#gac06e417fe906db87e564dcb1fd05d2ae) (void)<br>Makes the IPv6 loopback address "::1" (in6addr_loopback). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) | [fplNetworkMakeAddressIPv6MappedIPv4](#gaf279aca1f06e50a401e5887d0f4b2b86) (const [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) address)<br>Makes the IPv4-mapped IPv6 address "::ffff:a.b.c.d" of an IPv4 address, which a socket with [fplNetworkSocketFlags_DualStack](Network-sockets#gga8e358429af24c125c519546dba9d8367a993ea20962f81b331fc0d12f04af09b8) uses for IPv4 peers. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplNetworkParseAddressIPv6](#ga28764b719f016c4d3466ef335d6994a4) (const char \*text, const size_t textLen, [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) \*outAddress)<br>Parses an IPv6 address in text form, e.g. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplNetworkTryGetMappedIPv4](#ga0b80209a7d0588bb5c70484e71b5e414) (const [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) \*address, [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) \*outAddress)<br>Gets the IPv4 address out of an IPv4-mapped IPv6 address. |

<a name="details"></a>
## Detailed Description

This category contains the IPv6 address type and its functions.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga5bd893d0623fd39a234a15f0c96dd215"></a>
## FPL_NETWORK_IPV6_STRING_MAX_LENGTH

```c
#define FPL_NETWORK_IPV6_STRING_MAX_LENGTH
```

The maximum number of characters of an IPv6 address in text form ("ffff:ffff:ffff:ffff:ffff:ffff:255.255.255.255"), including the null-terminator, without a scope id.

Definition at line [12642](final-platform-layer-h#l12642) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga6247a008f902d3bb0b85541340abecab"></a>
## fplNetworkFormatAddressIPv6()

```c
fpl_common_api size_t fplNetworkFormatAddressIPv6 ( const fplNetworkAddressIPv6 * address, char * buffer, const size_t maxBufferLen )
```

Formats an IPv6 address in the canonical text form of RFC 5952.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | address | Reference to the [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference). |
| \[out\] | buffer | The target buffer or fpl_null for querying the required size. |
| \[in\] | maxBufferLen | The maximum number of characters of the buffer, including the null-terminator. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator, see the output buffer conventions.

> **Note:** Lower case without leading zeros, the longest run of two or more zero groups becomes "::" (the first one on a tie), IPv4-mapped addresses are written as "::ffff:a.b.c.d".

<a name="gaa9fd739ac41c8339ead8d435930def46"></a>
## fplNetworkMakeAddressIPv6()

```c
fpl_common_api fplNetworkAddressIPv6 fplNetworkMakeAddressIPv6 ( const uint16_t a, const uint16_t b, const uint16_t c, const uint16_t d, const uint16_t e, const uint16_t f, const uint16_t g, const uint16_t h )
```

Makes an IPv6 address from its eight 16-bit groups, in host byte order and in the order of the text form.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | The first group. |
| \[in\] | b | The second group. |
| \[in\] | c | The third group. |
| \[in\] | d | The fourth group. |
| \[in\] | e | The fifth group. |
| \[in\] | f | The sixth group. |
| \[in\] | g | The seventh group. |
| \[in\] | h | The eighth group. |

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference)
> .

<a name="ga5fdab5940d364fff86123e6a7907f834"></a>
## fplNetworkMakeAddressIPv6Any()

```c
fpl_common_api fplNetworkAddressIPv6 fplNetworkMakeAddressIPv6Any ( void )
```

Makes the IPv6 wildcard address "::" (in6addr_any), which binds a socket to every local interface.

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference)
> .

<a name="gac06e417fe906db87e564dcb1fd05d2ae"></a>
## fplNetworkMakeAddressIPv6Loopback()

```c
fpl_common_api fplNetworkAddressIPv6 fplNetworkMakeAddressIPv6Loopback ( void )
```

Makes the IPv6 loopback address "::1" (in6addr_loopback).

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference)
> .

<a name="gaf279aca1f06e50a401e5887d0f4b2b86"></a>
## fplNetworkMakeAddressIPv6MappedIPv4()

```c
fpl_common_api fplNetworkAddressIPv6 fplNetworkMakeAddressIPv6MappedIPv4 ( const fplNetworkAddressIPv4 address)
```

Makes the IPv4-mapped IPv6 address "::ffff:a.b.c.d" of an IPv4 address, which a socket with [fplNetworkSocketFlags_DualStack](Network-sockets#gga8e358429af24c125c519546dba9d8367a993ea20962f81b331fc0d12f04af09b8) uses for IPv4 peers.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | address | The [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference). |

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference)
> .

<a name="ga28764b719f016c4d3466ef335d6994a4"></a>
## fplNetworkParseAddressIPv6()

```c
fpl_common_api bool fplNetworkParseAddressIPv6 ( const char * text, const size_t textLen, fplNetworkAddressIPv6 * outAddress )
```

Parses an IPv6 address in text form, e.g.

"fe80::1" or "::ffff:192.168.1.42".

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The text to parse. |
| \[in\] | textLen | The number of characters or zero for computing the length automatically. |
| \[out\] | outAddress | Reference to the [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference). |

> **Returns:** Returns true when the whole text is a valid address, false otherwise.

> **Note:** Accepts every form of RFC 4291: hexadecimal groups in any case, one "::" and an embedded IPv4 address in the last 32 bits. Brackets and scope ids are rejected, see
> 
> [fplNetworkParseEndpoint()](Network-endpoints-and-name-resolution#ga285bd0c09bd93213d34f43a736b12721)
> .

<a name="ga0b80209a7d0588bb5c70484e71b5e414"></a>
## fplNetworkTryGetMappedIPv4()

```c
fpl_common_api bool fplNetworkTryGetMappedIPv4 ( const fplNetworkAddressIPv6 * address, fplNetworkAddressIPv4 * outAddress )
```

Gets the IPv4 address out of an IPv4-mapped IPv6 address.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | address | Reference to the [fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference). |
| \[out\] | outAddress | Reference to the [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference). |

> **Returns:** Returns true when the address is IPv4-mapped and the IPv4 address was written, false otherwise.
