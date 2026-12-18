### Table of Contents

- [Byte order](#section_category_network_addresses_byteorder)
- [IPv4 addresses](#section_category_network_addresses_ipv4)
- [IPv6 addresses](#section_category_network_addresses_ipv6)
- [Endpoints](#section_category_network_addresses_endpoints)
- [Name resolution](#section_category_network_addresses_resolve)

# <a name="section_category_network_addresses_byteorder"></a> Byte order

Addresses are stored as bytes in network byte order and ports as numbers in host byte order, so nobody swaps anything for the socket functions.

The conversion functions are for binary protocols of your own, e.g. a length prefix in front of every message:

```c
uint16_t messageLength = 42;
uint16_t networkLength = (messageLength);
// ... send the two bytes of networkLength, the receiver turns them back with fplNetworkNetToHostU16()
```

The same exists for 32 and 64 bits: [fplNetworkHostToNetU32()](Network-byte-order-conversion#ga60b87ebf74879bc22e5c7db7b5921fca), [fplNetworkHostToNetU64()](Network-byte-order-conversion#ga3b27dfe6118976a8fb480c09a159525d) and their counterparts.

# <a name="section_category_network_addresses_ipv4"></a> IPv4 addresses

```c
 loopback = ();
 router = (192, 168, 1, 1);

 parsed;
if (("10.0.0.42", 0, &parsed)) {
    char text[];
    (&parsed, text, sizeof(text));
}
```

The parser is strict and the same on every platform: exactly four decimal numbers from 0 to 255 without leading zeros. Short forms like "127.1", octal and hexadecimal numbers are refused.

# <a name="section_category_network_addresses_ipv6"></a> IPv6 addresses

[fplNetworkParseAddressIPv6()](Network-IPv6#ga28764b719f016c4d3466ef335d6994a4) takes every form of RFC 4291, including "::" and an IPv4 address in the last 32 bits. [fplNetworkFormatAddressIPv6()](Network-IPv6#ga6247a008f902d3bb0b85541340abecab) writes the canonical form of RFC 5952, lower case and with the longest run of zero groups as "::".

IPv4-mapped addresses ("::ffff:192.168.1.42") are made with [fplNetworkMakeAddressIPv6MappedIPv4()](Network-IPv6#gaf279aca1f06e50a401e5887d0f4b2b86) and read with [fplNetworkTryGetMappedIPv4()](Network-IPv6#ga0b80209a7d0588bb5c70484e71b5e414).

# <a name="section_category_network_addresses_endpoints"></a> Endpoints

A [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) is what a socket binds to or connects to: an address with a port, or the path of a local socket.

```c
 loopback = ();
 server = (loopback, 4444);

// Numeric endpoints as text: "a.b.c.d:port", "[ipv6]:port" or "[ipv6%scope]:port"
 parsed;
bool isValid = ("[::1]:4444", 0, &parsed);

// The QMP socket of QEMU, started with -qmp unix:/tmp/qmp.sock,server=on,wait=off
 qmp;
bool fits = ("/tmp/qmp.sock", &qmp);
```

[fplNetworkFormatEndpoint()](Network-endpoints-and-name-resolution#gab3a93303772f1a75a8b67cee2306a88d) writes an endpoint back as text and [fplNetworkIsEndpointEqual()](Network-endpoints-and-name-resolution#ga3c419f463490727eeb5fa6a9b37ef436) compares two of them. An IPv4 endpoint and its IPv4-mapped IPv6 endpoint are not equal.

> **Note:** The text functions follow the output buffer convention of FPL: fpl_null as the buffer queries the length, a buffer that is too small returns zero and is an argument error. FPL_NETWORK_ENDPOINT_STRING_MAX_LENGTH fits every endpoint.

# <a name="section_category_network_addresses_resolve"></a> Name resolution

[fplNetworkResolve()](Network-endpoints-and-name-resolution#ga50db770afea97aabab89dc43eeeb4fd7) turns a host name into endpoints, numeric addresses work too and need no name server.

The endpoints come in the order of the operating system (RFC 6724) and without duplicates, connecting to one after the other until one answers is the intended use:

```c
 endpoints[8];
size_t endpointCount = 0;
 hints = ;
hints. = ; // IPv4 and IPv6
if (("localhost", 4444, &hints, endpoints, (endpoints), &endpointCount) == ) {
    size_t usableCount = (endpointCount, (endpoints));
    for (size_t endpointIndex = 0; endpointIndex < usableCount; ++endpointIndex) {
        // Create a socket of endpoints[endpointIndex].family and try to connect
    }
}
```

The hints choose the family and the flags: [fplNetworkResolveFlags_NumericOnly](Network-endpoints-and-name-resolution#ggaf5e3c95f492207ee6f1f2a5d88a2bf94a057eae4527fa068745317d8c13b34e09) never asks a name server, [fplNetworkResolveFlags_Passive](Network-endpoints-and-name-resolution#ggaf5e3c95f492207ee6f1f2a5d88a2bf94a6a206de4537501d2cf4edb797d63bca4) gives the wildcard address for a server when the name is fpl_null, [fplNetworkResolveFlags_ConfiguredOnly](Network-endpoints-and-name-resolution#ggaf5e3c95f492207ee6f1f2a5d88a2bf94ada7253e9a26b08309ec592a84a7add51) leaves out families the system has no address of.

> **Note:** The resolution always blocks until the name server answers or gives up, which can take seconds. A program that must not stall calls it from a thread of its own.
