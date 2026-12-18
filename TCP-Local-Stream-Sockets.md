### Table of Contents

- [A server](#section_category_network_tcp_server)
- [A client](#section_category_network_tcp_client)
- [Sending and receiving](#section_category_network_tcp_data)
- [Local sockets](#section_category_network_tcp_local)

TCP sockets and local stream sockets work the same way, they only differ in their endpoints. A stream has no message boundaries: one send can arrive in many receives and many sends in one receive.

# <a name="section_category_network_tcp_server"></a> A server

```c
 listenSocket;
(, , , &listenSocket);

 loopback = ();
 bindEndpoint = (loopback, 7777);
(&listenSocket, &bindEndpoint);
(&listenSocket, 0); // 0 is the default backlog of the system

for (;;) {
     clientSocket;
     clientEndpoint;
    if ((&listenSocket, , &clientSocket, &clientEndpoint) == ) {
        // Serve the client, in a thread of its own or with fplNetworkPoll()
        (&clientSocket);
    }
}
```

- Port zero lets the system choose a free port, [fplNetworkSocketGetLocalEndpoint()](Network-sockets#gacaf7c410dc1f40486be43c9db2f0f9d6) tells which one.
- [fplNetworkSocketFlags_ReuseAddress](Network-sockets#gga8e358429af24c125c519546dba9d8367a183981ff81da7e3074acd85a00f7a075) lets a restarted server bind its port again while connections of the old one still wait in TIME_WAIT. On POSIX the old server must have used the flag as well.
- An IPv6 server with [fplNetworkSocketFlags_DualStack](Network-sockets#gga8e358429af24c125c519546dba9d8367a993ea20962f81b331fc0d12f04af09b8) bound to "\[::\]" serves IPv4 clients too, they show up with IPv4-mapped addresses.
- The accepted socket gets the flags given to [fplNetworkSocketAccept()](Network-TCP-stream-sockets#ga8ff179fa0a044bb988dce611cb9a91a9), on every platform. Nothing is inherited from the listening socket.

> **Note:** Binding to the loopback address keeps a server unreachable from other machines. Bind to the wildcard address only when that is wanted.

# <a name="section_category_network_tcp_client"></a> A client

A blocking connect waits until the connection stands or fails, at most for the send timeout when one is set:

```c
 clientSocket;
(, , , &clientSocket);
(&clientSocket, , 5000);
 connectResult = (&clientSocket, &serverEndpoint);
// fplNetworkResult_ConnectionRefused when nothing listens, fplNetworkResult_Timeout when no answer came
```

A non-blocking connect returns [fplNetworkResult_InProgress](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a53469c703863b5c667bcb514e54c7caa) at once. The socket becomes writable when the connect has finished, and its error tells the outcome:

```c
 connectResult = (&clientSocket, &serverEndpoint);
if (connectResult == ) {
     entry = ;
    entry. = &clientSocket;
    entry. = ;
    if ((&entry, 1, 5000, ) == ) {
        connectResult = (&clientSocket);
    }
}
```

> **Note:** Windows cannot connect a socket again after its connect has failed, so a portable client closes it and creates a new one for the next attempt.

# <a name="section_category_network_tcp_data"></a> Sending and receiving

A send may take only a part of the data, which is normal for a stream:

```c
static bool SendAll(const  *networkSocket, const uint8_t *data, size_t size) {
    while (size > 0) {
        size_t sentSize = 0;
        if ((networkSocket, data, size, &sentSize) != ) {
            return false;
        }
        data += sentSize;
        size -= sentSize;
    }
    return true;
}
```

[fplNetworkSocketReceive()](Network-TCP-stream-sockets#ga176cc23fd30e32c9389cac3041c98091) returns what has arrived, at least one byte. [fplNetworkResult_Closed](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb) means the peer has closed gracefully and no more data will come.

[fplNetworkReceiveFlags_WaitAll](Network-sockets#ggad14f9573fe407d2bd342952aa60b51eaa748ce67b95d092e1092cbf185554e3f4) waits until the buffer is full (blocking sockets only), [fplNetworkReceiveFlags_Peek](Network-sockets#ggad14f9573fe407d2bd342952aa60b51eaab0e49803973fb835150e108373f1c166) reads without removing the data.

[fplNetworkSocketShutdown()](Network-sockets#ga34a6e83b5b5686eda39fb83cf17cb6f5) with [fplNetworkShutdownMode_Send](Network-sockets#ggae3c6389b230e3cde0f9d5412a168e204a00a65002150ee88b390ba115662b24db) tells the peer that nothing more follows, while the socket can still receive its answer.

> **Note:** [fplNetworkSocketOption_NoDelay](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3abbc8f0f4505b88eeab7572bbbbf184e0)
> sends small writes at once. A server that writes every answer completely in one send does not need it, a protocol of many small messages does.

# <a name="section_category_network_tcp_local"></a> Local sockets

A local socket is a file of the file system, which makes it the usual way to talk to a service on the same machine - e.g. the QEMU machine protocol, see [Example: QEMU Machine Protocol](Example-QEMU-Machine-Protocol).

```c
 endpoint;
("/tmp/myservice.sock", &endpoint);
 clientSocket;
(, , , &clientSocket);
 connectResult = (&clientSocket, &endpoint);
// fplNetworkResult_NotFound when the file does not exist, fplNetworkResult_ConnectionRefused when nobody listens on it
```

- The socket file stays after the server closes its socket, FPL never deletes it. A server deletes it with [fplFileDelete()](Files-IO-functions#gad9c42b4dedb357fd0297651a0f138571) before it binds again, otherwise the bind returns [fplNetworkResult_AddressInUse](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54afebeed24c2f85d482a2849b873ca0172).
- A file another server still listens on must not be deleted: a connect that returns [fplNetworkResult_ConnectionRefused](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a799957205c85e26613ea239ee1969dad) tells that the file is a stale one.
- The path is limited to FPL_NETWORK_LOCAL_PATH_MAX_LENGTH characters (104 on BSD and macOS), [fplNetworkMakeEndpointLocal()](Network-endpoints-and-name-resolution#ga9a0075cc4e8457d227324df48104c347) checks the limit of the platform.
- Windows supports local stream sockets from Windows 10 version 1803 on, older versions return [fplNetworkResult_NotSupported](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54affa41e31604d510e536fd77d78d619a9).
