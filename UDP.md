### Table of Contents

- [Sending and receiving datagrams](#section_category_network_udp_sendreceive)
- [Broadcasts](#section_category_network_udp_broadcast)

UDP sends single datagrams without a connection: each one arrives completely or not at all, in any order.

# <a name="section_category_network_udp_sendreceive"></a> Sending and receiving datagrams

```c
 udpSocket;
(, , , &udpSocket);
 anyAddress = ();
 bindEndpoint = (anyAddress, 7777);
(&udpSocket, &bindEndpoint);

uint8_t datagram[1500];
size_t receivedSize = 0;
 sender;
if ((&udpSocket, datagram, sizeof(datagram), , &sender, &receivedSize) == ) {
    // Answer the sender with the same data
    size_t sentSize = 0;
    (&udpSocket, datagram, receivedSize, &sender, &sentSize);
}
```

- A datagram larger than the buffer returns [fplNetworkResult_MessageTruncated](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54aaf64156e0ffcf867e97c1b565eecdb0d), the buffer is full and the rest is lost.
- A datagram larger than the protocol allows returns [fplNetworkResult_MessageTooLarge](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a30833b08fa073ca240ba040f4e6cb73a).
- A datagram socket can be connected with [fplNetworkSocketConnect()](Network-TCP-stream-sockets#ga8411082e9d0a8c7c393a46e2586a393b), then [fplNetworkSocketSend()](Network-TCP-stream-sockets#gae85c44174d8655587df3b1b0390c41ba) and [fplNetworkSocketReceive()](Network-TCP-stream-sockets#ga176cc23fd30e32c9389cac3041c98091) talk to that one peer only.
- A datagram to a port nobody listens on is lost silently on every platform, no later receive reports it.

# <a name="section_category_network_udp_broadcast"></a> Broadcasts

```c
(&udpSocket, , 1);
 broadcastAddress = ();
 everyone = (broadcastAddress, 7777);
size_t sentSize = 0;
(&udpSocket, "who is there?", 13, &everyone, &sentSize);
```

> **Note:** Without
> 
> [fplNetworkSocketOption_Broadcast](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3ad1f813345d87962d1121135dbb3b68b1)
> the system refuses a broadcast with
> 
> [fplNetworkResult_AccessDenied](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a5854a8a267b3c0139e570ec309411177)
> . Broadcasts exist for IPv4 only.
