### Table of Contents

- [Overview](#section_category_threading_mutexes_overview)
- [Initialize a Mutex](#section_category_threading_mutexes_init)
- [Locking/Unlocking a Mutex](#section_category_threading_mutexes_locking)
  - [Locking a Mutex](#subsection_category_threading_mutexes_locking_lock)
  - [Unlocking a Mutex](#subsection_category_threading_mutexes_locking_unlock)
  - [Trying to lock a Mutex](#subsection_category_threading_mutexes_locking_probe)
  - [Example](#subsection_category_threading_mutexes_locking_example)

# <a name="section_category_threading_mutexes_overview"></a> Overview

This section explains how to create and handle Mutexes.

A mutex is a Kernel-Level object used to prevent race conditions when multiple Threads access the same code section.

With a Mutex, you can ensure that only one thread at a time can access a code section.

See [Synchronization methods](Synchronization-methods) for a comparison with the other synchronization primitives.

# <a name="section_category_threading_mutexes_init"></a> Initialize a Mutex

Call [fplMutexInit()](Threading-and-synchronizations-routines#ga0be67159864673302b9f25f187785338) with a pointer to [fplMutexHandle](fplMutexHandle-Struct-Reference) argument, to initialize a Mutex.

After the initialization is done, you can start locking and unlocking it.

When you are done with the Mutex call [fplMutexDestroy()](Threading-and-synchronizations-routines#gaa2152a35e53a025956eee1dd78b45834) to release its internal resources.

```c
 mutex;
if (!(&mutex)) {
    // Error: Mutex failed initializing -> Too many active mutexes for this process or already initialized
}

// ... Mutex is not required anymore
(&mutex);
```

# <a name="section_category_threading_mutexes_locking"></a> Locking/Unlocking a Mutex

## <a name="subsection_category_threading_mutexes_locking_lock"></a> Locking a Mutex

Call [fplMutexLock()](Threading-and-synchronizations-routines#gac46a9e5c488936aabc7d4e2d255bbb4a) with a pointer to [fplMutexHandle](fplMutexHandle-Struct-Reference) as an argument, to lock a Mutex.

If this Mutex is already locked, the current thread will wait forever until it gets unlocked by the owner Thread.

If this Mutex is not locked yet, it will be locked by the calling Thread.

> **Note:** You should always unlock the
> 
> [fplMutexHandle](fplMutexHandle-Struct-Reference)
> as soon as possible - on the same call stack.

## <a name="subsection_category_threading_mutexes_locking_unlock"></a> Unlocking a Mutex

Call [fplMutexUnlock()](Threading-and-synchronizations-routines#ga233e3fa24d5e714d0e39d34ccb9621a3) with a pointer to [fplMutexHandle](fplMutexHandle-Struct-Reference) as an argument, to unlock a Mutex.

The Mutex will be unlocked only when this function is called from the owner Thread.

If this Mutex was not locked or the owner Thread does not match it will fail.

## <a name="subsection_category_threading_mutexes_locking_probe"></a> Trying to lock a Mutex

Call [fplMutexTryLock()](Threading-and-synchronizations-routines#gae37b8e59b4a75d935f3e8cda9b3ae784) with a pointer to [fplMutexHandle](fplMutexHandle-Struct-Reference) as an argument, to try to lock a Mutex.

If the Mutex is already locked, the current thread will not be blocked and the function returns false.

If this Mutex is not locked yet, it will be locked by the calling Thread.

## <a name="subsection_category_threading_mutexes_locking_example"></a> Example

```c
// Lock down the execution of a code section to one Thread at a time
(&mutex);
{
    // Do something in this critical section here
}
(&mutex);

// Locking a mutex can fail, so ensure that you check the result
if ((&mutex)) {
    // Do something in this critical section here
    (&mutex);
}

// Don't wait for the mutex to be unlocked, just try to lock it
if ((&mutex)) {
    // Do something in this critical section here
    (&mutex);
}
```

> **Note:** It is recommended to put an opening/closing brace to mark the code inside the lock as critical code.
