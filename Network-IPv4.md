This category contains the IPv4 address type and its functions. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference)<br>An IPv4 address in network byte order. [More...](fplNetworkAddressIPv4-Union-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_NETWORK_IPV4_STRING_MAX_LENGTH](#ga9384025cacf33c1f5c65d61fd39629ad)<br>The maximum number of characters of an IPv4 address in text form ("255.255.255.255"), including the null-terminator. |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplNetworkFormatAddressIPv4](#ga5ad4a82d2aec5574e42b30a1930f0513) (const [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) \*address, char \*buffer, const size_t maxBufferLen)<br>Formats an IPv4 address in dotted-decimal text form. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) | [fplNetworkMakeAddressIPv4](#ga608a8a575ca249cdfac00ea56639ac56) (const uint8_t a, const uint8_t b, const uint8_t c, const uint8_t d)<br>Makes an IPv4 address from its four numbers, in the order of the text form. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) | [fplNetworkMakeAddressIPv4Any](#ga4935ac938661c1361097bec69c4b890b) (void)<br>Makes the IPv4 wildcard address 0.0.0.0 (INADDR_ANY), which binds a socket to every local interface. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) | [fplNetworkMakeAddressIPv4Broadcast](#gaeaa6a666afb0d0a5df10be50354b9c10) (void)<br>Makes the IPv4 limited broadcast address 255.255.255.255 (INADDR_BROADCAST). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) | [fplNetworkMakeAddressIPv4Loopback](#gaf40e2764cb474315a73ddb859fdce10e) (void)<br>Makes the IPv4 loopback address 127.0.0.1 (INADDR_LOOPBACK). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplNetworkParseAddressIPv4](#gaf49b6a38a294fb860ca44e3d23d3f49f) (const char \*text, const size_t textLen, [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) \*outAddress)<br>Parses an IPv4 address in dotted-decimal text form, e.g. |

<a name="details"></a>
## Detailed Description

This category contains the IPv4 address type and its functions.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga9384025cacf33c1f5c65d61fd39629ad"></a>
## FPL_NETWORK_IPV4_STRING_MAX_LENGTH

```c
#define FPL_NETWORK_IPV4_STRING_MAX_LENGTH
```

The maximum number of characters of an IPv4 address in text form ("255.255.255.255"), including the null-terminator.

Definition at line [12568](final-platform-layer-h#l12568) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga5ad4a82d2aec5574e42b30a1930f0513"></a>
## fplNetworkFormatAddressIPv4()

```c
fpl_common_api size_t fplNetworkFormatAddressIPv4 ( const fplNetworkAddressIPv4 * address, char * buffer, const size_t maxBufferLen )
```

Formats an IPv4 address in dotted-decimal text form.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | address | Reference to the [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference). |
| \[out\] | buffer | The target buffer or fpl_null for querying the required size. |
| \[in\] | maxBufferLen | The maximum number of characters of the buffer, including the null-terminator. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator, see the output buffer conventions.

<a name="ga608a8a575ca249cdfac00ea56639ac56"></a>
## fplNetworkMakeAddressIPv4()

```c
fpl_common_api fplNetworkAddressIPv4 fplNetworkMakeAddressIPv4 ( const uint8_t a, const uint8_t b, const uint8_t c, const uint8_t d )
```

Makes an IPv4 address from its four numbers, in the order of the text form.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | The first number. |
| \[in\] | b | The second number. |
| \[in\] | c | The third number. |
| \[in\] | d | The fourth number. |

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference)
> .

<a name="ga4935ac938661c1361097bec69c4b890b"></a>
## fplNetworkMakeAddressIPv4Any()

```c
fpl_common_api fplNetworkAddressIPv4 fplNetworkMakeAddressIPv4Any ( void )
```

Makes the IPv4 wildcard address 0.0.0.0 (INADDR_ANY), which binds a socket to every local interface.

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference)
> .

<a name="gaeaa6a666afb0d0a5df10be50354b9c10"></a>
## fplNetworkMakeAddressIPv4Broadcast()

```c
fpl_common_api fplNetworkAddressIPv4 fplNetworkMakeAddressIPv4Broadcast ( void )
```

Makes the IPv4 limited broadcast address 255.255.255.255 (INADDR_BROADCAST).

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference)
> .

<a name="gaf40e2764cb474315a73ddb859fdce10e"></a>
## fplNetworkMakeAddressIPv4Loopback()

```c
fpl_common_api fplNetworkAddressIPv4 fplNetworkMakeAddressIPv4Loopback ( void )
```

Makes the IPv4 loopback address 127.0.0.1 (INADDR_LOOPBACK).

> **Returns:** Returns the
> 
> [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference)
> .

<a name="gaf49b6a38a294fb860ca44e3d23d3f49f"></a>
## fplNetworkParseAddressIPv4()

```c
fpl_common_api bool fplNetworkParseAddressIPv4 ( const char * text, const size_t textLen, fplNetworkAddressIPv4 * outAddress )
```

Parses an IPv4 address in dotted-decimal text form, e.g.

"192.168.1.42".

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The text to parse. |
| \[in\] | textLen | The number of characters or zero for computing the length automatically. |
| \[out\] | outAddress | Reference to the [fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference). |

> **Returns:** Returns true when the whole text is a valid address, false otherwise.

> **Note:** Strict: exactly four decimal numbers from 0 to 255, without leading zeros; shortened ("127.1"), octal and hexadecimal forms are rejected on every platform.
