This category contains the socket handle and the functions all socket types share: create, close, blocking mode, bind, options, endpoints, errors and shutdown. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [fplInternalSocketHandle](fplInternalSocketHandle-Union-Reference)<br>A union containing the internal socket handle for any platform. [More...](fplInternalSocketHandle-Union-Reference#details) |
| struct | [fplNetworkSocket](fplNetworkSocket-Struct-Reference)<br>[fplNetworkSocketFlags](#ga8e358429af24c125c519546dba9d8367) operator overloads for C++ [More...](fplNetworkSocket-Struct-Reference#details) |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplNetworkReceiveFlags](#gad14f9573fe407d2bd342952aa60b51ea) { [fplNetworkReceiveFlags_None](#ggad14f9573fe407d2bd342952aa60b51eaa32e8c0ec1c7a1af9ce28732a8fd4af48) , [fplNetworkReceiveFlags_Peek](#ggad14f9573fe407d2bd342952aa60b51eaab0e49803973fb835150e108373f1c166) , [fplNetworkReceiveFlags_WaitAll](#ggad14f9573fe407d2bd342952aa60b51eaa748ce67b95d092e1092cbf185554e3f4) }<br>An enumeration of receive flags. [More...](#gad14f9573fe407d2bd342952aa60b51ea) |
| enum | [fplNetworkShutdownMode](#gae3c6389b230e3cde0f9d5412a168e204) { [fplNetworkShutdownMode_Receive](#ggae3c6389b230e3cde0f9d5412a168e204ae1a2066aa8c30c345fd15376526e9583) , [fplNetworkShutdownMode_Send](#ggae3c6389b230e3cde0f9d5412a168e204a00a65002150ee88b390ba115662b24db) , [fplNetworkShutdownMode_Both](#ggae3c6389b230e3cde0f9d5412a168e204abd2ce5e8300d0bad007136e382723e55) }<br>An enumeration of socket shutdown modes. [More...](#gae3c6389b230e3cde0f9d5412a168e204) |
| enum | [fplNetworkSocketFlags](#ga8e358429af24c125c519546dba9d8367) { [fplNetworkSocketFlags_None](#gga8e358429af24c125c519546dba9d8367a0195015aeadb1c09636aaf5a1e1eec02) , [fplNetworkSocketFlags_NonBlocking](#gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d) , [fplNetworkSocketFlags_ReuseAddress](#gga8e358429af24c125c519546dba9d8367a183981ff81da7e3074acd85a00f7a075) , [fplNetworkSocketFlags_DualStack](#gga8e358429af24c125c519546dba9d8367a993ea20962f81b331fc0d12f04af09b8) }<br>An enumeration of socket creation flags. [More...](#ga8e358429af24c125c519546dba9d8367) |
| enum | [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3) { <br> [fplNetworkSocketOption_None](#gga87cb8896f6091b6f8c972b1486cf10c3a4bc21a0a36bb35b1de0dd31171fb3381) , [fplNetworkSocketOption_ReceiveTimeout](#gga87cb8896f6091b6f8c972b1486cf10c3aa15ea9ad0ec318c714cf5cfde78f4a0d) , [fplNetworkSocketOption_SendTimeout](#gga87cb8896f6091b6f8c972b1486cf10c3a97adc47e42883cb2d4b07154fdd46ccf) , [fplNetworkSocketOption_ReceiveBufferSize](#gga87cb8896f6091b6f8c972b1486cf10c3a2f51f772de7df9567b280ba67a8da486) , <br> [fplNetworkSocketOption_SendBufferSize](#gga87cb8896f6091b6f8c972b1486cf10c3a22bceac5ab07fa43d35598c454e0caaf) , [fplNetworkSocketOption_NoDelay](#gga87cb8896f6091b6f8c972b1486cf10c3abbc8f0f4505b88eeab7572bbbbf184e0) , [fplNetworkSocketOption_KeepAlive](#gga87cb8896f6091b6f8c972b1486cf10c3a1031e04dbed07969f35a54ad54b432ba) , [fplNetworkSocketOption_Broadcast](#gga87cb8896f6091b6f8c972b1486cf10c3ad1f813345d87962d1121135dbb3b68b1) , <br> [fplNetworkSocketOption_Linger](#gga87cb8896f6091b6f8c972b1486cf10c3a6d6de850c6c657a7c7a7e12143ca7de9) , [fplNetworkSocketOption_TimeToLive](#gga87cb8896f6091b6f8c972b1486cf10c3aef013b9f9a3078afe057101dbba3aa0c) <br> }<br>An enumeration of socket options, all values are 32-bit integers. [More...](#ga87cb8896f6091b6f8c972b1486cf10c3) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketBind](#gada12f3971e7e0a3a9a7ff70c9ca8bc4f) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*localEndpoint)<br>Binds a socket to a local endpoint. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplNetworkSocketClose](#ga107da8bb746317df3fc88d6ad96384e3) ([fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket)<br>Closes a socket and resets it to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketCreate](#ga2d9d4ebae69d134ab9507fe3dd4163e1) (const [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394) family, const [fplNetworkSocketType](Network-basics#ga43cc6906cbac5639d2b64809d8a64f1f) type, const [fplNetworkSocketFlags](#ga8e358429af24c125c519546dba9d8367) flags, [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*outSocket)<br>[fplNetworkReceiveFlags](#gad14f9573fe407d2bd342952aa60b51ea) operator overloads for C++ |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketGetError](#gafc92c1d2115f1f05e7f6b9ca7a9f8a33) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket)<br>Gets and clears the pending error of a socket (SO_ERROR), e.g. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketGetLocalEndpoint](#gacaf7c410dc1f40486be43c9db2f0f9d6) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outEndpoint)<br>Gets the local endpoint a socket is bound to (getsockname), e.g. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketGetOption](#ga780d1d4abf99485fc1d0beccd41ed8d3) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3) option, int32_t \*outValue)<br>Gets a socket option. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketGetRemoteEndpoint](#gabeb3d2b16d846fad3ef0aac47879dcd1) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outEndpoint)<br>Gets the endpoint of the peer of a connected socket (getpeername). |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketSetBlocking](#ga0f7bdd50cea2516d366ccd1b1669cb76) ([fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const bool blocking)<br>Switches a socket between blocking and non-blocking mode. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketSetOption](#ga8708ace46426294590adb41e1f9535cf) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3) option, const int32_t value)<br>Sets a socket option. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketShutdown](#ga34a6e83b5b5686eda39fb83cf17cb6f5) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const [fplNetworkShutdownMode](#gae3c6389b230e3cde0f9d5412a168e204) mode)<br>Shuts down the receiving, the sending or both directions of a socket. |

<a name="details"></a>
## Detailed Description

This category contains the socket handle and the functions all socket types share: create, close, blocking mode, bind, options, endpoints, errors and shutdown.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gad14f9573fe407d2bd342952aa60b51ea"></a>
## fplNetworkReceiveFlags

```c
enum fplNetworkReceiveFlags
```

An enumeration of receive flags.

| Name | Description |
|---|---|
| <a name="ggad14f9573fe407d2bd342952aa60b51eaa32e8c0ec1c7a1af9ce28732a8fd4af48"></a>fplNetworkReceiveFlags_None | No flags. |
| <a name="ggad14f9573fe407d2bd342952aa60b51eaab0e49803973fb835150e108373f1c166"></a>fplNetworkReceiveFlags_Peek | Read the data without removing it from the receive queue (MSG_PEEK). |
| <a name="ggad14f9573fe407d2bd342952aa60b51eaa748ce67b95d092e1092cbf185554e3f4"></a>fplNetworkReceiveFlags_WaitAll | Block until the buffer is full, the connection is closed or an error occurs (MSG_WAITALL), blocking stream sockets only. |

Definition at line [12960](final-platform-layer-h#l12960) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gae3c6389b230e3cde0f9d5412a168e204"></a>
## fplNetworkShutdownMode

```c
enum fplNetworkShutdownMode
```

An enumeration of socket shutdown modes.

| Name | Description |
|---|---|
| <a name="ggae3c6389b230e3cde0f9d5412a168e204ae1a2066aa8c30c345fd15376526e9583"></a>fplNetworkShutdownMode_Receive | No more receives, a thread blocking in a receive wakes up, a stream receive returns [fplNetworkResult_Closed](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb). |
| <a name="ggae3c6389b230e3cde0f9d5412a168e204a00a65002150ee88b390ba115662b24db"></a>fplNetworkShutdownMode_Send | No more sends, the peer receives [fplNetworkResult_Closed](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb) once it has read everything. |
| <a name="ggae3c6389b230e3cde0f9d5412a168e204abd2ce5e8300d0bad007136e382723e55"></a>fplNetworkShutdownMode_Both | No more receives and no more sends. |

Definition at line [12947](final-platform-layer-h#l12947) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga8e358429af24c125c519546dba9d8367"></a>
## fplNetworkSocketFlags

```c
enum fplNetworkSocketFlags
```

An enumeration of socket creation flags.

| Name | Description |
|---|---|
| <a name="gga8e358429af24c125c519546dba9d8367a0195015aeadb1c09636aaf5a1e1eec02"></a>fplNetworkSocketFlags_None | No flags, a blocking socket. |
| <a name="gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d"></a>fplNetworkSocketFlags_NonBlocking | Create the socket non-blocking, see [fplNetworkSocketSetBlocking()](#ga0f7bdd50cea2516d366ccd1b1669cb76). |
| <a name="gga8e358429af24c125c519546dba9d8367a183981ff81da7e3074acd85a00f7a075"></a>fplNetworkSocketFlags_ReuseAddress | A server can bind its port again right after a restart, while old connections still wait in TIME_WAIT. POSIX sets SO_REUSEADDR and needs the flag on the old server too, its connections in TIME_WAIT keep the setting. Windows allows this already and never lets a second socket share the port. |
| <a name="gga8e358429af24c125c519546dba9d8367a993ea20962f81b331fc0d12f04af09b8"></a>fplNetworkSocketFlags_DualStack | An IPv6 socket also serves IPv4 peers through IPv4-mapped addresses (IPV6_V6ONLY off). Ignored for other families, without it an IPv6 socket is IPv6-only on every platform. |

Definition at line [12885](final-platform-layer-h#l12885) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga87cb8896f6091b6f8c972b1486cf10c3"></a>
## fplNetworkSocketOption

```c
enum fplNetworkSocketOption
```

An enumeration of socket options, all values are 32-bit integers.

| Name | Description |
|---|---|
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3a4bc21a0a36bb35b1de0dd31171fb3381"></a>fplNetworkSocketOption_None | No option. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3aa15ea9ad0ec318c714cf5cfde78f4a0d"></a>fplNetworkSocketOption_ReceiveTimeout | Timeout in milliseconds for blocking receives, zero waits without limit (SO_RCVTIMEO). An expired receive returns [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7). Linux reads it back rounded to its timer tick. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3a97adc47e42883cb2d4b07154fdd46ccf"></a>fplNetworkSocketOption_SendTimeout | Timeout in milliseconds for blocking sends and a blocking connect, zero waits without limit (SO_SNDTIMEO). An expired send or connect returns [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7). Linux reads it back rounded to its timer tick. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3a2f51f772de7df9567b280ba67a8da486"></a>fplNetworkSocketOption_ReceiveBufferSize | Size of the receive buffer of the operating system in bytes (SO_RCVBUF). Reads back the value that was set on every platform, within the limits of the system (Linux: about 1 KiB up to net.core.rmem_max), although Linux reserves twice as much internally. Setting it turns off the automatic buffer tuning of Linux for this socket. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3a22bceac5ab07fa43d35598c454e0caaf"></a>fplNetworkSocketOption_SendBufferSize | Size of the send buffer of the operating system in bytes (SO_SNDBUF). Reads back the value that was set on every platform, within the limits of the system (Linux: about 2 KiB up to net.core.wmem_max), although Linux reserves twice as much internally. Setting it turns off the automatic buffer tuning of Linux for this socket. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3abbc8f0f4505b88eeab7572bbbbf184e0"></a>fplNetworkSocketOption_NoDelay | 1 sends small writes at once instead of collecting them (TCP_NODELAY), IPv4/IPv6 stream sockets only. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3a1031e04dbed07969f35a54ad54b432ba"></a>fplNetworkSocketOption_KeepAlive | 1 sends keep-alive probes on an idle connection (SO_KEEPALIVE), IPv4/IPv6 stream sockets only. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3ad1f813345d87962d1121135dbb3b68b1"></a>fplNetworkSocketOption_Broadcast | 1 allows sending to broadcast addresses (SO_BROADCAST), IPv4 datagram sockets only. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3a6d6de850c6c657a7c7a7e12143ca7de9"></a>fplNetworkSocketOption_Linger | Seconds a close waits for unsent data from 0 to 65535, -1 for the default close in the background (SO_LINGER). Zero resets the connection on close. IPv4/IPv6 stream sockets only. |
| <a name="gga87cb8896f6091b6f8c972b1486cf10c3aef013b9f9a3078afe057101dbba3aa0c"></a>fplNetworkSocketOption_TimeToLive | Time-to-live (IPv4) or hop limit (IPv6) of outgoing unicast packets from 1 to 255 (IP_TTL, IPV6_UNICAST_HOPS). |

Definition at line [12920](final-platform-layer-h#l12920) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gada12f3971e7e0a3a9a7ff70c9ca8bc4f"></a>
## fplNetworkSocketBind()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketBind ( const fplNetworkSocket * networkSocket, const fplNetworkEndpoint * localEndpoint )
```

Binds a socket to a local endpoint.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | localEndpoint | Reference to the local [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference), its family must match the socket. Port zero lets the system choose one, see [fplNetworkSocketGetLocalEndpoint()](#gacaf7c410dc1f40486be43c9db2f0f9d6). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the socket was bound, another result otherwise.

<a name="ga107da8bb746317df3fc88d6ad96384e3"></a>
## fplNetworkSocketClose()

```c
fpl_platform_api void fplNetworkSocketClose ( fplNetworkSocket * networkSocket)
```

Closes a socket and resets it to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |

> **Note:** Closing does not wake a thread that blocks on the socket, call
> 
> [fplNetworkSocketShutdown()](#ga34a6e83b5b5686eda39fb83cf17cb6f5)
> first.

The file of a bound local socket stays, delete it with
> 
> [fplFileDelete()](Files-IO-functions#gad9c42b4dedb357fd0297651a0f138571)
> .

Close every socket before
> 
> [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd)
> .

<a name="ga2d9d4ebae69d134ab9507fe3dd4163e1"></a>
## fplNetworkSocketCreate()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketCreate ( const fplNetworkAddressFamily family, const fplNetworkSocketType type, const fplNetworkSocketFlags flags, fplNetworkSocket * outSocket )
```

[fplNetworkReceiveFlags](#gad14f9573fe407d2bd342952aa60b51ea) operator overloads for C++

Creates a socket.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | family | The [fplNetworkAddressFamily](Network-basics#gae27d3e673a5d721a82e93fc824e53394). |
| \[in\] | type | The [fplNetworkSocketType](Network-basics#ga43cc6906cbac5639d2b64809d8a64f1f). |
| \[in\] | flags | The [fplNetworkSocketFlags](#ga8e358429af24c125c519546dba9d8367). |
| \[out\] | outSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the socket was created, another result otherwise.

> **Note:** The socket must be released with
> 
> [fplNetworkSocketClose()](#ga107da8bb746317df3fc88d6ad96384e3)
> .

<a name="gafc92c1d2115f1f05e7f6b9ca7a9f8a33"></a>
## fplNetworkSocketGetError()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketGetError ( const fplNetworkSocket * networkSocket)
```

Gets and clears the pending error of a socket (SO_ERROR), e.g.

the outcome of a non-blocking connect.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when no error is pending, the pending error otherwise.

> **Note:** Win32 keeps the error of a failed connect and reports it again, a socket whose connect has failed is closed anyway.

<a name="gacaf7c410dc1f40486be43c9db2f0f9d6"></a>
## fplNetworkSocketGetLocalEndpoint()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketGetLocalEndpoint ( const fplNetworkSocket * networkSocket, fplNetworkEndpoint * outEndpoint )
```

Gets the local endpoint a socket is bound to (getsockname), e.g.

the port the system has chosen.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[out\] | outEndpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the endpoint was written, another result otherwise.

<a name="ga780d1d4abf99485fc1d0beccd41ed8d3"></a>
## fplNetworkSocketGetOption()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketGetOption ( const fplNetworkSocket * networkSocket, const fplNetworkSocketOption option, int32_t * outValue )
```

Gets a socket option.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | option | The [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3). |
| \[out\] | outValue | Reference to the value, see [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3) for the unit. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the option was read, another result otherwise.

<a name="gabeb3d2b16d846fad3ef0aac47879dcd1"></a>
## fplNetworkSocketGetRemoteEndpoint()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketGetRemoteEndpoint ( const fplNetworkSocket * networkSocket, fplNetworkEndpoint * outEndpoint )
```

Gets the endpoint of the peer of a connected socket (getpeername).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[out\] | outEndpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the endpoint was written,
> 
> [fplNetworkResult_NotConnected](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a6f39dbb87217e91037f2b70caf2846fc)
> when the socket has no peer, another result otherwise.

<a name="ga0f7bdd50cea2516d366ccd1b1669cb76"></a>
## fplNetworkSocketSetBlocking()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketSetBlocking ( fplNetworkSocket * networkSocket, const bool blocking )
```

Switches a socket between blocking and non-blocking mode.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | blocking | True for blocking, false for non-blocking. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the mode was changed, another result otherwise.

<a name="ga8708ace46426294590adb41e1f9535cf"></a>
## fplNetworkSocketSetOption()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketSetOption ( const fplNetworkSocket * networkSocket, const fplNetworkSocketOption option, const int32_t value )
```

Sets a socket option.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | option | The [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3). |
| \[in\] | value | The new value, see [fplNetworkSocketOption](#ga87cb8896f6091b6f8c972b1486cf10c3) for the unit. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the option was set,
> 
> [fplNetworkResult_NotSupported](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54affa41e31604d510e536fd77d78d619a9)
> when the option does not apply to the socket, another result otherwise.

<a name="ga34a6e83b5b5686eda39fb83cf17cb6f5"></a>
## fplNetworkSocketShutdown()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketShutdown ( const fplNetworkSocket * networkSocket, const fplNetworkShutdownMode mode )
```

Shuts down the receiving, the sending or both directions of a socket.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | mode | The [fplNetworkShutdownMode](#gae3c6389b230e3cde0f9d5412a168e204). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the socket was shut down, another result otherwise.

> **Note:** This is the way to wake a thread that blocks in a receive on the same socket. On Win32 this needs Windows Vista or higher and also aborts a send that blocks in another thread, which then returns
> 
> [fplNetworkResult_ConnectionReset](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ab22da6ff82f3a336804427d8cb2302ce)
> .
