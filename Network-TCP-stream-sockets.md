This category contains the functions for connection-oriented stream sockets: TCP over IPv4/IPv6 and local stream sockets. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketAccept](#ga8ff179fa0a044bb988dce611cb9a91a9) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*listenSocket, const [fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367) flags, [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*outSocket, [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*outRemoteEndpoint)<br>Accepts the next pending connection of a listening socket. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketConnect](#ga8411082e9d0a8c7c393a46e2586a393b) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) \*remoteEndpoint)<br>Connects a socket to a remote endpoint. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketListen](#ga4009ad595317fb645f66bce9c1f7ddd8) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const uint32_t backlog)<br>Lets a bound stream socket listen for incoming connections. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketReceive](#ga176cc23fd30e32c9389cac3041c98091) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, void \*buffer, const size_t maxBufferSize, const [fplNetworkReceiveFlags](Network-sockets#gad14f9573fe407d2bd342952aa60b51ea) flags, size_t \*outReceivedSize)<br>Receives data from a connected socket. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkSocketSend](#gae85c44174d8655587df3b1b0390c41ba) (const [fplNetworkSocket](fplNetworkSocket-Struct-Reference) \*networkSocket, const void \*data, const size_t dataSize, size_t \*outSentSize)<br>Sends data on a connected socket. |

<a name="details"></a>
## Detailed Description

This category contains the functions for connection-oriented stream sockets: TCP over IPv4/IPv6 and local stream sockets.

Server: [fplNetworkSocketCreate()](Network-sockets#ga2d9d4ebae69d134ab9507fe3dd4163e1), [fplNetworkSocketBind()](Network-sockets#gada12f3971e7e0a3a9a7ff70c9ca8bc4f), [fplNetworkSocketListen()](#ga4009ad595317fb645f66bce9c1f7ddd8), then [fplNetworkSocketAccept()](#ga8ff179fa0a044bb988dce611cb9a91a9) per client. Client: [fplNetworkSocketCreate()](Network-sockets#ga2d9d4ebae69d134ab9507fe3dd4163e1), [fplNetworkSocketConnect()](#ga8411082e9d0a8c7c393a46e2586a393b), then [fplNetworkSocketSend()](#gae85c44174d8655587df3b1b0390c41ba) and [fplNetworkSocketReceive()](#ga176cc23fd30e32c9389cac3041c98091). A stream has no message boundaries: one send can arrive in several receives and several sends in one receive.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga8ff179fa0a044bb988dce611cb9a91a9"></a>
## fplNetworkSocketAccept()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketAccept ( const fplNetworkSocket * listenSocket, const fplNetworkSocketFlags flags, fplNetworkSocket * outSocket, fplNetworkEndpoint * outRemoteEndpoint )
```

Accepts the next pending connection of a listening socket.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | listenSocket | Reference to the listening [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | flags | The [fplNetworkSocketFlags](Network-sockets#ga8e358429af24c125c519546dba9d8367) of the new socket, only [fplNetworkSocketFlags_NonBlocking](Network-sockets#gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d) is used. |
| \[out\] | outSocket | Reference to the new connected [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[out\] | outRemoteEndpoint | Reference to the [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) of the peer or fpl_null. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when a connection was accepted,
> 
> [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20)
> when a non-blocking listening socket has no pending connection, another result otherwise.

> **Note:** The new socket never inherits the blocking mode of the listening socket, on any platform; it follows the flags.

<a name="ga8411082e9d0a8c7c393a46e2586a393b"></a>
## fplNetworkSocketConnect()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketConnect ( const fplNetworkSocket * networkSocket, const fplNetworkEndpoint * remoteEndpoint )
```

Connects a socket to a remote endpoint.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | remoteEndpoint | Reference to the remote [fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference), its family must match the socket. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when connected, another result otherwise. A non-blocking socket returns
> 
> [fplNetworkResult_InProgress](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a53469c703863b5c667bcb514e54c7caa)
> , then wait with
> 
> [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7)
> for
> 
> [fplNetworkPollFlags_Write](Network-polling#gga9b364ddcbd48930fd847a0425275c780a3ae3fed577aed7b82ab5691d18e8f830)
> and read the outcome with
> 
> [fplNetworkSocketGetError()](Network-sockets#gafc92c1d2115f1f05e7f6b9ca7a9f8a33)
> .

> **Note:** A blocking connect waits as long as the operating system decides, often more than a minute for an unreachable host. For a timeout of your own, connect non-blocking and poll.

On a datagram socket this only sets the default peer for
> 
> [fplNetworkSocketSend()](#gae85c44174d8655587df3b1b0390c41ba)
> and lets
> 
> [fplNetworkSocketReceive()](#ga176cc23fd30e32c9389cac3041c98091)
> take datagrams of that peer only, nothing is sent.

<a name="ga4009ad595317fb645f66bce9c1f7ddd8"></a>
## fplNetworkSocketListen()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketListen ( const fplNetworkSocket * networkSocket, const uint32_t backlog )
```

Lets a bound stream socket listen for incoming connections.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the bound [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | backlog | The maximum number of pending connections or zero for the maximum of the system (SOMAXCONN). |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when the socket listens, another result otherwise.

<a name="ga176cc23fd30e32c9389cac3041c98091"></a>
## fplNetworkSocketReceive()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketReceive ( const fplNetworkSocket * networkSocket, void * buffer, const size_t maxBufferSize, const fplNetworkReceiveFlags flags, size_t * outReceivedSize )
```

Receives data from a connected socket.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the connected [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[out\] | buffer | Reference to the target buffer. |
| \[in\] | maxBufferSize | The size of the target buffer in bytes, at least one. |
| \[in\] | flags | The [fplNetworkReceiveFlags](Network-sockets#gad14f9573fe407d2bd342952aa60b51ea). |
| \[out\] | outReceivedSize | Reference to the number of bytes received. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when at least one byte was received,
> 
> [fplNetworkResult_Closed](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb)
> when the peer has closed the connection gracefully,
> 
> [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20)
> when nothing waits on a non-blocking socket,
> 
> [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7)
> when
> 
> [fplNetworkSocketOption_ReceiveTimeout](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3aa15ea9ad0ec318c714cf5cfde78f4a0d)
> has expired, another result otherwise.

<a name="gae85c44174d8655587df3b1b0390c41ba"></a>
## fplNetworkSocketSend()

```c
fpl_platform_api fplNetworkResult fplNetworkSocketSend ( const fplNetworkSocket * networkSocket, const void * data, const size_t dataSize, size_t * outSentSize )
```

Sends data on a connected socket.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | networkSocket | Reference to the connected [fplNetworkSocket](fplNetworkSocket-Struct-Reference). |
| \[in\] | data | Reference to the data. |
| \[in\] | dataSize | The number of bytes to send. |
| \[out\] | outSentSize | Reference to the number of bytes sent, which can be less than dataSize; send the rest with a further call. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when at least one byte was sent,
> 
> [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20)
> when a non-blocking socket could not take a single byte, another result otherwise.
