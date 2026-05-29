### Table of Contents

- [Overview](#section_category_threading_conditions_overview)
- [Initialize a Condition-Variable](#category_threading_conditions_init)
- [Waiting on a Condition-Variable](#category_threading_conditions_wait_single)
- [Waiting on multiple Condition-Variables?](#category_threading_conditions_wait_multiple)
- [Send a Signal to a Condition-Variable to one waiting Thread](#category_threading_conditions_signal)
- [Send a Condition-Variable Broadcast to all waiting Threads](#category_threading_conditions_broadcast)

# <a name="section_category_threading_conditions_overview"></a> Overview

This section explains how to create and handle Condition-Variables.

A Condition-Variable is a User-Level Object used to let Threads wait until a Condition-Variable is signaled or broadcasted.

Unlike [Signals](Signals), Condition-Variables requires you to use a [fplMutexHandle](fplMutexHandle-Struct-Reference) as a locking mechanism.

They cannot be shared across process boundaries but the number of Condition-Variables is only limited by the amount of memory you have.

See [Synchronization methods](Synchronization-methods) for a comparison with the other synchronization primitives.

# <a name="category_threading_conditions_init"></a> Initialize a Condition-Variable

Call [fplConditionInit()](Threading-and-synchronizations-routines#gae8f1020ef0baa0c961ddb43d31b72354) with a pointer to [fplConditionVariable](fplConditionVariable-Struct-Reference) as an argument, to initialize a Condition-Variable.

When you are done with that Condition-Variable, you need to call [fplConditionDestroy()](Threading-and-synchronizations-routines#gaa0909061de0d8f63d7693eede92b6f4e) to release its internal resources.

```c
 condition;
if (!(&condition)) {
    // Error: Condition-Variable failed to initialize -> This will most likely never happen
}

// ... Condition-Variable is not required anymore
(&condition);
```

# <a name="category_threading_conditions_wait_single"></a> Waiting on a Condition-Variable

Call [fplConditionWait()](Threading-and-synchronizations-routines#ga1df7167393c7c3c1f5dcdfcd8257b52a) with a pointer to [fplConditionVariable](fplConditionVariable-Struct-Reference) and a pointer to [fplMutexHandle](fplMutexHandle-Struct-Reference) as an argument, to let a thread wait on that Condition-Variable.

Also, you need to specify the number of milliseconds you want the Thread to wait. If **FPL_TIMEOUT_INFINITE** is passed, it will wait forever.

> **Note:** Conditions must be called inside a locked critical-section or undefined behavior may occur.

```c
(&mutex);
{
    // Wait until the Condition-Variable is signaled or broadcasted
    (&condition, &mutex, );

    // ... or

    // Wait at max for 5 seconds for a signal or broadcast on the Condition-Variable
    (&condition, &mutex, 5000);
}
(&mutex);
```

# <a name="category_threading_conditions_wait_multiple"></a> Waiting on multiple Condition-Variables?

A Thread can only wait on one single Condition-Variable at a time - if you need to wait on multiple Condition-Variables, you should consider using [Signals](Signals) .

# <a name="category_threading_conditions_signal"></a> Send a Signal to a Condition-Variable to one waiting Thread

Call [fplConditionSignal()](Threading-and-synchronizations-routines#ga9711f7152961db0dbea1f29a9015dd82) with a pointer to [fplConditionVariable](fplConditionVariable-Struct-Reference), to signal any waiting Threads.

If you want to let multiple Threads waits on the same Condition-Variable, use [fplConditionBroadcast()](Threading-and-synchronizations-routines#ga02bff10eb2fc71290080a300b04d18b1) instead.

> **Note:** Unlike Signals, Condition-Variables do not need a Mutex for signaling.

```c
// Send a Signal to the Condition-Variable to one waiting Thread
(&cond);
```

# <a name="category_threading_conditions_broadcast"></a> Send a Condition-Variable Broadcast to all waiting Threads

Call [fplConditionBroadcast()](Threading-and-synchronizations-routines#ga02bff10eb2fc71290080a300b04d18b1) with a pointer to [fplConditionVariable](fplConditionVariable-Struct-Reference), to signal all waiting Threads.

If you just need a single Thread to wait on the Condition-Variable, use [fplConditionSignal()](Threading-and-synchronizations-routines#ga9711f7152961db0dbea1f29a9015dd82) instead.

> **Note:** Unlike Signals, Condition-Variables do not need a Mutex for signaling a Condition-Variable.

```c
// Broadcast a Signal to the Condition-Variable to all waiting Threads
(&cond);
```
