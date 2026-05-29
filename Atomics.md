### Table of Contents

- [Overview](#category_threading_atomics_overview)
- [Fetch-And-Add (Add)](#category_threading_atomics_add)
- [Add-And-Fetch (Increment)](#category_threading_atomics_inc)
- [Exchange](#category_threading_atomics_exchange)
- [Store](#category_threading_atomics_store)
- [Load](#category_threading_atomics_load)
- [Compare-And-Swap](#category_threading_atomics_cas)
- [Memory Barriers](#section_category_threading_atomics_barriers)
  - [Without fences](#subsection_category_threading_atomics_barriers_without)
  - [With a read/write barrier](#subsection_category_threading_atomics_barriers_full)
  - [Read or Write](#subsection_category_threading_atomics_barriers_read_or_write)
  - [Atomics vs Barriers?](#subsection_category_threading_atomics_barriers_atomics)

# <a name="category_threading_atomics_overview"></a> Overview

This section explains what atomics is and how they are used.

For decades CPUs have had built-in hardware instructions for doing thread-safe math and compare operations.

These instructions are available as built-in intrinsics in any modern C/C++ compiler.

In FPL these are called Atomics and are wrapper functions around those intrinsics.

Atomics functions generate memory barriers (or fences) to ensure that memory operations are completed in order.

See [Synchronization methods](Synchronization-methods) for a comparison with the other synchronization primitives.

# <a name="category_threading_atomics_add"></a> Fetch-And-Add (Add)

With a Fetch-And-Add instruction, you can do an atomic addition and get back the previous value (**before** the add) as an atomic operation.

Pseudo code:

```c
oldValue = *storageValue;
 *storageValue = oldValue + inc;
return oldValue;
```

FPL has several versions for various datatypes:

- [fplAtomicFetchAndAddU32()](Atomic-operations#ga91130d0375347b8d139c2a49fd63f37b)
- [fplAtomicFetchAndAddU64()](Atomic-operations#ga228ef0a89d7790d43686b95cc53a37b2)
- [fplAtomicFetchAndAddS32()](Atomic-operations#gaabf937e9f6b2a58238436f7a3caba199)
- [fplAtomicFetchAndAddS64()](Atomic-operations#gae140fff5ece3fa9c2682e742b673cd4d)
- [fplAtomicFetchAndAddSize()](Atomic-operations#gac19ef0a3abcf16d001f6e5eee108a7eb)
- [fplAtomicFetchAndAddPtr()](Atomic-operations#gaddb766539ad77ab1d52be48cb0505907)

Usage:

```c
volatile uint32_t storageValue;
uint32_t oldValue = (&storageValue, 7);
```

# <a name="category_threading_atomics_inc"></a> Add-And-Fetch (Increment)

With an Add-And-Fetch instruction, you can do an atomic addition by **one** and get back the new value (**after** the increment) as an atomic operation.

Pseudo code:

```c
 *StorageValue++;
NewValue = *StorageValue;
return newValue;
```

FPL has several versions for various datatypes:

- [fplAtomicAddAndFetchU32()](Atomic-operations#ga61e5cd2c36c3b0415e87c40b7ce4e30d)
- [fplAtomicAddAndFetchU64()](Atomic-operations#ga37ea7a8bfc0e1d83f9d367f00d992f0d)
- [fplAtomicAddAndFetchS32()](Atomic-operations#ga75d9cf712848f6cb08331eba69e4db2c)
- [fplAtomicAddAndFetchS64()](Atomic-operations#gab09551f22cdc37b5063dd08b1d9e8199)
- [fplAtomicAddAndFetchSize()](Atomic-operations#ga2ce840a61c4a6ef3150b23821621b0e6)
- [fplAtomicAddAndFetchPtr()](Atomic-operations#ga5806993d15073a76a0694e02eaea6641)

Usage:

```c
volatile uint32_t storageValue;
uint32_t newValue = (&storageValue);
```

# <a name="category_threading_atomics_exchange"></a> Exchange

With an Exchange instruction, you can do an atomic exchange and get back the previous value (**before** the change) as an atomic operation.

Pseudo code:

```c
oldValue = *storageValue;
 *storageValue = exchangeValue;
return oldValue;
```

FPL has several versions for various datatypes:

- [fplAtomicExchangeU32()](Atomic-operations#ga1671774bed051b526a43e194e4adb88e)
- [fplAtomicExchangeU64()](Atomic-operations#ga1f35cc8f6c75e91e38c60f6fd85a174d)
- [fplAtomicExchangeS32()](Atomic-operations#gaff248455abf1e8650088365610abcdd4)
- [fplAtomicExchangeS64()](Atomic-operations#ga026f86b8fe0c42713914555ce349821e)
- [fplAtomicExchangeSize()](Atomic-operations#ga5d33689778d0f204225d5520d6e1e8a0)
- [fplAtomicExchangePtr()](Atomic-operations#ga2d8c41fe793b2dea8393c7aa03094230)

Usage:

```c
volatile uint32_t storageValue;
uint32_t newValue = (&storageValue, 1337);
```

> **Note:** The exchange atomic is identical to
> 
> [Store](#category_threading_atomics_store)
> , except that it returns the previous value before the change.

# <a name="category_threading_atomics_store"></a> Store

With a Store instruction, you can do a memory write as an atomic operation.

Pseudo code:

```c
*storageValue = newValue;
```

FPL has several versions for various datatypes:

- [fplAtomicStoreU32()](Atomic-operations#gaf015ef5ca5038ec9d2f2a9e1861490d8)
- [fplAtomicStoreU64()](Atomic-operations#ga918c2041ab13d4aafecd58d92482ecb7)
- [fplAtomicStoreS32()](Atomic-operations#ga2ad6303b129bcb64b381a771facd5e4f)
- [fplAtomicStoreS64()](Atomic-operations#gaf898981aea488951061ac7ce1da46247)
- [fplAtomicStoreSize()](Atomic-operations#ga66db189365991b30078ed06adbbf2c13)
- [fplAtomicStorePtr()](Atomic-operations#ga5da6064a8f9632dd013633e7b8acd306)

Usage:

```c
volatile uint32_t storageValue;
(&storageValue, 1337);
```

> **Note:** The store atomic is identical to
> 
> [Exchange](#category_threading_atomics_exchange)
> , except that it does not return any value.

# <a name="category_threading_atomics_load"></a> Load

With a Load instruction, you can do a memory read as an atomic operation.

Pseudo code:

```c
return *storageValue;
```

FPL has several versions for various datatypes:

- [fplAtomicLoadU32()](Atomic-operations#gaa761352ee49a91ba17faffcae5d6a677)
- [fplAtomicLoadU64()](Atomic-operations#ga3c5b6e001b15cfb548858b301693ce51)
- [fplAtomicLoadS32()](Atomic-operations#ga2d70e1a8ad3aa02108c6d6754914004c)
- [fplAtomicLoadS64()](Atomic-operations#gaae756bd1f06becacdcf2e0cdbb76942b)
- [fplAtomicLoadSize()](Atomic-operations#gae5ba09b61e420f5131886017530ac9bb)
- [fplAtomicLoadPtr()](Atomic-operations#ga06d51ccb4b946fce8101f5b1f90cdf45)

Usage:

```c
volatile uint32_t storageValue;
uint32_t value = (&storageValue);
```

# <a name="category_threading_atomics_cas"></a> Compare-And-Swap

With a Compare-And-Swap instruction, you can check a value against another and exchange them as an atomic operation.

The previous/current value will always be returned regardless of the result.

Pseudo code:

```c
oldValue = *storageValue;
if (oldValue == comparend) {
     *storageValue = exchangeValue;
}
return oldValue;
```

FPL has several versions for various datatypes:

- [fplAtomicCompareAndSwapU32()](Atomic-operations#ga79af1ebcae8fd17045d8813edf5be306)
- [fplAtomicCompareAndSwapU64()](Atomic-operations#gae9f0316c435f0b45729ccc6a332cdc8c)
- [fplAtomicCompareAndSwapS32()](Atomic-operations#ga8062dce26161be4d6bed67a932bf09e7)
- [fplAtomicCompareAndSwapS64()](Atomic-operations#ga7d59f0d517523f1770494546270061b8)
- [fplAtomicCompareAndSwapSize()](Atomic-operations#ga9575c3e96889d3a53bd41e7c3a5febfa)
- [fplAtomicCompareAndSwapPtr()](Atomic-operations#ga4013b9eef2ff8ab16fd95622c56e3a7b)
- [fplAtomicIsCompareAndSwapU32()](Atomic-operations#ga226747fca732553fd793faeb3852c7f2)
- [fplAtomicIsCompareAndSwapU64()](Atomic-operations#ga6686e760d94cf29e3af3b36ee69346d8)
- [fplAtomicIsCompareAndSwapS32()](Atomic-operations#ga50f5f04025b81657de09883152904e14)
- [fplAtomicIsCompareAndSwapS64()](Atomic-operations#gad9b9d2921308d6f08cb62f0e85d7362d)
- [fplAtomicIsCompareAndSwapSize()](Atomic-operations#gae8eb000600142b51a8b95a3a4a7fdee7)
- [fplAtomicIsCompareAndSwapPtr()](Atomic-operations#gaa015c88c3bd8b8b210bf35077d847d6d)

Usage:

```c
volatile uint32_t storageValue = 0;
uint32_t oldValue = (&storageValue, 0, 1337);
// The first thread executing this will see 0 as the oldValue, all others will see 1337

// or
volatile uint32_t storageValue = 0;
if ((&storageValue, 0, 1337)) {
    // The first thread executing this to 1337 will get here
} else {
    // All other threads get here
}
```

# <a name="section_category_threading_atomics_barriers"></a> Memory Barriers

With memory barriers you can prevent the compiler from reordering memory reads/writes.

In FPL additional CPU fences may be added to ensure that the previous memory operations are completed before the future ones.

## <a name="subsection_category_threading_atomics_barriers_without"></a> Without fences

```c
int theValue;
int valueIsPublished = 0;
void updateValue(int newValue) {
    // The compiler may reorder these two writes
    theValue = newValue;
    valueIsPublished = 1;
}

int getValue() {
    // The compiler may move the read of value before the publish check
    if (valueIsPublished) {
        return theValue;
    }
    return -1;
}
```

> **Warning:** This example may break even on a single-threaded environment!

## <a name="subsection_category_threading_atomics_barriers_full"></a> With a read/write barrier

```c
int theValue;
int valueIsPublished = 0;
void updateValue(int newValue) {
    theValue = newValue;
    // The value is written before the publish is set
    ();
    valueIsPublished = 1;
}

int getValue() {
    // The publish is read before the value is being returned
    if (valueIsPublished) {
        ();
        return theValue;
    }
    return -1;
}
```

## <a name="subsection_category_threading_atomics_barriers_read_or_write"></a> Read or Write

In some special cases you don't have to issue a full memory barrier like [fplAtomicReadWriteFence()](Atomic-operations#ga31a9e8405153afaed2d83e71cf61acfc) - you can use a read or write barrier only:

- Use [fplAtomicReadFence()](Atomic-operations#gaf1305d983332c36e9c29da299160b177) to ensure prior memory reads complete before future ones (and prevent the compiler from reordering memory reads).
- Use [fplAtomicWriteFence()](Atomic-operations#ga21ac9e1fb6711db05f238a41c2f0699c) to ensure prior memory writes complete before future ones (and prevent the compiler from reordering memory writes).

## <a name="subsection_category_threading_atomics_barriers_atomics"></a> Atomics vs Barriers?

Atomic functions may include memory barriers to ensure that CPU memory read/write instructions are executed in order and to prevent the compiler from reordering memory read/writes.

This means you don't have to use any kind of memory barriers around atomic functions ;-)
