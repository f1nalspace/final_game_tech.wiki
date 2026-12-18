This category contains the function that waits for several sockets at once. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplNetworkPollEntry](fplNetworkPollEntry-Struct-Reference)<br>[fplNetworkPollFlags](#ga9b364ddcbd48930fd847a0425275c780) operator overloads for C++ [More...](fplNetworkPollEntry-Struct-Reference#details) |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplNetworkPollFlags](#ga9b364ddcbd48930fd847a0425275c780) { <br> [fplNetworkPollFlags_None](#gga9b364ddcbd48930fd847a0425275c780ab13cad9364f0013835545345af76f350) , [fplNetworkPollFlags_Read](#gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2) , [fplNetworkPollFlags_Write](#gga9b364ddcbd48930fd847a0425275c780a3ae3fed577aed7b82ab5691d18e8f830) , [fplNetworkPollFlags_Error](#gga9b364ddcbd48930fd847a0425275c780a61c179084cedb82b3fb5bd4326275f00) , <br> [fplNetworkPollFlags_HangUp](#gga9b364ddcbd48930fd847a0425275c780a551d0b1a031e44a90cfde4094b86ce1c) , [fplNetworkPollFlags_Invalid](#gga9b364ddcbd48930fd847a0425275c780a132181db6e68e410d6d91e27b19f9114) <br> }<br>An enumeration of poll flags, the states a socket can be waited for. [More...](#ga9b364ddcbd48930fd847a0425275c780) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplNetworkResult](Network-basics#ga15a23a1dc497f9378be3dfcd57713a54) | [fplNetworkPoll](#ga2fe4964f9bce3d7f45940db0cd4d14f7) ([fplNetworkPollEntry](fplNetworkPollEntry-Struct-Reference) \*entries, const size_t entryCount, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout, size_t \*outReadyCount)<br>Waits until at least one of the sockets is ready or the timeout expires (poll on POSIX, select on Win32). |

<a name="details"></a>
## Detailed Description

This category contains the function that waits for several sockets at once.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga9b364ddcbd48930fd847a0425275c780"></a>
## fplNetworkPollFlags

```c
enum fplNetworkPollFlags
```

An enumeration of poll flags, the states a socket can be waited for.

| Name | Description |
|---|---|
| <a name="gga9b364ddcbd48930fd847a0425275c780ab13cad9364f0013835545345af76f350"></a>fplNetworkPollFlags_None | No flags. |
| <a name="gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2"></a>fplNetworkPollFlags_Read | Data can be received without blocking, a listening socket has a connection to accept, or the peer has closed (the receive then returns [fplNetworkResult_Closed](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb)). |
| <a name="gga9b364ddcbd48930fd847a0425275c780a3ae3fed577aed7b82ab5691d18e8f830"></a>fplNetworkPollFlags_Write | Data can be sent without blocking, or a non-blocking connect has finished (read its outcome with [fplNetworkSocketGetError()](Network-sockets#gafc92c1d2115f1f05e7f6b9ca7a9f8a33)). |
| <a name="gga9b364ddcbd48930fd847a0425275c780a61c179084cedb82b3fb5bd4326275f00"></a>fplNetworkPollFlags_Error | Returned only: an error is pending, see [fplNetworkSocketGetError()](Network-sockets#gafc92c1d2115f1f05e7f6b9ca7a9f8a33). |
| <a name="gga9b364ddcbd48930fd847a0425275c780a551d0b1a031e44a90cfde4094b86ce1c"></a>fplNetworkPollFlags_HangUp | Returned only: the connection was closed or reset. POSIX only, Win32 reports [fplNetworkPollFlags_Read](#gga9b364ddcbd48930fd847a0425275c780a40e61ea1850732c08f748bc729c538a2) and the receive returns the outcome. |
| <a name="gga9b364ddcbd48930fd847a0425275c780a132181db6e68e410d6d91e27b19f9114"></a>fplNetworkPollFlags_Invalid | Returned only: the socket is not valid. |

Definition at line [13072](final-platform-layer-h#l13072) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga2fe4964f9bce3d7f45940db0cd4d14f7"></a>
## fplNetworkPoll()

```c
fpl_platform_api fplNetworkResult fplNetworkPoll ( fplNetworkPollEntry * entries, const size_t entryCount, const fplTimeoutValue timeout, size_t * outReadyCount )
```

Waits until at least one of the sockets is ready or the timeout expires (poll on POSIX, select on Win32).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | entries | The array of [fplNetworkPollEntry](fplNetworkPollEntry-Struct-Reference). |
| \[in\] | entryCount | The number of entries, at least one, there is no upper limit. |
| \[in\] | timeout | The timeout in milliseconds, zero only checks the states, [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90) waits without limit. |
| \[out\] | outReadyCount | Reference to the number of entries with returned flags or fpl_null. |

> **Returns:** Returns
> 
> [fplNetworkResult_Success](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ae9fa5bc7f8ec8d236c7956131342ec14)
> when at least one socket is ready,
> 
> [fplNetworkResult_Timeout](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a270c66891d261f21effe32f7831b75b7)
> when none became ready in time, another result otherwise.

> **Note:** Works with blocking and non-blocking sockets alike.
