### Table of Contents

- [Poll entries](#section_category_network_poll_entries)
- [In a frame loop](#section_category_network_poll_frameloop)

[fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7) waits until at least one of any number of sockets is ready, with a timeout. It works with blocking and non-blocking sockets alike and is what lets one thread serve many connections.

# <a name="section_category_network_poll_entries"></a> Poll entries

Every [fplNetworkPollEntry](fplNetworkPollEntry-Struct-Reference) names one socket and the [fplNetworkPollFlags](Network-polling#ga9b364ddcbd48930fd847a0425275c780) to wait for: [fplNetworkPollFlags_Read](Network-polling#gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2) for data, a connection to accept or a closed peer, [fplNetworkPollFlags_Write](Network-polling#gga9b364ddcbd48930fd847a0425275c780a3ae3fed577aed7b82ab5691d18e8f830) for room in the send buffer or a finished connect.

[fplNetworkPoll()](Network-polling#ga2fe4964f9bce3d7f45940db0cd4d14f7) writes the flags that occurred into [fplNetworkPollEntry::returnedFlags](fplNetworkPollEntry-Struct-Reference#ac7a0647cf268e9f8be01ac4460e4497b), which may also contain [fplNetworkPollFlags_Error](Network-polling#gga9b364ddcbd48930fd847a0425275c780a61c179084cedb82b3fb5bd4326275f00), [fplNetworkPollFlags_HangUp](Network-polling#gga9b364ddcbd48930fd847a0425275c780a551d0b1a031e44a90cfde4094b86ce1c) (POSIX only) or [fplNetworkPollFlags_Invalid](Network-polling#gga9b364ddcbd48930fd847a0425275c780a132181db6e68e410d6d91e27b19f9114). An entry without a socket is skipped.

```c
 entries[1 + MAX_CLIENTS];
entries[0]. = &listenSocket;
entries[0]. = ;
for (size_t clientIndex = 0; clientIndex < MAX_CLIENTS; ++clientIndex) {
    entries[1 + clientIndex]. = clients[clientIndex].isConnected ? &clients[clientIndex].networkSocket : ;
    entries[1 + clientIndex]. = clients[clientIndex].hasPendingData ? ( | ) : ;
}

size_t readyCount = 0;
 pollResult = (entries, (entries), 250, &readyCount);
if (pollResult == ) {
    if (entries[0].returnedFlags & ) {
        // Accept the new connection
    }
    // Receive from every client with fplNetworkPollFlags_Read, send to every client with fplNetworkPollFlags_Write
}
// fplNetworkResult_Timeout: nothing happened within 250 milliseconds
```

# <a name="section_category_network_poll_frameloop"></a> In a frame loop

A game or a window polls with a timeout of zero once per frame: the call only looks at the sockets and never waits, so the frame rate stays untouched and no thread is needed.

The sockets are non-blocking then, and every receive is repeated until it returns [fplNetworkResult_WouldBlock](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a90ddc1fe92c5fa1e9abb543d69cabf20).

> **Note:** There is no upper limit for the number of entries. Win32 uses select() with sets of any size, POSIX uses poll().
