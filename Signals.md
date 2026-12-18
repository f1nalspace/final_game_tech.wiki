### Table of Contents

- [Overview](#section_category_threading_signals_overview)
- [Initialize a Signal](#section_category_threading_signals_init)
- [Waiting for Signal](#section_category_threading_signals_wait)
  - [Wait for a single Signal to be set](#subsection_category_threading_signals_wait_single)
  - [Wait for any Signal to be set](#subsection_category_threading_signals_wait_any)
  - [Wait for all Signals to be set](#subsection_category_threading_signals_wait_all)
- [Setting a Signal](#section_category_threading_signals_set)
- [Resetting a Signal](#section_category_threading_signals_reset)

# <a name="section_category_threading_signals_overview"></a> Overview

This section explains how to create and manage Signals.

A Signal is a Kernel-Level object used to notify one or multiple waiting Threads.

It internally contains a Value which is either [fplSignalValue_Set](Threading-and-synchronizations-routines#gga158b7a27a364ecfb865eb4bdaef92a61afa3e5c27f9c4c6748a224923559b2519) or [fplSignalValue_Unset](Threading-and-synchronizations-routines#gga158b7a27a364ecfb865eb4bdaef92a61a910c1187ccf618343f3dc4fc280e5c32).

When the Signal is set, one Thread that waits on it wakes up, and its wait resets the Signal again.

They can be shared across process boundaries and may be used as standalone locks to shared data, but the number of Signals is limited by the OS that can be allocated at a time.

See [Synchronization methods](Synchronization-methods) for a comparison with the other synchronization primitives.

# <a name="section_category_threading_signals_init"></a> Initialize a Signal

Call [fplSignalInit()](Threading-and-synchronizations-routines#ga1d36c69ab1be3f1c48fedf42165e7e39) with a pointer to [fplSignalHandle](fplSignalHandle-Struct-Reference) as an argument, to initialize a Signal.

Also, you need to specify if the Signal starts as [fplSignalValue_Set](Threading-and-synchronizations-routines#gga158b7a27a364ecfb865eb4bdaef92a61afa3e5c27f9c4c6748a224923559b2519) or [fplSignalValue_Unset](Threading-and-synchronizations-routines#gga158b7a27a364ecfb865eb4bdaef92a61a910c1187ccf618343f3dc4fc280e5c32) as a second argument.

When you are done with that Signal, you need to call [fplSignalDestroy()](Threading-and-synchronizations-routines#gad2c376a5973c31f51f7d079850dd349d) to release its internal resources.

```c
 mutex;
// Initialize a Signal as "unset"
if (!(&mutex, )) {
    // Error: Signal failed initializing -> Too many active Signals
}

// ... Signal is not required anymore
(&mutex);
```

# <a name="section_category_threading_signals_wait"></a> Waiting for Signal

## <a name="subsection_category_threading_signals_wait_single"></a> Wait for a single Signal to be set

Call [fplSignalWaitForOne()](Threading-and-synchronizations-routines#gabf5bddfb4718a0debda2e00b43e85341) with a pointer to [fplSignalHandle](fplSignalHandle-Struct-Reference) and a [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) argument, to let the current thread wait until the Signal is set.

```c
// Wait until the Signal is set
(thread, );

// ... or

// Wait at max for 5 seconds or until the Signal is set
(thread, 5000);
```

## <a name="subsection_category_threading_signals_wait_any"></a> Wait for any Signal to be set

Call [fplSignalWaitForAny()](Threading-and-synchronizations-routines#ga0d96703a49294d244e0949c9b0dc61b3) to let the current thread wait until at least one Signal is set.

Example, default signal handle array:

```c
 **signals; // Signals array already initialized

// Wait until one of the Signal is set
(signals, numOfSignals, sizeof( *), );

// ... or

// Wait at max for 5 seconds or until one of the Signal is set
(signals, numOfSignals, sizeof( *), 5000);
```

Example, custom struct with stored signal handle:

```c
typedef struct MyCustomStruct {
    int a;
    void *ptr;
     *signal;
    short b;
} MyCustomStruct;

MyCustomStruct *customSignals; // Struct array already initialized

 *firstPointerToSignal = &customSignals[0].signal;

// Wait until one of the Signal is set
(firstPointerToSignal, numOfSignals, sizeof(MyCustomStruct), );

// ... or

// Wait at max for 5 seconds or until one of the Signal is set
(firstPointerToSignal, numOfSignals, sizeof(MyCustomStruct), 5000);
```

## <a name="subsection_category_threading_signals_wait_all"></a> Wait for all Signals to be set

Call [fplSignalWaitForAll()](Threading-and-synchronizations-routines#ga7dd57f2fc70e48202ff4a90f289dc4ad) to let the current thread wait until all Signals are set.

Example, default signal handle array:

```c
 **signals; // Signals array already initialized

// Wait until all of the Signals are set
(signals, numOfSignals, sizeof( *), );

// ... or

// Wait at max for 5 seconds or until all of the Signal are set
(signals, numOfSignals, sizeof( *), 5000);
```

Example, custom struct with stored signal handle:

```c
typedef struct MyCustomStruct {
    int a;
    void *ptr;
     *signal;
    short b;
} MyCustomStruct;

MyCustomStruct *customSignals; // Struct array already initialized

 *firstPointerToSignal = &customSignals[0].signal;

// Wait until all of the Signals are set
(firstPointerToSignal, numOfSignals, sizeof(MyCustomStruct), );

// ... or

// Wait at max for 5 seconds or until all of the Signal are set
(firstPointerToSignal, numOfSignals, sizeof(MyCustomStruct), 5000);
```

# <a name="section_category_threading_signals_set"></a> Setting a Signal

Call [fplSignalSet()](Threading-and-synchronizations-routines#ga3bc44f4f9fb1aa352d529d9e1473bc89) with a pointer to [fplSignalHandle](fplSignalHandle-Struct-Reference) as an argument, to set a Signal and wake up one waiting Thread.

> **Note:** Unlike
> 
> [fplConditionVariable](fplConditionVariable-Struct-Reference)
> , setting a Signal is not Thread-Safe so you should ensure that only one thread at a time will set it!

```c
// Use a mutex or another synchronization method to ensure that only one thread can set the Signal
(&mutex);
(signal);
(&mutex);
```

# <a name="section_category_threading_signals_reset"></a> Resetting a Signal

Call [fplSignalReset()](Threading-and-synchronizations-routines#gad70e591d7158acda48efcf45cd70f109) with a pointer to [fplSignalHandle](fplSignalHandle-Struct-Reference) as an argument, to reset a Signal.

> **Note:** Unlike
> 
> [fplConditionVariable](fplConditionVariable-Struct-Reference)
> , resetting a Signal is not Thread-Safe so you should ensure that only one thread at a time will set it!

```c
// Use a mutex or another synchronization method to ensure that only one thread can reset the Signal
(&mutex);
(signal);
(&mutex);
```
