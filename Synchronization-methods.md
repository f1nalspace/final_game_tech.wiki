### Table of Contents

- [Why synchronization is needed](#section_category_threading_sync_why)
- [Solving race conditions](#section_category_threading_sync_examples)
  - [Mutex - protect a critical section](#subsection_category_threading_sync_example_mutex)
  - [Signal - notify waiting Threads](#subsection_category_threading_sync_example_signal)
  - [Condition-Variable - wait for a predicate](#subsection_category_threading_sync_example_cond)
  - [Semaphore - limit concurrent access](#subsection_category_threading_sync_example_semaphore)
  - [Atomics - lock-free single-value updates](#subsection_category_threading_sync_example_atomic)
- [Comparison](#section_category_threading_sync_comparison)

# <a name="section_category_threading_sync_why"></a> Why synchronization is needed

When multiple Threads access the same data, reads and writes can interleave in any order.

Without synchronization the result is a race condition: lost updates, torn reads, or inconsistent state.

Even a single statement like **counter++** is not atomic - it is a load, an add and a store.

Two threads running it in parallel can both read the same value, add one, and write back the same result - losing one increment.

Synchronization primitives serialize access to shared data or signal state changes between Threads, so the program behaves as intended.

# <a name="section_category_threading_sync_examples"></a> Solving race conditions

## <a name="subsection_category_threading_sync_example_mutex"></a> Mutex - protect a critical section

Use a [fplMutexHandle](fplMutexHandle-Struct-Reference) to ensure only one Thread executes a code section at a time.

```c
static  counterMutex;
static uint32_t sharedCounter;

void IncrementCounter() {
    (&counterMutex);
    ++sharedCounter; // safe: only one Thread at a time
    (&counterMutex);
}
```

## <a name="subsection_category_threading_sync_example_signal"></a> Signal - notify waiting Threads

Use a [fplSignalHandle](fplSignalHandle-Struct-Reference) when one Thread must tell others that something happened (e.g. work is ready).

```c
static  workReady;

void ProducerThread() {
    // ... produce work ...
    (&workReady); // wake all waiters
}

void ConsumerThread() {
    (&workReady, );
    // ... consume work ...
}
```

## <a name="subsection_category_threading_sync_example_cond"></a> Condition-Variable - wait for a predicate

Use a [fplConditionVariable](fplConditionVariable-Struct-Reference) together with a [fplMutexHandle](fplMutexHandle-Struct-Reference) when waiters must check a condition under a lock and re-check after wakeup.

```c
static  queueMutex;
static  queueCond;
static int itemCount;

void Push() {
    (&queueMutex);
    ++itemCount;
    (&queueCond); // wake one waiter
    (&queueMutex);
}

void Pop() {
    (&queueMutex);
    while (itemCount == 0) { // re-check after wakeup
        (&queueCond, &queueMutex, );
    }
    --itemCount;
    (&queueMutex);
}
```

## <a name="subsection_category_threading_sync_example_semaphore"></a> Semaphore - limit concurrent access

Use a [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) to allow up to N Threads into a section at the same time.

```c
static  pool; // init with N permits

void UseResource() {
    (&pool, ); // take a permit
    // ... use one of N shared resources ...
    (&pool); // give it back
}
```

## <a name="subsection_category_threading_sync_example_atomic"></a> Atomics - lock-free single-value updates

Use atomics when only a single integer or pointer needs to be updated safely, without a Mutex.

```c
static volatile uint32_t counter;

void IncrementCounter() {
    (&counter, 1); // safe without a lock
}
```

# <a name="section_category_threading_sync_comparison"></a> Comparison

| Primitive | Purpose | Scope | Cost | Notes |
|---|---|---|---|---|
| [fplMutexHandle](fplMutexHandle-Struct-Reference) | Mutual exclusion of a code section | Same process | Low | Only the owner Thread can unlock |
| [fplSignalHandle](fplSignalHandle-Struct-Reference) | Notify one or many waiters | Cross-process | Medium | Set/Reset is not Thread-Safe by itself |
| [fplConditionVariable](fplConditionVariable-Struct-Reference) | Wait for a predicate under a Mutex | Same process | Medium | Requires a Mutex; supports signal and broadcast |
| [fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) | Limit N concurrent accessors | Same process | Medium | Any Thread can release; counted permits |
| Atomics | Lock-free op on a single value | Same process | Lowest | One variable at a time; includes a memory barrier |

> **Note:** Pick the lightest primitive that fits the problem. Atomics for a single value, a Mutex for a small critical section, a Condition-Variable when waiting on a predicate, a Semaphore for bounded resources, a Signal for cross-process or fan-out notifications.
