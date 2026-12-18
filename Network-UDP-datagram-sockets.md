This category contains the functions for connectionless datagram sockets: UDP over IPv4/IPv6 and local datagram sockets (POSIX only). [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketReceiveFrom](#ga54aece7bc15192946658f329b4fdac09) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, void \*buffer, const size_t maxBufferSize, const [fplNetworkReceiveFlags](Network-sockets#gad14f9573fe407d2bd342952aa60b51ea) flags, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outRemoteEndpoint, size_t \*outReceivedSize)<br>Receives one datagram and the endpoint it came from. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketSendTo](#ga8830ffd6be523c5f24fa028bf11b7716) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const void \*data, const size_t dataSize, const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*remoteEndpoint, size_t \*outSentSize)<br>Sends one datagram to a remote endpoint. |

<a name="details"></a>
## Detailed Description

This category contains the functions for connectionless datagram sockets: UDP over IPv4/IPv6 and local datagram sockets (POSIX only).

Each datagram arrives whole or not at all, in no guaranteed order and possibly not at all. Bind a socket to receive on a known port, [fplNetworkSocketConnect()](Network-TCP-stream-sockets#ga8411082e9d0a8c7c393a46e2586a393b) a socket to talk to one peer with [fplNetworkSocketSend()](Network-TCP-stream-sockets#gae85c44174d8655587df3b1b0390c41ba) and [fplNetworkSocketReceive()](Network-TCP-stream-sockets#ga176cc23fd30e32c9389cac3041c98091). An ICMP "port unreachable" caused by an earlier send is never reported, on any platform.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga54aece7bc15192946658f329b4fdac09"></a>
## fplNetworkSocketReceiveFrom()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketReceiveFrom ( const fplNetworkSocket * networkSocket, void * buffer, const size_t maxBufferSize, const fplNetworkReceiveFlags flags, fplNetworkEndpoint * outRemoteEndpoint, size_t * outReceivedSize )
```

Receives one datagram and the endpoint it came from.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the datagram [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[out\] | buffer | Reference to the target buffer. |
| \[in\] | maxBufferSize | The size of the target buffer in bytes, at least one. |
| \[in\] | flags | The [fplNetworkReceiveFlags](Network-sockets#gad14f9573fe407d2bd342952aa60b51ea), [fplNetworkReceiveFlags_WaitAll](Network-sockets#ggad14f9573fe407d2bd342952aa60b51eaa748ce67b95d092e1092cbf185554e3f4) is not allowed. |
| \[out\] | outRemoteEndpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) of the sender or fpl_null. |
| \[out\] | outReceivedSize | Reference to the number of bytes received. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when a datagram was received,
> 
> [fplNetworkResult_MessageTruncated](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54aaf64156e0ffcf867e97c1b565eecdb0d)
> when it was larger than the buffer (outReceivedSize is maxBufferSize, the rest is lost),
> 
> [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20)
> when nothing waits on a non-blocking socket,
> 
> [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7)
> when
> 
> [fplNetworkSocketOption_ReceiveTimeout](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3aa15ea9ad0ec318c714cf5cfde78f4a0d)
> has expired, another result otherwise.

> **Note:** An ICMP "port unreachable" caused by an earlier send is never reported here, on any platform.

<a name="ga8830ffd6be523c5f24fa028bf11b7716"></a>
## fplNetworkSocketSendTo()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketSendTo ( const fplNetworkSocket * networkSocket, const void * data, const size_t dataSize, const fplNetworkEndpoint * remoteEndpoint, size_t * outSentSize )
```

Sends one datagram to a remote endpoint.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the datagram [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | data | Reference to the data. |
| \[in\] | dataSize | The number of bytes of the datagram. |
| \[in\] | remoteEndpoint | Reference to the remote [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference), its family must match the socket. |
| \[out\] | outSentSize | Reference to the number of bytes sent, always dataSize on success. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the datagram was sent,
> 
> [fplNetworkResult_MessageTooLarge](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a30833b08fa073ca240ba040f4e6cb73a)
> when it is larger than the protocol allows,
> 
> [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20)
> when a non-blocking socket has no room, another result otherwise.
