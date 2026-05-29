### Table of Contents

- [Overview](#section_category_threading_semaphores_overview)
- [Initialize a Semaphore](#category_threading_semaphores_init)
- [Waiting/Locking a Semaphore](#category_threading_semaphores_wait)
- [Waiting on multiple Semaphores?](#category_threading_semaphores_wait_multiple)
- [Trying to wait on a Semaphore](#subsection_category_threading_semaphores_trywait)
- [Releasing the Semaphore](#category_threading_semaphores_post)
- [Reading the Value from the Semaphore](#category_threading_semaphores_getvalue)

# <a name="section_category_threading_semaphores_overview"></a> Overview

This section explains how to create and manage semaphores.

Semaphores are similar to [Mutexes](Mutexes) but have one major difference: Any Thread can release it!

It internally uses an atomic counter which gets incremented and decremented.

See [Synchronization methods](Synchronization-methods) for a comparison with the other synchronization primitives.

# <a name="category_threading_semaphores_init"></a> Initialize a Semaphore

Call [fplSemaphoreInit()](Threading-and-synchronizations-routines#gab4eea12176531f5a55469dfaa7251b73) to initialize a Semaphore with a [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) as an argument. Also, you need to specify the initial value for the Semaphore to start with.

Call [fplSemaphoreDestroy()](Threading-and-synchronizations-routines#ga0b0bea4ed2d5efb21b93842694bb6354) when you are done with that Semaphore to let it release its internal resources.

```c
 semaphore;
if (!(&semaphore, 1)) {
    // Error: Semaphore failed to initialize -> This will most likely never happen
}

// ... Semaphore is not required anymore and no threads are waiting on it
(&semaphore);
```

# <a name="category_threading_semaphores_wait"></a> Waiting/Locking a Semaphore

Call [fplSemaphoreWait()](Threading-and-synchronizations-routines#ga7193d24ad5f5973532514b20218ae4b3) to let a Thread wait and decrement the Semaphores value with a [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) as an argument.

If the Semaphores value is greater than zero, then the decrement will happen and the function returns immediately.

If the Semaphores value is zero then the Thread will wait until it is possible to decrement the value.

Also, you need to specify the number of milliseconds you want the thread to wait. If FPL_TIMEOUT_INFINITE is passed, it will wait forever.

```c
// Wait until the Semaphores value is > 0
(&semaphore, );

// ... or

// Wait at max for 5 seconds to the Semaphores value to be > 0
(&semaphore, 5000);
```

# <a name="category_threading_semaphores_wait_multiple"></a> Waiting on multiple Semaphores?

A thread can only wait on one single Semaphore at a time - if you need to wait on multiple Semaphores, you should consider using [Signals](Signals) .

# <a name="subsection_category_threading_semaphores_trywait"></a> Trying to wait on a Semaphore

[fplSemaphoreTryWait()](Threading-and-synchronizations-routines#gabdf5b9f17d6fbb29a138d6761e3dab12) is the same as [fplSemaphoreWait()](Threading-and-synchronizations-routines#ga7193d24ad5f5973532514b20218ae4b3) , except that if the decrement cannot be performed immediately, the current thread will not be *blocked*.

# <a name="category_threading_semaphores_post"></a> Releasing the Semaphore

Call [fplSemaphoreRelease()](Threading-and-synchronizations-routines#ga47afa7542763b6d7432f4cb14e5a877d) with the [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) in question, to release a Semaphore and signal all waiting Threads.

```c
// Release a Semaphore and signal all waiting Threads
(&semaphore);
```

# <a name="category_threading_semaphores_getvalue"></a> Reading the Value from the Semaphore

Call [fplSemaphoreValue()](Threading-and-synchronizations-routines#gaaf228b238495039ba6d9871ac29aa861) to get the current value from the Semaphore.

```c
int32_t currentValue = (&semaphore);

// ... do something with the value here
```
