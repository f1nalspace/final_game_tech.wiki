This category contains the result codes, address families and socket types that every other network category builds on. [More...](#details)

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplNetworkAddressFamily](#gae27d3e673a5d721a82e93fc824e53394) { [fplNetworkAddressFamily_None](#ggae27d3e673a5d721a82e93fc824e53394a2166053cfe07f034f3dc0997764b81b9) , [fplNetworkAddressFamily_IPv4](#ggae27d3e673a5d721a82e93fc824e53394abb06aef3c0c6c8a944ddf20010e076bb) , [fplNetworkAddressFamily_IPv6](#ggae27d3e673a5d721a82e93fc824e53394a6756f3c385937865cf8ed0d31f58b72b) , [fplNetworkAddressFamily_Local](#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce) }<br>An enumeration of network address families. [More...](#gae27d3e673a5d721a82e93fc824e53394) |
| enum | [fplNetworkResult](#ga15a23a1dc497f9378be3dfcd57713a54) { <br> [fplNetworkResult_Unknown](#gga15a23a1dc497f9378be3dfcd57713a54ab54f2550670534c73a8eec177c5d4651) , [fplNetworkResult_Success](#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14) , [fplNetworkResult_InvalidArguments](#gga15a23a1dc497f9378be3dfcd57713a54aea7dca84d121be8fda575cbdd0e3b521) , [fplNetworkResult_NotInitialized](#gga15a23a1dc497f9378be3dfcd57713a54aaa27123b338ada5692c5326ae954d00d) , <br> [fplNetworkResult_NotSupported](#gga15a23a1dc497f9378be3dfcd57713a54affa41e31604d510e536fd77d78d619a9) , [fplNetworkResult_NotImplemented](#gga15a23a1dc497f9378be3dfcd57713a54aee6b9ddfc872f396a11bbc6fcf1cc0ff) , [fplNetworkResult_OutOfResources](#gga15a23a1dc497f9378be3dfcd57713a54a08376426c5fdd1ce5460d9780c896d05) , [fplNetworkResult_AccessDenied](#gga15a23a1dc497f9378be3dfcd57713a54a5854a8a267b3c0139e570ec309411177) , <br> [fplNetworkResult_WouldBlock](#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20) , [fplNetworkResult_InProgress](#gga15a23a1dc497f9378be3dfcd57713a54a53469c703863b5c667bcb514e54c7caa) , [fplNetworkResult_Timeout](#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7) , [fplNetworkResult_Closed](#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb) , <br> [fplNetworkResult_ConnectionRefused](#gga15a23a1dc497f9378be3dfcd57713a54a799957205c85e26613ea239ee1969dad) , [fplNetworkResult_ConnectionReset](#gga15a23a1dc497f9378be3dfcd57713a54ab22da6ff82f3a336804427d8cb2302ce) , [fplNetworkResult_ConnectionAborted](#gga15a23a1dc497f9378be3dfcd57713a54a3df248b32dae2c4d0e2565ed3aa4b187) , [fplNetworkResult_NotConnected](#gga15a23a1dc497f9378be3dfcd57713a54a6f39dbb87217e91037f2b70caf2846fc) , <br> [fplNetworkResult_AlreadyConnected](#gga15a23a1dc497f9378be3dfcd57713a54a227397686e1ba4431c4eda0341bbd797) , [fplNetworkResult_AddressInUse](#gga15a23a1dc497f9378be3dfcd57713a54afebeed24c2f85d482a2849b873ca0172) , [fplNetworkResult_AddressNotAvailable](#gga15a23a1dc497f9378be3dfcd57713a54ad0bbeb2b5b59ce366d1599656e737a54) , [fplNetworkResult_NetworkUnreachable](#gga15a23a1dc497f9378be3dfcd57713a54a6bc79f3ca2cbee4d4027baa39c1a8301) , <br> [fplNetworkResult_HostUnreachable](#gga15a23a1dc497f9378be3dfcd57713a54a26f6ccc15a9ec8d35c9fa66eae237ce0) , [fplNetworkResult_HostNotFound](#gga15a23a1dc497f9378be3dfcd57713a54a948fb3067a35a571de9f0a93f8683e5e) , [fplNetworkResult_NotFound](#gga15a23a1dc497f9378be3dfcd57713a54a2b426a3b468fc784e0650332a723ca10) , [fplNetworkResult_MessageTruncated](#gga15a23a1dc497f9378be3dfcd57713a54aaf64156e0ffcf867e97c1b565eecdb0d) , <br> [fplNetworkResult_MessageTooLarge](#gga15a23a1dc497f9378be3dfcd57713a54a30833b08fa073ca240ba040f4e6cb73a) , [fplNetworkResult_First](#gga15a23a1dc497f9378be3dfcd57713a54adb712f28dc438e18db9c1ffca3b72193) , [fplNetworkResult_Last](#gga15a23a1dc497f9378be3dfcd57713a54a8a9f60a7b720ef1232ad7ff4fff6286d) <br> }<br>An enumeration of network result codes. [More...](#ga15a23a1dc497f9378be3dfcd57713a54) |
| enum | [fplNetworkSocketType](#ga43cc6906cbac5639d2b64809d8a64f1f) { [fplNetworkSocketType_None](#gga43cc6906cbac5639d2b64809d8a64f1fa643fb4de06b2b71045070b94278464b4) , [fplNetworkSocketType_Stream](#gga43cc6906cbac5639d2b64809d8a64f1fad7612a5b120d56007f042d4c497bc549) , [fplNetworkSocketType_Datagram](#gga43cc6906cbac5639d2b64809d8a64f1fa659a8db215a216623791a2a249f8cf11) }<br>An enumeration of network socket types. [More...](#ga43cc6906cbac5639d2b64809d8a64f1f) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplNetworkGetLastNativeError](#gad1a588608cc9bf9aeba5c4ee803868d6) (void)<br>Gets the native error code of the last failed network call on the calling thread. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplNetworkGetResultName](#ga909df6465f58ea742d96a5dc50155cb6) (const [fplNetworkResult](#ga15a23a1dc497f9378be3dfcd57713a54) result)<br>Gets the string representation of a network result. |

<a name="details"></a>
## Detailed Description

This category contains the result codes, address families and socket types that every other network category builds on.

The network subsystem is a thin layer over BSD sockets (POSIX) and Winsock 2 (Win32) and requires [fplInitFlags_Network](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daf5d018cc23ab7e332965395105ef7b9f). Pure helpers (byte order, make/parse/format of addresses and endpoints) work without it.

Blocking and non-blocking:

- Every socket is blocking by default, see [fplNetworkSocketFlags_NonBlocking](Network-sockets#gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d) and [fplNetworkSocketSetBlocking()](Network-sockets#ga0f7bdd50cea2516d366ccd1b1669cb76).
- A non-blocking call that cannot make progress returns [fplNetworkResult_WouldBlock](#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20), a non-blocking connect returns [fplNetworkResult_InProgress](#gga15a23a1dc497f9378be3dfcd57713a54a53469c703863b5c667bcb514e54c7caa).
- [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7) waits for any number of sockets at once, with a timeout.
- [fplNetworkResolve()](Network-endpoints-and-name-resolution#ga50db770afea97aabab89dc43eeeb4fd7) and [fplNetworkPing()](Network-ICMP-ping#ga99e20d9b973fa95a31749225f1affe2b) always block, the operating systems have no portable non-blocking variant.
- FPL never creates a thread for networking. Put blocking calls into a thread of your own ([fplThreadCreate()](Threading-and-synchronizations-routines#ga983dbbdf5c5fa3a731402d7b7573690d)) when the caller must not stall.

Threads: one thread may send while another thread receives on the same socket. To wake a thread that blocks in a receive, call [fplNetworkSocketShutdown()](Network-sockets#ga34a6e83b5b5686eda39fb83cf17cb6f5) and close the socket only after that thread has returned.

Signals: no send raises SIGPIPE, a closed connection is reported as [fplNetworkResult_ConnectionReset](#gga15a23a1dc497f9378be3dfcd57713a54ab22da6ff82f3a336804427d8cb2302ce). Interrupted system calls (EINTR) are repeated internally.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gae27d3e673a5d721a82e93fc824e53394"></a>
## fplNetworkAddressFamily

```c
enum fplNetworkAddressFamily
```

An enumeration of network address families.

| Name | Description |
|---|---|
| <a name="ggae27d3e673a5d721a82e93fc824e53394a2166053cfe07f034f3dc0997764b81b9"></a>fplNetworkAddressFamily_None | No address family. |
| <a name="ggae27d3e673a5d721a82e93fc824e53394abb06aef3c0c6c8a944ddf20010e076bb"></a>fplNetworkAddressFamily_IPv4 | Internet Protocol version 4 (AF_INET). |
| <a name="ggae27d3e673a5d721a82e93fc824e53394a6756f3c385937865cf8ed0d31f58b72b"></a>fplNetworkAddressFamily_IPv6 | Internet Protocol version 6 (AF_INET6). |
| <a name="ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce"></a>fplNetworkAddressFamily_Local | Local socket addressed by a file system path (AF_UNIX), e.g. the QMP socket of QEMU. Requires Windows 10 version 1803 or newer, which supports stream sockets only. |

Definition at line [12516](final-platform-layer-h#l12516) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga15a23a1dc497f9378be3dfcd57713a54"></a>
## fplNetworkResult

```c
enum fplNetworkResult
```

An enumeration of network result codes.

| Name | Description |
|---|---|
| <a name="gga15a23a1dc497f9378be3dfcd57713a54ab54f2550670534c73a8eec177c5d4651"></a>fplNetworkResult_Unknown | An error without a matching result code, see [fplNetworkGetLastNativeError()](#gad1a588608cc9bf9aeba5c4ee803868d6). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14"></a>fplNetworkResult_Success | The operation has succeeded. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54aea7dca84d121be8fda575cbdd0e3b521"></a>fplNetworkResult_InvalidArguments | An argument is invalid, e.g. a null pointer, an invalid socket or a family that does not match the socket. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54aaa27123b338ada5692c5326ae954d00d"></a>fplNetworkResult_NotInitialized | The network subsystem is not initialized, see [fplInitFlags_Network](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daf5d018cc23ab7e332965395105ef7b9f). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54affa41e31604d510e536fd77d78d619a9"></a>fplNetworkResult_NotSupported | The operating system does not support the family, the socket type or the option (e.g. no IPv6 stack, local sockets before Windows 10 version 1803). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54aee6b9ddfc872f396a11bbc6fcf1cc0ff"></a>fplNetworkResult_NotImplemented | The function is not implemented on this platform. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a08376426c5fdd1ce5460d9780c896d05"></a>fplNetworkResult_OutOfResources | The system has no socket handles, buffers or memory left. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a5854a8a267b3c0139e570ec309411177"></a>fplNetworkResult_AccessDenied | The operation is not allowed, e.g. a privileged port, a broadcast without [fplNetworkSocketOption_Broadcast](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3ad1f813345d87962d1121135dbb3b68b1) or ICMP for this user. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20"></a>fplNetworkResult_WouldBlock | The non-blocking socket cannot make any progress right now, try again later or wait with [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a53469c703863b5c667bcb514e54c7caa"></a>fplNetworkResult_InProgress | The non-blocking connect has started, see [fplNetworkSocketConnect()](Network-TCP-stream-sockets#ga8411082e9d0a8c7c393a46e2586a393b). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7"></a>fplNetworkResult_Timeout | The timeout has expired. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb"></a>fplNetworkResult_Closed | The peer has closed the connection gracefully, no more data will arrive. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a799957205c85e26613ea239ee1969dad"></a>fplNetworkResult_ConnectionRefused | The peer has refused the connection, nothing listens on the endpoint. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54ab22da6ff82f3a336804427d8cb2302ce"></a>fplNetworkResult_ConnectionReset | The peer has reset the connection, or a send hit a connection that is closed or shut down for sending. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a3df248b32dae2c4d0e2565ed3aa4b187"></a>fplNetworkResult_ConnectionAborted | The local system has aborted the connection. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a6f39dbb87217e91037f2b70caf2846fc"></a>fplNetworkResult_NotConnected | The socket is not connected. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a227397686e1ba4431c4eda0341bbd797"></a>fplNetworkResult_AlreadyConnected | The socket is connected already. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54afebeed24c2f85d482a2849b873ca0172"></a>fplNetworkResult_AddressInUse | The local endpoint is used by another socket already. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54ad0bbeb2b5b59ce366d1599656e737a54"></a>fplNetworkResult_AddressNotAvailable | The local endpoint does not belong to this system. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a6bc79f3ca2cbee4d4027baa39c1a8301"></a>fplNetworkResult_NetworkUnreachable | The network is down or cannot be reached from this system. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a26f6ccc15a9ec8d35c9fa66eae237ce0"></a>fplNetworkResult_HostUnreachable | The host cannot be reached. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a948fb3067a35a571de9f0a93f8683e5e"></a>fplNetworkResult_HostNotFound | The host name does not exist or has no address of the requested family, see [fplNetworkResolve()](Network-endpoints-and-name-resolution#ga50db770afea97aabab89dc43eeeb4fd7). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a2b426a3b468fc784e0650332a723ca10"></a>fplNetworkResult_NotFound | The path of a local socket does not exist. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54aaf64156e0ffcf867e97c1b565eecdb0d"></a>fplNetworkResult_MessageTruncated | The received datagram was larger than the buffer, its rest is lost. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a30833b08fa073ca240ba040f4e6cb73a"></a>fplNetworkResult_MessageTooLarge | The datagram is larger than the protocol allows. |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54adb712f28dc438e18db9c1ffca3b72193"></a>fplNetworkResult_First | First [fplNetworkResult](#ga15a23a1dc497f9378be3dfcd57713a54). |
| <a name="gga15a23a1dc497f9378be3dfcd57713a54a8a9f60a7b720ef1232ad7ff4fff6286d"></a>fplNetworkResult_Last | Last [fplNetworkResult](#ga15a23a1dc497f9378be3dfcd57713a54). |

Definition at line [12454](final-platform-layer-h#l12454) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga43cc6906cbac5639d2b64809d8a64f1f"></a>
## fplNetworkSocketType

```c
enum fplNetworkSocketType
```

An enumeration of network socket types.

| Name | Description |
|---|---|
| <a name="gga43cc6906cbac5639d2b64809d8a64f1fa643fb4de06b2b71045070b94278464b4"></a>fplNetworkSocketType_None | No socket type. |
| <a name="gga43cc6906cbac5639d2b64809d8a64f1fad7612a5b120d56007f042d4c497bc549"></a>fplNetworkSocketType_Stream | Connection-oriented byte stream: TCP for IPv4/IPv6, a local stream socket for [fplNetworkAddressFamily_Local](#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce). |
| <a name="gga43cc6906cbac5639d2b64809d8a64f1fa659a8db215a216623791a2a249f8cf11"></a>fplNetworkSocketType_Datagram | Connectionless datagrams: UDP for IPv4/IPv6, a local datagram socket for [fplNetworkAddressFamily_Local](#ggae27d3e673a5d721a82e93fc824e53394ad12032297345d49c97775d51073ab9ce) (POSIX only). |

Definition at line [12531](final-platform-layer-h#l12531) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gad1a588608cc9bf9aeba5c4ee803868d6"></a>
## fplNetworkGetLastNativeError()

```c
fpl_platform_api int32_t fplNetworkGetLastNativeError ( void )
```

Gets the native error code of the last failed network call on the calling thread.

> **Returns:** Returns errno on POSIX or WSAGetLastError() on Win32.

> **Note:** Call it right after the failing function, any other call can overwrite it.

<a name="ga909df6465f58ea742d96a5dc50155cb6"></a>
## fplNetworkGetResultName()

```c
fpl_common_api const char * fplNetworkGetResultName ( const fplNetworkResult result)
```

Gets the string representation of a network result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | result | The [fplNetworkResult](#ga15a23a1dc497f9378be3dfcd57713a54). |

> **Returns:** Returns the name of the result, e.g. "WouldBlock".
