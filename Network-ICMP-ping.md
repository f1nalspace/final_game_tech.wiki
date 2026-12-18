This category contains the ICMP echo request (ping). [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplNetworkPingResult](fplNetworkPingResult-Struct-Reference)<br>Stores the reply of [fplNetworkPing()](#ga99e20d9b973fa95a31749225f1affe2b). [More...](fplNetworkPingResult-Struct-Reference#details) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkPing](#ga99e20d9b973fa95a31749225f1affe2b) (const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*target, const uint32_t payloadSize, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout, [fplNetworkPingResult](fplNetworkPingResult-Struct-Reference) \*outResult)<br>Sends one ICMP echo request (ping) to the address of an endpoint and waits for the reply. |

<a name="details"></a>
## Detailed Description

This category contains the ICMP echo request (ping).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga99e20d9b973fa95a31749225f1affe2b"></a>
## fplNetworkPing()

```c
fpl_platform_api fplNetworkResult fplNetworkPing ( const fplNetworkEndpoint * target, const uint32_t payloadSize, const fplTimeoutValue timeout, fplNetworkPingResult * outResult )
```

Sends one ICMP echo request (ping) to the address of an endpoint and waits for the reply.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | target | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) to ping, IPv4 or IPv6, the port is ignored. |
| \[in\] | payloadSize | The number of payload bytes, at most 65500, or zero for the default of 32 bytes. |
| \[in\] | timeout | The timeout in milliseconds, [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90) waits without limit. |
| \[out\] | outResult | Reference to the [fplNetworkPingResult](fplNetworkPingResult-Struct-Reference) or fpl_null. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the reply has arrived,
> 
> [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7)
> when no reply came in time,
> 
> [fplNetworkResult_AccessDenied](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a5854a8a267b3c0139e570ec309411177)
> when the system does not allow ICMP for this user, another result otherwise.

> **Note:** Always blocks until the reply arrives or the timeout expires.

Linux uses an unprivileged ICMP datagram socket, which requires the group of the process in net.ipv4.ping_group_range (open on most desktop distributions), and falls back to a raw socket for root. Win32 uses IcmpSendEcho2/Icmp6SendEcho2, which work without administrator rights.
