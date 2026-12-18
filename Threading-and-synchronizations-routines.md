This category contains functions/types for dealing with concurrent programming, such as threads, mutexes, conditions, etc. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplConditionVariable](fplConditionVariable-Struct-Reference)<br>Stores the condition variable structure. [More...](fplConditionVariable-Struct-Reference#details) |
| union | [fplInternalConditionVariable](fplInternalConditionVariable-Union-Reference)<br>Stores the internal condition variable for any platform. [More...](fplInternalConditionVariable-Union-Reference#details) |
| union | [fplInternalMutexHandle](fplInternalMutexHandle-Union-Reference)<br>Stores the internal mutex handle for any platform. [More...](fplInternalMutexHandle-Union-Reference#details) |
| union | [fplInternalSemaphoreHandle](fplInternalSemaphoreHandle-Union-Reference)<br>Stores the internal semaphore handle for any platform. [More...](fplInternalSemaphoreHandle-Union-Reference#details) |
| union | [fplInternalSignalHandle](fplInternalSignalHandle-Union-Reference)<br>Stores the internal signal handle for any platform. [More...](fplInternalSignalHandle-Union-Reference#details) |
| union | [fplInternalThreadHandle](fplInternalThreadHandle-Union-Reference)<br>Stores the thread handle for any platform. [More...](fplInternalThreadHandle-Union-Reference#details) |
| struct | [fplMutexHandle](fplMutexHandle-Struct-Reference)<br>Stores the mutex handle structure. [More...](fplMutexHandle-Struct-Reference#details) |
| struct | [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference)<br>Stores the semaphore handle structure. [More...](fplSemaphoreHandle-Struct-Reference#details) |
| struct | [fplSignalHandle](fplSignalHandle-Struct-Reference)<br>Stores the signal handle structure. [More...](fplSignalHandle-Struct-Reference#details) |
| struct | [fplThreadHandle](fplThreadHandle-Struct-Reference)<br>Stores the thread handle structure. [More...](fplThreadHandle-Struct-Reference#details) |
| struct | [fplThreadParameters](fplThreadParameters-Struct-Reference)<br>Stores creation parameters for [fplThreadCreateWithParameters()](#ga02f4f0c966644f8fc5d503b8ad7e6421). [More...](fplThreadParameters-Struct-Reference#details) |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef void | [fpl_run_thread_callback](#gaa54962df65b03ccfcc0b243787136068)(const [fplThreadHandle](fplThreadHandle-Struct-Reference) \*thread, void \*data)<br>A function definition for a callback to execute user code inside another thread. |
| typedef uint32_t | [fplThreadState](#ga037f3ad678a072746a681e9775340b5e)<br>A type definition that maps [fplThreadStates](#ga60081336f31437313a841e4f75f3fea8) into a 32-bit integer for atomic storage. |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplSignalValue](#ga158b7a27a364ecfb865eb4bdaef92a61) { [fplSignalValue_Unset](#gga158b7a27a364ecfb865eb4bdaef92a61a910c1187ccf618343f3dc4fc280e5c32) , [fplSignalValue_Set](#gga158b7a27a364ecfb865eb4bdaef92a61afa3e5c27f9c4c6748a224923559b2519) }<br>An enumeration of signal values. [More...](#ga158b7a27a364ecfb865eb4bdaef92a61) |
| enum | [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6) { <br> [fplThreadPriority_Unknown](#gga60afb1c87d3ea788b4b7d000155a9ce6ac55d532b8ec133511a32a81119a451be) , [fplThreadPriority_Idle](#gga60afb1c87d3ea788b4b7d000155a9ce6a191341a7b859dcdf2fb729b458558a41) , [fplThreadPriority_Low](#gga60afb1c87d3ea788b4b7d000155a9ce6a065e0d43577a4b7cfa12348df6ac2a38) , [fplThreadPriority_Normal](#gga60afb1c87d3ea788b4b7d000155a9ce6a43322d7549f360f4a0e8a02ddeda1f01) , <br> [fplThreadPriority_High](#gga60afb1c87d3ea788b4b7d000155a9ce6a320362711f676bf8cbcdc50b2d5ca19b) , [fplThreadPriority_RealTime](#gga60afb1c87d3ea788b4b7d000155a9ce6a51015f0227b3b801debd8a00d04a2be9) , [fplThreadPriority_Lowest](#gga60afb1c87d3ea788b4b7d000155a9ce6a1cbee34af25c869ab65c533c8530f094) , [fplThreadPriority_Highest](#gga60afb1c87d3ea788b4b7d000155a9ce6a7098e487ded20352754ca7970807db3b) , <br> [fplThreadPriority_First](#gga60afb1c87d3ea788b4b7d000155a9ce6a156f19d4dd786dacc9543ed218b373e8) , [fplThreadPriority_Last](#gga60afb1c87d3ea788b4b7d000155a9ce6ad5065e96db67f02fbe5c9169b2c1f262) <br> }<br>Defines all possible thread priorities. [More...](#ga60afb1c87d3ea788b4b7d000155a9ce6) |
| enum | [fplThreadStates](#ga60081336f31437313a841e4f75f3fea8) { [fplThreadState_Stopped](#gga60081336f31437313a841e4f75f3fea8a9632a623ffd80d45cfb0085e4af12aa6) , [fplThreadState_Starting](#gga60081336f31437313a841e4f75f3fea8a06700d980f21a71f4a158a7596e40b36) , [fplThreadState_Running](#gga60081336f31437313a841e4f75f3fea8aac5a9dff62688b384f9e6cf0b8706268) , [fplThreadState_Stopping](#gga60081336f31437313a841e4f75f3fea8a5a0ed48a81cc288ffe3ed47792d93492) }<br>An enumeration of thread states. [More...](#ga60081336f31437313a841e4f75f3fea8) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplConditionBroadcast](#ga02bff10eb2fc71290080a300b04d18b1) ([fplConditionVariable](fplConditionVariable-Struct-Reference) \*condition)<br>Wakes up all threads that wait on the given condition. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplConditionDestroy](#gaa0909061de0d8f63d7693eede92b6f4e) ([fplConditionVariable](fplConditionVariable-Struct-Reference) \*condition)<br>Releases the given condition and clears the structure to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplConditionInit](#gae8f1020ef0baa0c961ddb43d31b72354) ([fplConditionVariable](fplConditionVariable-Struct-Reference) \*condition)<br>Initializes the given condition. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplConditionSignal](#ga9711f7152961db0dbea1f29a9015dd82) ([fplConditionVariable](fplConditionVariable-Struct-Reference) \*condition)<br>Wakes up one thread that waits on the given condition. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplConditionWait](#ga1df7167393c7c3c1f5dcdfcd8257b52a) ([fplConditionVariable](fplConditionVariable-Struct-Reference) \*condition, [fplMutexHandle](fplMutexHandle-Struct-Reference) \*mutex, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Sleeps on the given condition and releases the mutex when done. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetAvailableThreadCount](#gacb31d8949e95f908ab3585d8392b231f) (void)<br>Gets the number of available threads. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplGetCurrentThreadId](#gadb509491e64382f8b98af1fcdd0eb3c8) (void)<br>Gets the thread id for the current thread. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const [fplThreadHandle](fplThreadHandle-Struct-Reference) \* | [fplGetMainThread](#gadaec227db7f944db4a98d050d526c9c4) (void)<br>Gets the thread handle for the main thread. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6) | [fplGetThreadPriority](#ga4c882783f1f8bf06faf75fd93ce6026e) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*thread)<br>Retrieves the current thread priority from the OS for the given thread handle. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplThreadState](#ga037f3ad678a072746a681e9775340b5e) | [fplGetThreadState](#ga589fe9d1e9a3987ec31ba824705cf8ab) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*thread)<br>Gets the current thread state for the given thread. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetTotalThreadCount](#ga67d2bc4aa01c321af800b3ecae60e699) (void)<br>Gets the total number of thread slots currently managed by the library. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetUsedThreadCount](#gabc4633b07dc579f78dae2a2afb977835) (void)<br>Gets the number of used/active threads. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplMutexDestroy](#gaa2152a35e53a025956eee1dd78b45834) ([fplMutexHandle](fplMutexHandle-Struct-Reference) \*mutex)<br>Releases the given mutex and clears the structure to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplMutexInit](#ga0be67159864673302b9f25f187785338) ([fplMutexHandle](fplMutexHandle-Struct-Reference) \*mutex)<br>Initializes the given mutex. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplMutexLock](#gac46a9e5c488936aabc7d4e2d255bbb4a) ([fplMutexHandle](fplMutexHandle-Struct-Reference) \*mutex)<br>Locks the given mutex and blocks any other threads. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplMutexTryLock](#gae37b8e59b4a75d935f3e8cda9b3ae784) ([fplMutexHandle](fplMutexHandle-Struct-Reference) \*mutex)<br>Tries to lock the given mutex without blocking other threads. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplMutexUnlock](#ga233e3fa24d5e714d0e39d34ccb9621a3) ([fplMutexHandle](fplMutexHandle-Struct-Reference) \*mutex)<br>Unlocks the given mutex. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSemaphoreDestroy](#ga0b0bea4ed2d5efb21b93842694bb6354) ([fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) \*semaphore)<br>Releases the internal semaphore resources. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSemaphoreInit](#gab4eea12176531f5a55469dfaa7251b73) ([fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) \*semaphore, const uint32_t initialValue)<br>Initializes the semaphore with the given initial value. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSemaphoreRelease](#ga47afa7542763b6d7432f4cb14e5a877d) ([fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) \*semaphore)<br>Increments the semaphore value by one. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSemaphoreTryWait](#gabdf5b9f17d6fbb29a138d6761e3dab12) ([fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) \*semaphore)<br>Tries to wait for the semaphore until it gets signaled or returns immediately. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplSemaphoreValue](#gaaf228b238495039ba6d9871ac29aa861) ([fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) \*semaphore)<br>Gets the current semaphore value. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSemaphoreWait](#ga7193d24ad5f5973532514b20218ae4b3) ([fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) \*semaphore, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits for the semaphore until it gets signaled or the timeout has been reached. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSetThreadPriority](#ga51c7fdbcc2c6dc2be0f356a1a85902d6) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*thread, const [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6) newPriority)<br>Changes the thread priority to the given one, for the given thread handle. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSignalDestroy](#gad2c376a5973c31f51f7d079850dd349d) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*signal)<br>Releases the given signal and clears the structure to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSignalInit](#ga1d36c69ab1be3f1c48fedf42165e7e39) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*signal, const [fplSignalValue](#ga158b7a27a364ecfb865eb4bdaef92a61) initialValue)<br>Initializes the given signal. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSignalReset](#gad70e591d7158acda48efcf45cd70f109) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*signal)<br>Resets the signal. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSignalSet](#ga3bc44f4f9fb1aa352d529d9e1473bc89) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*signal)<br>Sets the signal, which releases one waiting thread. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSignalWaitForAll](#ga7dd57f2fc70e48202ff4a90f289dc4ad) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*\*signals, const size_t count, const size_t stride, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits until all the given signals are set. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSignalWaitForAny](#ga0d96703a49294d244e0949c9b0dc61b3) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*\*signals, const size_t count, const size_t stride, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits until any of the given signals is set or the timeout has been reached. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSignalWaitForOne](#gabf5bddfb4718a0debda2e00b43e85341) ([fplSignalHandle](fplSignalHandle-Struct-Reference) \*signal, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits until the given signal is set. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplThreadHandle](fplThreadHandle-Struct-Reference) \* | [fplThreadCreate](#ga983dbbdf5c5fa3a731402d7b7573690d) ([fpl_run_thread_callback](#gaa54962df65b03ccfcc0b243787136068) \*runFunc, void \*data)<br>Creates and starts a thread and returns the handle to it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplThreadHandle](fplThreadHandle-Struct-Reference) \* | [fplThreadCreateWithParameters](#ga02f4f0c966644f8fc5d503b8ad7e6421) ([fplThreadParameters](fplThreadParameters-Struct-Reference) \*parameters)<br>Creates and starts a thread from the specified parameters and returns the handle to it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplThreadSleep](#ga1746ea04c368567e99f16eb9e2f5a158) (const uint32_t milliseconds)<br>Lets the current thread sleep for the given amount of milliseconds. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplThreadTerminate](#gadd3b9420922287e4381497232ab92116) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*thread)<br>Forces the given thread to stop and release all underlying resources. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplThreadWaitForAll](#ga98b948cb3c83fdd50a89b76634bba3c1) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*\*threads, const size_t count, const size_t stride, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits until all given threads are done running or the given timeout has been reached. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplThreadWaitForAny](#gacaa233851d304060a9b55fbfa2c35337) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*\*threads, const size_t count, const size_t stride, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits until one of the given threads is done running or the given timeout has been reached. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplThreadWaitForOne](#gab6a4d587ebd24f65ef57f21791c4705d) ([fplThreadHandle](fplThreadHandle-Struct-Reference) \*thread, const [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) timeout)<br>Waits until the given thread is done running or the given timeout has been reached. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplThreadYield](#gad6c7dffe3ca34015bb9133c2c440e76d) (void)<br>Lets the current thread yield execution to another thread that is ready to run on this core. |

<a name="details"></a>
## Detailed Description

This category contains functions/types for dealing with concurrent programming, such as threads, mutexes, conditions, etc.

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="gaa54962df65b03ccfcc0b243787136068"></a>
## fpl_run_thread_callback

```c
typedef void fpl_run_thread_callback(const fplThreadHandle *thread, void *data)
```

A function definition for a callback to execute user code inside another thread.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | thread | Reference to the thread handle [fplThreadHandle](fplThreadHandle-Struct-Reference). |
| \[in\] | data | Reference to the user data pointer. |

Definition at line [8488](final-platform-layer-h#l08488) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga037f3ad678a072746a681e9775340b5e"></a>
## fplThreadState

```c
typedef uint32_t fplThreadState
```

A type definition that maps [fplThreadStates](#ga60081336f31437313a841e4f75f3fea8) into a 32-bit integer for atomic storage.

Definition at line [8448](final-platform-layer-h#l08448) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga158b7a27a364ecfb865eb4bdaef92a61"></a>
## fplSignalValue

```c
enum fplSignalValue
```

An enumeration of signal values.

| Name | Description |
|---|---|
| <a name="gga158b7a27a364ecfb865eb4bdaef92a61a910c1187ccf618343f3dc4fc280e5c32"></a>fplSignalValue_Unset | Value is unset. |
| <a name="gga158b7a27a364ecfb865eb4bdaef92a61afa3e5c27f9c4c6748a224923559b2519"></a>fplSignalValue_Set | Value is set. |

Definition at line [8653](final-platform-layer-h#l08653) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga60afb1c87d3ea788b4b7d000155a9ce6"></a>
## fplThreadPriority

```c
enum fplThreadPriority
```

Defines all possible thread priorities.

| Name | Description |
|---|---|
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6ac55d532b8ec133511a32a81119a451be"></a>fplThreadPriority_Unknown | Unknown priority. |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a191341a7b859dcdf2fb729b458558a41"></a>fplThreadPriority_Idle | Idle priority (Only when nothing is going on). |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a065e0d43577a4b7cfa12348df6ac2a38"></a>fplThreadPriority_Low | Low priority. |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a43322d7549f360f4a0e8a02ddeda1f01"></a>fplThreadPriority_Normal | Normal priority. |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a320362711f676bf8cbcdc50b2d5ca19b"></a>fplThreadPriority_High | High priority. |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a51015f0227b3b801debd8a00d04a2be9"></a>fplThreadPriority_RealTime | Realtime priority (Time critical). |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a1cbee34af25c869ab65c533c8530f094"></a>fplThreadPriority_Lowest | Lowest [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6). |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a7098e487ded20352754ca7970807db3b"></a>fplThreadPriority_Highest | Highest [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6). |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6a156f19d4dd786dacc9543ed218b373e8"></a>fplThreadPriority_First | First [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6). |
| <a name="gga60afb1c87d3ea788b4b7d000155a9ce6ad5065e96db67f02fbe5c9169b2c1f262"></a>fplThreadPriority_Last | Last [fplThreadPriority](#ga60afb1c87d3ea788b4b7d000155a9ce6). |

Definition at line [8454](final-platform-layer-h#l08454) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga60081336f31437313a841e4f75f3fea8"></a>
## fplThreadStates

```c
enum fplThreadStates
```

An enumeration of thread states.

| Name | Description |
|---|---|
| <a name="gga60081336f31437313a841e4f75f3fea8a9632a623ffd80d45cfb0085e4af12aa6"></a>fplThreadState_Stopped | Thread is stopped. |
| <a name="gga60081336f31437313a841e4f75f3fea8a06700d980f21a71f4a158a7596e40b36"></a>fplThreadState_Starting | Thread is being started. |
| <a name="gga60081336f31437313a841e4f75f3fea8aac5a9dff62688b384f9e6cf0b8706268"></a>fplThreadState_Running | Thread is still running. |
| <a name="gga60081336f31437313a841e4f75f3fea8a5a0ed48a81cc288ffe3ed47792d93492"></a>fplThreadState_Stopping | Thread is being stopped. |

Definition at line [8433](final-platform-layer-h#l08433) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga02bff10eb2fc71290080a300b04d18b1"></a>
## fplConditionBroadcast()

```c
fpl_platform_api bool fplConditionBroadcast ( fplConditionVariable * condition)
```

Wakes up all threads that wait on the given condition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | condition | Reference to the condition variable structure [fplConditionVariable](fplConditionVariable-Struct-Reference). |

> **Returns:** Returns true when the function succeeds, false otherwise.

> **See also:** [Send a Condition-Variable Broadcast to all waiting Threads](Condition-Variables#category_threading_conditions_broadcast)

<a name="gaa0909061de0d8f63d7693eede92b6f4e"></a>
## fplConditionDestroy()

```c
fpl_platform_api void fplConditionDestroy ( fplConditionVariable * condition)
```

Releases the given condition and clears the structure to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | condition | Reference to the condition variable structure [fplConditionVariable](fplConditionVariable-Struct-Reference). |

> **See also:** [Initialize a Condition-Variable](Condition-Variables#category_threading_conditions_init)

<a name="gae8f1020ef0baa0c961ddb43d31b72354"></a>
## fplConditionInit()

```c
fpl_platform_api bool fplConditionInit ( fplConditionVariable * condition)
```

Initializes the given condition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | condition | Reference to the condition variable structure [fplConditionVariable](fplConditionVariable-Struct-Reference). |

> **Returns:** Returns true when initialization was successful, false otherwise.

> **Note:** Use
> 
> [fplConditionDestroy()](#gaa0909061de0d8f63d7693eede92b6f4e)
> when you are done with this Condition Variable to release its resources.

> **See also:** [Initialize a Condition-Variable](Condition-Variables#category_threading_conditions_init)

<a name="ga9711f7152961db0dbea1f29a9015dd82"></a>
## fplConditionSignal()

```c
fpl_platform_api bool fplConditionSignal ( fplConditionVariable * condition)
```

Wakes up one thread that waits on the given condition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | condition | Reference to the condition variable structure [fplConditionVariable](fplConditionVariable-Struct-Reference). |

> **Returns:** Returns true when the function succeeds, false otherwise.

> **See also:** [Send a Signal to a Condition-Variable to one waiting Thread](Condition-Variables#category_threading_conditions_signal)

<a name="ga1df7167393c7c3c1f5dcdfcd8257b52a"></a>
## fplConditionWait()

```c
fpl_platform_api bool fplConditionWait ( fplConditionVariable * condition, fplMutexHandle * mutex, const fplTimeoutValue timeout )
```

Sleeps on the given condition and releases the mutex when done.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | condition | Reference to the condition variable structure. |
| \[in,out\] | mutex | Reference to the mutex handle structure [fplConditionVariable](fplConditionVariable-Struct-Reference). |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when the function succeeds, false otherwise.

> **See also:** [Waiting on a Condition-Variable](Condition-Variables#category_threading_conditions_wait_single)

<a name="gacb31d8949e95f908ab3585d8392b231f"></a>
## fplGetAvailableThreadCount()

```c
fpl_common_api size_t fplGetAvailableThreadCount ( void )
```

Gets the number of available threads.

> **Returns:** Returns the number of available threads.

> **Note:** With dynamic thread storage this only reflects free slots in already-allocated buckets, more can always be created.

<a name="gadb509491e64382f8b98af1fcdd0eb3c8"></a>
## fplGetCurrentThreadId()

```c
fpl_platform_api uint64_t fplGetCurrentThreadId ( void )
```

Gets the thread id for the current thread.

> **Returns:** Returns the thread id for the current thread.

<a name="gadaec227db7f944db4a98d050d526c9c4"></a>
## fplGetMainThread()

```c
fpl_common_api const fplThreadHandle * fplGetMainThread ( void )
```

Gets the thread handle for the main thread.

> **Returns:** Returns the immutable pointer to the thread handle.

<a name="ga4c882783f1f8bf06faf75fd93ce6026e"></a>
## fplGetThreadPriority()

```c
fpl_platform_api fplThreadPriority fplGetThreadPriority ( fplThreadHandle * thread)
```

Retrieves the current thread priority from the OS for the given thread handle.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | thread | Reference to the thread handle structure. |

> **Returns:** Returns the current thread priority.

<a name="ga589fe9d1e9a3987ec31ba824705cf8ab"></a>
## fplGetThreadState()

```c
fpl_common_api fplThreadState fplGetThreadState ( fplThreadHandle * thread)
```

Gets the current thread state for the given thread.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | thread | Reference to the thread handle. |

> **Returns:** Returns the current thread state for the given thread.

> **See also:** [Query the Thread State](Threads#section_category_threading_threads_states)

<a name="ga67d2bc4aa01c321af800b3ecae60e699"></a>
## fplGetTotalThreadCount()

```c
fpl_common_api size_t fplGetTotalThreadCount ( void )
```

Gets the total number of thread slots currently managed by the library.

> **Returns:** Returns the number of thread slots allocated across all internal buckets.

> **Note:** This grows on demand as threads are created and is not a hard limit.

<a name="gabc4633b07dc579f78dae2a2afb977835"></a>
## fplGetUsedThreadCount()

```c
fpl_common_api size_t fplGetUsedThreadCount ( void )
```

Gets the number of used/active threads.

> **Returns:** Returns the number of used/active threads.

<a name="gaa2152a35e53a025956eee1dd78b45834"></a>
## fplMutexDestroy()

```c
fpl_platform_api void fplMutexDestroy ( fplMutexHandle * mutex)
```

Releases the given mutex and clears the structure to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mutex | Reference to the mutex handle structure [fplMutexHandle](fplMutexHandle-Struct-Reference). |

> **See also:** [Initialize a Mutex](Mutexes#section_category_threading_mutexes_init)

<a name="ga0be67159864673302b9f25f187785338"></a>
## fplMutexInit()

```c
fpl_platform_api bool fplMutexInit ( fplMutexHandle * mutex)
```

Initializes the given mutex.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mutex | Reference to the mutex handle structure [fplMutexHandle](fplMutexHandle-Struct-Reference). |

> **Returns:** Returns true when the mutex was initialized, false otherwise.

> **Note:** Use
> 
> [fplMutexDestroy()](#gaa2152a35e53a025956eee1dd78b45834)
> when you are done with this mutex.

> **See also:** [Initialize a Mutex](Mutexes#section_category_threading_mutexes_init)

<a name="gac46a9e5c488936aabc7d4e2d255bbb4a"></a>
## fplMutexLock()

```c
fpl_platform_api bool fplMutexLock ( fplMutexHandle * mutex)
```

Locks the given mutex and blocks any other threads.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mutex | Reference to the mutex handle structure [fplMutexHandle](fplMutexHandle-Struct-Reference). |

> **Returns:** Returns true when the mutex was locked, false otherwise.

> **See also:** [Locking a Mutex](Mutexes#subsection_category_threading_mutexes_locking_lock)

<a name="gae37b8e59b4a75d935f3e8cda9b3ae784"></a>
## fplMutexTryLock()

```c
fpl_platform_api bool fplMutexTryLock ( fplMutexHandle * mutex)
```

Tries to lock the given mutex without blocking other threads.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mutex | Reference to the mutex handle structure [fplMutexHandle](fplMutexHandle-Struct-Reference). |

> **Returns:** Returns true when the mutex was locked, false otherwise.

> **See also:** [Trying to lock a Mutex](Mutexes#subsection_category_threading_mutexes_locking_probe)

<a name="ga233e3fa24d5e714d0e39d34ccb9621a3"></a>
## fplMutexUnlock()

```c
fpl_platform_api bool fplMutexUnlock ( fplMutexHandle * mutex)
```

Unlocks the given mutex.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mutex | Reference to the mutex handle structure [fplMutexHandle](fplMutexHandle-Struct-Reference). |

> **Returns:** Returns true when the mutex was unlocked, false otherwise.

> **See also:** [Unlocking a Mutex](Mutexes#subsection_category_threading_mutexes_locking_unlock)

<a name="ga0b0bea4ed2d5efb21b93842694bb6354"></a>
## fplSemaphoreDestroy()

```c
fpl_platform_api void fplSemaphoreDestroy ( fplSemaphoreHandle * semaphore)
```

Releases the internal semaphore resources.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | semaphore | Reference to the semaphore handle structure [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference). |

> **Warning:** Do not call this when a thread is still waiting on this semaphore.

> **See also:** [Initialize a Semaphore](Semaphores#category_threading_semaphores_init)

<a name="gab4eea12176531f5a55469dfaa7251b73"></a>
## fplSemaphoreInit()

```c
fpl_platform_api bool fplSemaphoreInit ( fplSemaphoreHandle * semaphore, const uint32_t initialValue )
```

Initializes the semaphore with the given initial value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | semaphore | Reference to the semaphore handle structure [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference). |
| \[in\] | initialValue | The initial value. |

> **Returns:** Returns true when the semaphore was initialized, false otherwise.

> **See also:** [Initialize a Semaphore](Semaphores#category_threading_semaphores_init)

<a name="ga47afa7542763b6d7432f4cb14e5a877d"></a>
## fplSemaphoreRelease()

```c
fpl_platform_api bool fplSemaphoreRelease ( fplSemaphoreHandle * semaphore)
```

Increments the semaphore value by one.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | semaphore | Reference to the semaphore handle structure [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference). |

> **Returns:** Returns true when the semaphore was incremented, false otherwise.

> **See also:** [Releasing the Semaphore](Semaphores#category_threading_semaphores_post)

<a name="gabdf5b9f17d6fbb29a138d6761e3dab12"></a>
## fplSemaphoreTryWait()

```c
fpl_platform_api bool fplSemaphoreTryWait ( fplSemaphoreHandle * semaphore)
```

Tries to wait for the semaphore until it gets signaled or returns immediately.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | semaphore | Reference to the semaphore handle structure [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference). |

> **Returns:** Returns true when the semaphore got signaled, false otherwise.

> **Note:** When a semaphore gets signaled, the semaphore value is decreased by one.

> **See also:** [Trying to wait on a Semaphore](Semaphores#subsection_category_threading_semaphores_trywait)

<a name="gaaf228b238495039ba6d9871ac29aa861"></a>
## fplSemaphoreValue()

```c
fpl_platform_api int32_t fplSemaphoreValue ( fplSemaphoreHandle * semaphore)
```

Gets the current semaphore value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | semaphore | Reference to the semaphore handle structure [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference). |

> **Returns:** Returns the current semaphore value.

> **See also:** [Reading the Value from the Semaphore](Semaphores#category_threading_semaphores_getvalue)

<a name="ga7193d24ad5f5973532514b20218ae4b3"></a>
## fplSemaphoreWait()

```c
fpl_platform_api bool fplSemaphoreWait ( fplSemaphoreHandle * semaphore, const fplTimeoutValue timeout )
```

Waits for the semaphore until it gets signaled or the timeout has been reached.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | semaphore | Reference to the semaphore handle structure [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference). |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when the semaphore got signaled, false otherwise.

> **Note:** When a semaphore gets signaled, the semaphore value is decreased by one.

> **See also:** [Waiting/Locking a Semaphore](Semaphores#category_threading_semaphores_wait)

<a name="ga51c7fdbcc2c6dc2be0f356a1a85902d6"></a>
## fplSetThreadPriority()

```c
fpl_platform_api bool fplSetThreadPriority ( fplThreadHandle * thread, const fplThreadPriority newPriority )
```

Changes the thread priority to the given one, for the given thread handle.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | thread | Reference to the thread handle structure. |
| \[in\] | newPriority | The new thread priority for the given thread. |

> **Returns:** Returns true when the priority was changed, false otherwise.

<a name="gad2c376a5973c31f51f7d079850dd349d"></a>
## fplSignalDestroy()

```c
fpl_platform_api void fplSignalDestroy ( fplSignalHandle * signal)
```

Releases the given signal and clears the structure to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signal | Reference to the signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |

> **See also:** [Initialize a Signal](Signals#section_category_threading_signals_init)

<a name="ga1d36c69ab1be3f1c48fedf42165e7e39"></a>
## fplSignalInit()

```c
fpl_platform_api bool fplSignalInit ( fplSignalHandle * signal, const fplSignalValue initialValue )
```

Initializes the given signal.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signal | Reference to the signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |
| \[in\] | initialValue | The initial value the signal is set to. |

> **Returns:** Returns true when initialization was successful, false otherwise.

> **Note:** Use
> 
> [fplSignalDestroy()](#gad2c376a5973c31f51f7d079850dd349d)
> when you are done with this Signal to release it.

> **See also:** [Initialize a Signal](Signals#section_category_threading_signals_init)

<a name="gad70e591d7158acda48efcf45cd70f109"></a>
## fplSignalReset()

```c
fpl_platform_api bool fplSignalReset ( fplSignalHandle * signal)
```

Resets the signal.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signal | Reference to the signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |

> **Returns:** Returns true when the signal was reset, false otherwise.

> **See also:** [Resetting a Signal](Signals#section_category_threading_signals_reset)

<a name="ga3bc44f4f9fb1aa352d529d9e1473bc89"></a>
## fplSignalSet()

```c
fpl_platform_api bool fplSignalSet ( fplSignalHandle * signal)
```

Sets the signal, which releases one waiting thread.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signal | Reference to the signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |

> **Returns:** Returns true when the signal was set, false otherwise.

> **Note:** Setting a signal that is set already changes nothing, it still releases only one wait.

> **See also:** [Setting a Signal](Signals#section_category_threading_signals_set)

<a name="ga7dd57f2fc70e48202ff4a90f289dc4ad"></a>
## fplSignalWaitForAll()

```c
fpl_platform_api bool fplSignalWaitForAll ( fplSignalHandle ** signals, const size_t count, const size_t stride, const fplTimeoutValue timeout )
```

Waits until all the given signals are set.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signals | Reference to the first signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |
| \[in\] | count | The number of signals, at least one and at most FPL_MAX_SIGNAL_WAIT_COUNT (64 on Windows). |
| \[in\] | stride | The size in bytes to the next signal handle. When this is set to zero, the array default is used. |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when all signals were set, false when the timeout has been reached or on an error.

> **Note:** The signals are reset only when all of them are set, a signal must not appear twice.

> **See also:** [Wait for all Signals to be set](Signals#subsection_category_threading_signals_wait_all)

<a name="ga0d96703a49294d244e0949c9b0dc61b3"></a>
## fplSignalWaitForAny()

```c
fpl_platform_api bool fplSignalWaitForAny ( fplSignalHandle ** signals, const size_t count, const size_t stride, const fplTimeoutValue timeout )
```

Waits until any of the given signals is set or the timeout has been reached.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signals | Reference to the first signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |
| \[in\] | count | The number of signals, at least one and at most FPL_MAX_SIGNAL_WAIT_COUNT (64 on Windows). |
| \[in\] | stride | The size in bytes to the next signal handle. When this is set to zero, the array default is used. |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when one of the signals was set, false when the timeout has been reached or on an error.

> **Note:** Only the set signal with the lowest index is reset, a signal must not appear twice.

> **See also:** [Wait for any Signal to be set](Signals#subsection_category_threading_signals_wait_any)

<a name="gabf5bddfb4718a0debda2e00b43e85341"></a>
## fplSignalWaitForOne()

```c
fpl_platform_api bool fplSignalWaitForOne ( fplSignalHandle * signal, const fplTimeoutValue timeout )
```

Waits until the given signal is set.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | signal | Reference to the signal handle structure [fplSignalHandle](fplSignalHandle-Struct-Reference). |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when the signal was set, false when the timeout has been reached or on an error.

> **Note:** The wait resets the signal, so one
> 
> [fplSignalSet()](#ga3bc44f4f9fb1aa352d529d9e1473bc89)
> releases one waiting thread.

> **See also:** [Wait for a single Signal to be set](Signals#subsection_category_threading_signals_wait_single)

<a name="ga983dbbdf5c5fa3a731402d7b7573690d"></a>
## fplThreadCreate()

```c
fpl_platform_api fplThreadHandle * fplThreadCreate ( fpl_run_thread_callback * runFunc, void * data )
```

Creates and starts a thread and returns the handle to it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | runFunc | Reference to the run thread callback [fpl_run_thread_callback](#gaa54962df65b03ccfcc0b243787136068). |
| \[in\] | data | Reference to the user data pointer passed to the execution function callback. |

> **Returns:** Returns a pointer to the thread handle structure or null when the limit of active threads has been reached.

> **Warning:** Do not free this thread context directly!

> **Note:** The resources are automatically cleaned up when the thread terminates.

> **See also:** [Creating a Thread](Threads#section_category_threading_threads_create)

<a name="ga02f4f0c966644f8fc5d503b8ad7e6421"></a>
## fplThreadCreateWithParameters()

```c
fpl_platform_api fplThreadHandle * fplThreadCreateWithParameters ( fplThreadParameters * parameters)
```

Creates and starts a thread from the specified parameters and returns the handle to it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | parameters | Reference to the thread parameters [fplThreadParameters](fplThreadParameters-Struct-Reference). |

> **Returns:** Returns a pointer to the thread handle structure or null when the limit of active threads has been reached.

> **Warning:** Do not free this thread context directly!

> **Note:** The resources are automatically cleaned up when the thread terminates.

<a name="ga1746ea04c368567e99f16eb9e2f5a158"></a>
## fplThreadSleep()

```c
fpl_platform_api void fplThreadSleep ( const uint32_t milliseconds)
```

Lets the current thread sleep for the given amount of milliseconds.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | milliseconds | Number of milliseconds to sleep. |

> **Note:** There is no guarantee that the OS sleeps for the exact amount of milliseconds! This can vary based on the OS scheduler's granularity.

<a name="gadd3b9420922287e4381497232ab92116"></a>
## fplThreadTerminate()

```c
fpl_platform_api bool fplThreadTerminate ( fplThreadHandle * thread)
```

Forces the given thread to stop and release all underlying resources.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | thread | Reference to the thread handle structure. |

> **Returns:** Returns true when the thread was terminated, false otherwise.

> **Warning:** Do not free the given thread context manually!

> **Note:** This thread context may get re-used for another thread in the future.

> **See also:** [Terminate a thread](Threads#section_category_threading_threads_terminate)

<a name="ga98b948cb3c83fdd50a89b76634bba3c1"></a>
## fplThreadWaitForAll()

```c
fpl_platform_api bool fplThreadWaitForAll ( fplThreadHandle ** threads, const size_t count, const size_t stride, const fplTimeoutValue timeout )
```

Waits until all given threads are done running or the given timeout has been reached.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | threads | Reference to the first thread handle pointer. |
| \[in\] | count | The number of threads. |
| \[in\] | stride | The size in bytes to the next thread handle. When this is set to zero, the array default is used. |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when all threads complete or when the timeout has been reached, false otherwise.

> **See also:** [Wait for all Threads to Exit](Threads#subsection_category_threading_threads_wait_all)

<a name="gacaa233851d304060a9b55fbfa2c35337"></a>
## fplThreadWaitForAny()

```c
fpl_platform_api bool fplThreadWaitForAny ( fplThreadHandle ** threads, const size_t count, const size_t stride, const fplTimeoutValue timeout )
```

Waits until one of the given threads is done running or the given timeout has been reached.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | threads | Reference to the first thread handle [fplThreadHandle](fplThreadHandle-Struct-Reference). |
| \[in\] | count | The number of threads. |
| \[in\] | stride | The size in bytes to the next thread handle. When this is set to zero, the size of the thread handle is used. |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when one thread completes or when the timeout has been reached, false otherwise.

> **See also:** [Wait for any Thread to Exit](Threads#subsection_category_threading_threads_wait_any)

<a name="gab6a4d587ebd24f65ef57f21791c4705d"></a>
## fplThreadWaitForOne()

```c
fpl_platform_api bool fplThreadWaitForOne ( fplThreadHandle * thread, const fplTimeoutValue timeout )
```

Waits until the given thread is done running or the given timeout has been reached.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | thread | Reference to the thread handle structure. |
| \[in\] | timeout | The number of milliseconds to wait. When this is set to [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90), it will wait indefinitely. |

> **Returns:** Returns true when the thread completes or when the timeout has been reached, false otherwise.

> **See also:** [Wait for a single Thread to Exit](Threads#subsection_category_threading_threads_wait_single)

<a name="gad6c7dffe3ca34015bb9133c2c440e76d"></a>
## fplThreadYield()

```c
fpl_platform_api bool fplThreadYield ( void )
```

Lets the current thread yield execution to another thread that is ready to run on this core.

> **Returns:** Returns true when the function succeeds, false otherwise.
