### Table of Contents

- [Initialization](#section_category_network_basics_init)
- [Results and errors](#section_category_network_basics_results)
- [Blocking and non-blocking](#section_category_network_basics_blocking)
- [Threads](#section_category_network_basics_threads)
- [Platform differences](#section_category_network_basics_platforms)
- [Linking](#section_category_network_basics_linking)

FPL has a thin network layer over BSD sockets (POSIX) and Winsock 2 (Win32): TCP and UDP over IPv4 and IPv6, local stream sockets (AF_UNIX), polling of many sockets at once, name resolution and ping.

Every socket function maps to one system call, so what is known about sockets applies as it is.

# <a name="section_category_network_basics_init"></a> Initialization

The network needs [fplInitFlags_Network](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daf5d018cc23ab7e332965395105ef7b9f), which is part of [fplInitFlags_All](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da1efcac3983d042db1f6266af67535a71).

Without it every socket function returns [fplNetworkResult_NotInitialized](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54aaa27123b338ada5692c5326ae954d00d). The pure helpers - byte order, addresses and endpoints - work without any initialization.

```c
if (( | , )) {
    // Sockets, polling, name resolution and ping can be used now
    ();
}
```

> **Note:** Define FPL_NO_NETWORK to compile the network subsystem out, the pure helpers stay.

# <a name="section_category_network_basics_results"></a> Results and errors

Every call returns a [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54), [fplNetworkGetResultName()](Network-basics#ga909df6465f58ea742d96a5dc50155cb6) gives its name for a log line and [fplNetworkGetLastNativeError()](Network-basics#gad1a588608cc9bf9aeba5c4ee803868d6) the raw errno or WSAGetLastError() code of the calling thread.

Results of the operating system are only returned and logged, they do not go into [fplGetLastError()](Error-Handling#gab38a001e602177b8463df215bff5e779): a connection that ends is no error of the program. Invalid arguments are, as everywhere in FPL.

```c
 result = (&clientSocket, &endpoint);
if (result != ) {
    const char *resultName = (result);
    int32_t nativeError = ();
    ("Connect failed: %s (native error %d)\n", resultName, nativeError);
}
```

# <a name="section_category_network_basics_blocking"></a> Blocking and non-blocking

Every socket starts blocking. [fplNetworkSocketFlags_NonBlocking](Network-sockets#gga8e358429af24c125c519546dba9d8367a9fa2be4251c488c523bc8f1bc2adeb6d) at creation or [fplNetworkSocketSetBlocking()](Network-sockets#ga0f7bdd50cea2516d366ccd1b1669cb76) switches the mode.

- A blocking call waits. [fplNetworkSocketOption_ReceiveTimeout](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3aa15ea9ad0ec318c714cf5cfde78f4a0d) and [fplNetworkSocketOption_SendTimeout](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3a97adc47e42883cb2d4b07154fdd46ccf) limit the wait, an expired call returns [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7). The send timeout limits a blocking connect too.
- A non-blocking call that cannot make progress returns [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20), a non-blocking connect returns [fplNetworkResult_InProgress](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a53469c703863b5c667bcb514e54c7caa). [fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7) waits for any number of sockets, see [Polling Many Sockets](Polling-Many-Sockets).

[fplNetworkResolve()](Network-endpoints-and-name-resolution#ga50db770afea97aabab89dc43eeeb4fd7) and [fplNetworkPing()](Network-ICMP-ping#ga99e20d9b973fa95a31749225f1affe2b) always block, there is no portable non-blocking variant of them.

# <a name="section_category_network_basics_threads"></a> Threads

FPL never creates a thread for networking. When a blocking call must not stall the caller, it belongs into a thread of your own, see [fplThreadCreate()](Threading-and-synchronizations-routines#ga983dbbdf5c5fa3a731402d7b7573690d).

One thread may send while another one receives on the same socket. To wake a thread that blocks in a receive, shut the socket down and close it only after that thread has returned:

```c
// The receive in the other thread returns fplNetworkResult_Closed
(&networkSocket, );
(receiveThread, );
(&networkSocket);
```

> **Note:** Closing a socket that another thread still uses is a race on every platform, and Linux does not even wake the waiting thread.

# <a name="section_category_network_basics_platforms"></a> Platform differences

FPL makes both platforms answer the same way, the rest is written down at the functions:

- No send raises SIGPIPE, a connection the peer has dropped is [fplNetworkResult_ConnectionReset](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ab22da6ff82f3a336804427d8cb2302ce) everywhere.
- An ICMP "port unreachable" never turns up as an error of a later UDP receive, on Windows neither.
- [fplNetworkSocketOption_ReceiveBufferSize](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3a2f51f772de7df9567b280ba67a8da486) and [fplNetworkSocketOption_SendBufferSize](Network-sockets#gga87cb8896f6091b6f8c972b1486cf10c3a22bceac5ab07fa43d35598c454e0caaf) read back the value that was set, although Linux reserves twice as much.
- An IPv6 socket is IPv6-only unless [fplNetworkSocketFlags_DualStack](Network-sockets#gga8e358429af24c125c519546dba9d8367a993ea20962f81b331fc0d12f04af09b8) is given, whatever the default of the system is.
- [fplNetworkPollFlags_HangUp](Network-polling#gga9b364ddcbd48930fd847a0425275c780a551d0b1a031e44a90cfde4094b86ce1c) comes from POSIX only, Win32 reports [fplNetworkPollFlags_Read](Network-polling#gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2) and the receive returns the outcome.
- Win32: local sockets need Windows 10 version 1803 or newer and are stream sockets only, Windows XP has no dual-stack sockets, and waking a blocked receive needs Windows Vista or newer.

# <a name="section_category_network_basics_linking"></a> Linking

FPL loads Winsock and the ICMP functions at runtime. A Win32 build with FPL_NO_RUNTIME_LINKING links **ws2_32** and **iphlpapi**, POSIX needs nothing extra.

> **Note:** On Win32, FPL includes winsock2.h before windows.h. A program that includes windows.h on its own before FPL has to define WIN32_LEAN_AND_MEAN first, otherwise the old Winsock 1 header collides with Winsock 2: MSVC fails with redefinitions, MinGW warns.
