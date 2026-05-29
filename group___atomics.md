# Atomic operations

This category contains functions for handling atomic operations, such as Add, Compare And/Or Exchange, Fences, Loads/Stores, etc. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplAtomicAddAndFetchPtr](#ga5806993d15073a76a0694e02eaea6641) (volatile void \*\*dest, const intptr_t addend)<br>Adds the addend to destination pointer atomically and returns the result after the addition. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplAtomicAddAndFetchS32](#ga75d9cf712848f6cb08331eba69e4db2c) (volatile int32_t \*dest, const int32_t addend)<br>Adds the addend to destination 32-bit signed integer atomically and returns the result after the addition. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int64_t | [fplAtomicAddAndFetchS64](#gab09551f22cdc37b5063dd08b1d9e8199) (volatile int64_t \*dest, const int64_t addend)<br>Adds the addend to destination 64-bit signed integer atomically and returns the result after the addition. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplAtomicAddAndFetchSize](#ga2ce840a61c4a6ef3150b23821621b0e6) (volatile size_t \*dest, const size_t addend)<br>Adds the addend to destination size atomically and returns the result after the addition. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplAtomicAddAndFetchU32](#ga61e5cd2c36c3b0415e87c40b7ce4e30d) (volatile uint32_t \*dest, const uint32_t addend)<br>Adds the addend to destination 32-bit unsigned integer atomically and returns the result after the addition. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplAtomicAddAndFetchU64](#ga37ea7a8bfc0e1d83f9d367f00d992f0d) (volatile uint64_t \*dest, const uint64_t addend)<br>Adds the addend to destination 64-bit unsigned integer atomically and returns the result after the addition. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplAtomicCompareAndSwapPtr](#ga4013b9eef2ff8ab16fd95622c56e3a7b) (volatile void \*\*dest, const void \*comparand, const void \*exchange)<br>Compares a pointer with a comparand and swaps it when comparand matches the destination. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplAtomicCompareAndSwapS32](#ga8062dce26161be4d6bed67a932bf09e7) (volatile int32_t \*dest, const int32_t comparand, const int32_t exchange)<br>Compares a 32-bit signed integer with a comparand and swaps it when comparand matches the destination. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int64_t | [fplAtomicCompareAndSwapS64](#ga7d59f0d517523f1770494546270061b8) (volatile int64_t \*dest, const int64_t comparand, const int64_t exchange)<br>Compares a 64-bit signed integer with a comparand and swaps it when comparand matches the destination. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplAtomicCompareAndSwapSize](#ga9575c3e96889d3a53bd41e7c3a5febfa) (volatile size_t \*dest, const size_t comparand, const size_t exchange)<br>Compares a size with a comparand and swaps it when comparand matches the destination. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplAtomicCompareAndSwapU32](#ga79af1ebcae8fd17045d8813edf5be306) (volatile uint32_t \*dest, const uint32_t comparand, const uint32_t exchange)<br>Compares a 32-bit unsigned integer with a comparand and swaps it when comparand matches the destination. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplAtomicCompareAndSwapU64](#gae9f0316c435f0b45729ccc6a332cdc8c) (volatile uint64_t \*dest, const uint64_t comparand, const uint64_t exchange)<br>Compares a 64-bit unsigned integer with a comparand and swaps it when comparand matches the destination. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplAtomicExchangePtr](#ga2d8c41fe793b2dea8393c7aa03094230) (volatile void \*\*target, const void \*value)<br>Replaces a pointer with the given value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplAtomicExchangeS32](#gaff248455abf1e8650088365610abcdd4) (volatile int32_t \*target, const int32_t value)<br>Replaces a 32-bit signed integer with the given value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int64_t | [fplAtomicExchangeS64](#ga026f86b8fe0c42713914555ce349821e) (volatile int64_t \*target, const int64_t value)<br>Replaces a 64-bit signed integer with the given value atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplAtomicExchangeSize](#ga5d33689778d0f204225d5520d6e1e8a0) (volatile size_t \*target, const size_t value)<br>Replaces a size with the given value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplAtomicExchangeU32](#ga1671774bed051b526a43e194e4adb88e) (volatile uint32_t \*target, const uint32_t value)<br>Replaces a 32-bit unsigned integer with the given value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplAtomicExchangeU64](#ga1f35cc8f6c75e91e38c60f6fd85a174d) (volatile uint64_t \*target, const uint64_t value)<br>Replaces a 64-bit unsigned integer with the given value atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplAtomicFetchAndAddPtr](#gaddb766539ad77ab1d52be48cb0505907) (volatile void \*\*dest, const intptr_t addend)<br>Adds a addend to the pointer atomically and returns the initial value before the add. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplAtomicFetchAndAddS32](#gaabf937e9f6b2a58238436f7a3caba199) (volatile int32_t \*value, const int32_t addend)<br>Adds a 32-bit signed integer to the value by the given addend atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int64_t | [fplAtomicFetchAndAddS64](#gae140fff5ece3fa9c2682e742b673cd4d) (volatile int64_t \*value, const int64_t addend)<br>Adds a 64-bit signed integer to the value by the given addend atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplAtomicFetchAndAddSize](#gac19ef0a3abcf16d001f6e5eee108a7eb) (volatile size_t \*dest, const size_t addend)<br>Adds a size to the value by the given addend atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplAtomicFetchAndAddU32](#ga91130d0375347b8d139c2a49fd63f37b) (volatile uint32_t \*value, const uint32_t addend)<br>Adds a 32-bit unsigned integer to the value by the given addend atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplAtomicFetchAndAddU64](#ga228ef0a89d7790d43686b95cc53a37b2) (volatile uint64_t \*value, const uint64_t addend)<br>Adds a 64-bit unsigned integer to the value by the given addend atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplAtomicIncrementPtr](#gaeaeaf21cb4403bb19c1028537da62b8d) (volatile void \*\*dest)<br>Increments/Advances the given pointer by one atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplAtomicIncrementS32](#gacb9c5cf79dcffc69eaf3eea189a4d57a) (volatile int32_t \*dest)<br>Increments the given 32-bit signed integer by one atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int64_t | [fplAtomicIncrementS64](#ga2656ea668c59f6207c28b8ed47b5334c) (volatile int64_t \*dest)<br>Increments the given 64-bit signed integer by one atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplAtomicIncrementSize](#ga4b12830b6072afea41457bf3820c20b8) (volatile size_t \*dest)<br>Increments the given size by one atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplAtomicIncrementU32](#ga182c364b0978f048c2da1e3915547833) (volatile uint32_t \*dest)<br>Increments the given 32-bit unsigned integer by one atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplAtomicIncrementU64](#ga25a414db16d405811c19490e661c8506) (volatile uint64_t \*dest)<br>Increments the given 64-bit unsigned integer by one atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplAtomicIsCompareAndSwapPtr](#gaa015c88c3bd8b8b210bf35077d847d6d) (volatile void \*\*dest, const void \*comparand, const void \*exchange)<br>Compares a pointer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplAtomicIsCompareAndSwapS32](#ga50f5f04025b81657de09883152904e14) (volatile int32_t \*dest, const int32_t comparand, const int32_t exchange)<br>Compares a 32-bit signed integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplAtomicIsCompareAndSwapS64](#gad9b9d2921308d6f08cb62f0e85d7362d) (volatile int64_t \*dest, const int64_t comparand, const int64_t exchange)<br>Compares a 64-bit signed integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplAtomicIsCompareAndSwapSize](#gae8eb000600142b51a8b95a3a4a7fdee7) (volatile size_t \*dest, const size_t comparand, const size_t exchange)<br>Compares a size with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplAtomicIsCompareAndSwapU32](#ga226747fca732553fd793faeb3852c7f2) (volatile uint32_t \*dest, const uint32_t comparand, const uint32_t exchange)<br>Compares a 32-bit unsigned integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplAtomicIsCompareAndSwapU64](#ga6686e760d94cf29e3af3b36ee69346d8) (volatile uint64_t \*dest, const uint64_t comparand, const uint64_t exchange)<br>Compares a 64-bit unsigned integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplAtomicLoadPtr](#ga06d51ccb4b946fce8101f5b1f90cdf45) (volatile void \*\*source)<br>Loads the pointer value atomically and returns the value. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int32_t | [fplAtomicLoadS32](#ga2d70e1a8ad3aa02108c6d6754914004c) (volatile int32_t \*source)<br>Loads the 32-bit signed value atomically and returns the value. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) int64_t | [fplAtomicLoadS64](#gaae756bd1f06becacdcf2e0cdbb76942b) (volatile int64_t \*source)<br>Loads the 64-bit signed value atomically and returns the value. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplAtomicLoadSize](#gae5ba09b61e420f5131886017530ac9bb) (volatile size_t \*source)<br>Loads the size value atomically and returns the value. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplAtomicLoadU32](#gaa761352ee49a91ba17faffcae5d6a677) (volatile uint32_t \*source)<br>Loads the 32-bit unsigned value atomically and returns the value. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplAtomicLoadU64](#ga3c5b6e001b15cfb548858b301693ce51) (volatile uint64_t \*source)<br>Loads the 64-bit unsigned value atomically and returns the value. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicReadFence](#gaf1305d983332c36e9c29da299160b177) (void)<br>Inserts a memory read fence/barrier. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicReadWriteFence](#ga31a9e8405153afaed2d83e71cf61acfc) (void)<br>Inserts a memory read and write fence/barrier. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplAtomicStorePtr](#ga5da6064a8f9632dd013633e7b8acd306) (volatile void \*\*dest, const void \*value)<br>Overwrites the pointer value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicStoreS32](#ga2ad6303b129bcb64b381a771facd5e4f) (volatile int32_t \*dest, const int32_t value)<br>Overwrites the 32-bit signed value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicStoreS64](#gaf898981aea488951061ac7ce1da46247) (volatile int64_t \*dest, const int64_t value)<br>Overwrites the 64-bit signed value atomically. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplAtomicStoreSize](#ga66db189365991b30078ed06adbbf2c13) (volatile size_t \*dest, const size_t value)<br>Overwrites the size value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicStoreU32](#gaf015ef5ca5038ec9d2f2a9e1861490d8) (volatile uint32_t \*dest, const uint32_t value)<br>Overwrites the 32-bit unsigned value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicStoreU64](#ga918c2041ab13d4aafecd58d92482ecb7) (volatile uint64_t \*dest, const uint64_t value)<br>Overwrites the 64-bit unsigned value atomically. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplAtomicWriteFence](#ga21ac9e1fb6711db05f238a41c2f0699c) (void)<br>Inserts a memory write fence/barrier. |

<a name="details"></a>
## Detailed Description

This category contains functions for handling atomic operations, such as Add, Compare And/Or Exchange, Fences, Loads/Stores, etc.

> **See also:** [Atomics](page_category_threading_atomics)

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga5806993d15073a76a0694e02eaea6641"></a>
## fplAtomicAddAndFetchPtr()

```c
fpl_common_api void * fplAtomicAddAndFetchPtr ( volatile void ** dest, const intptr_t addend )
```

Adds the addend to destination pointer atomically and returns the result after the addition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the value after the addition.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga75d9cf712848f6cb08331eba69e4db2c"></a>
## fplAtomicAddAndFetchS32()

```c
fpl_platform_api int32_t fplAtomicAddAndFetchS32 ( volatile int32_t * dest, const int32_t addend )
```

Adds the addend to destination 32-bit signed integer atomically and returns the result after the addition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the value after the addition.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="gab09551f22cdc37b5063dd08b1d9e8199"></a>
## fplAtomicAddAndFetchS64()

```c
fpl_platform_api int64_t fplAtomicAddAndFetchS64 ( volatile int64_t * dest, const int64_t addend )
```

Adds the addend to destination 64-bit signed integer atomically and returns the result after the addition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the value after the addition.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga2ce840a61c4a6ef3150b23821621b0e6"></a>
## fplAtomicAddAndFetchSize()

```c
fpl_common_api size_t fplAtomicAddAndFetchSize ( volatile size_t * dest, const size_t addend )
```

Adds the addend to destination size atomically and returns the result after the addition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the value after the addition.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga61e5cd2c36c3b0415e87c40b7ce4e30d"></a>
## fplAtomicAddAndFetchU32()

```c
fpl_platform_api uint32_t fplAtomicAddAndFetchU32 ( volatile uint32_t * dest, const uint32_t addend )
```

Adds the addend to destination 32-bit unsigned integer atomically and returns the result after the addition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the value after the addition.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga37ea7a8bfc0e1d83f9d367f00d992f0d"></a>
## fplAtomicAddAndFetchU64()

```c
fpl_platform_api uint64_t fplAtomicAddAndFetchU64 ( volatile uint64_t * dest, const uint64_t addend )
```

Adds the addend to destination 64-bit unsigned integer atomically and returns the result after the addition.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the value after the addition.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga4013b9eef2ff8ab16fd95622c56e3a7b"></a>
## fplAtomicCompareAndSwapPtr()

```c
fpl_common_api void * fplAtomicCompareAndSwapPtr ( volatile void ** dest, const void * comparand, const void * exchange )
```

Compares a pointer with a comparand and swaps it when comparand matches the destination.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns the value of the destination before the swap, regardless of the result.

> **Note:** Ensures that memory operations are completed in order.

Use
> 
> [fplAtomicIsCompareAndSwapPtr()](#gaa015c88c3bd8b8b210bf35077d847d6d)
> when you want to check if the exchange has happened or not.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga8062dce26161be4d6bed67a932bf09e7"></a>
## fplAtomicCompareAndSwapS32()

```c
fpl_platform_api int32_t fplAtomicCompareAndSwapS32 ( volatile int32_t * dest, const int32_t comparand, const int32_t exchange )
```

Compares a 32-bit signed integer with a comparand and swaps it when comparand matches the destination.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns the value of the destination before the swap, regardless of the result.

> **Note:** Ensures that memory operations are completed in order.

Use
> 
> [fplAtomicIsCompareAndSwapS32()](#ga50f5f04025b81657de09883152904e14)
> when you want to check if the exchange has happened or not.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga7d59f0d517523f1770494546270061b8"></a>
## fplAtomicCompareAndSwapS64()

```c
fpl_platform_api int64_t fplAtomicCompareAndSwapS64 ( volatile int64_t * dest, const int64_t comparand, const int64_t exchange )
```

Compares a 64-bit signed integer with a comparand and swaps it when comparand matches the destination.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns the value of the destination before the swap, regardless of the result.

> **Note:** Ensures that memory operations are completed in order.

Use
> 
> [fplAtomicIsCompareAndSwapS64()](#gad9b9d2921308d6f08cb62f0e85d7362d)
> when you want to check if the exchange has happened or not.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga9575c3e96889d3a53bd41e7c3a5febfa"></a>
## fplAtomicCompareAndSwapSize()

```c
fpl_common_api size_t fplAtomicCompareAndSwapSize ( volatile size_t * dest, const size_t comparand, const size_t exchange )
```

Compares a size with a comparand and swaps it when comparand matches the destination.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns the value of the destination before the swap, regardless of the result.

> **Note:** Ensures that memory operations are completed in order.

Use
> 
> [fplAtomicIsCompareAndSwapSize()](#gae8eb000600142b51a8b95a3a4a7fdee7)
> when you want to check if the exchange has happened or not.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga79af1ebcae8fd17045d8813edf5be306"></a>
## fplAtomicCompareAndSwapU32()

```c
fpl_platform_api uint32_t fplAtomicCompareAndSwapU32 ( volatile uint32_t * dest, const uint32_t comparand, const uint32_t exchange )
```

Compares a 32-bit unsigned integer with a comparand and swaps it when comparand matches the destination.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns the value of the destination before the swap, regardless of the result.

> **Note:** Ensures that memory operations are completed in order.

Use
> 
> [fplAtomicIsCompareAndSwapU32()](#ga226747fca732553fd793faeb3852c7f2)
> when you want to check if the exchange has happened or not.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="gae9f0316c435f0b45729ccc6a332cdc8c"></a>
## fplAtomicCompareAndSwapU64()

```c
fpl_platform_api uint64_t fplAtomicCompareAndSwapU64 ( volatile uint64_t * dest, const uint64_t comparand, const uint64_t exchange )
```

Compares a 64-bit unsigned integer with a comparand and swaps it when comparand matches the destination.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns the value of the destination before the swap, regardless of the result.

> **Note:** Ensures that memory operations are completed in order.

Use
> 
> [fplAtomicIsCompareAndSwapU64()](#ga6686e760d94cf29e3af3b36ee69346d8)
> when you want to check if the exchange has happened or not.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga2d8c41fe793b2dea8393c7aa03094230"></a>
## fplAtomicExchangePtr()

```c
fpl_common_api void * fplAtomicExchangePtr ( volatile void ** target, const void * value )
```

Replaces a pointer with the given value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | target | The target value to write into. |
| \[in\] | value | The source value used for exchange. |

> **Returns:** Returns the initial value before the replacement.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Exchange](page_category_threading_atomics#category_threading_atomics_exchange)

<a name="gaff248455abf1e8650088365610abcdd4"></a>
## fplAtomicExchangeS32()

```c
fpl_platform_api int32_t fplAtomicExchangeS32 ( volatile int32_t * target, const int32_t value )
```

Replaces a 32-bit signed integer with the given value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | target | The target value to write into. |
| \[in\] | value | The source value used for exchange. |

> **Returns:** Returns the initial value before the replacement.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Exchange](page_category_threading_atomics#category_threading_atomics_exchange)

<a name="ga026f86b8fe0c42713914555ce349821e"></a>
## fplAtomicExchangeS64()

```c
fpl_platform_api int64_t fplAtomicExchangeS64 ( volatile int64_t * target, const int64_t value )
```

Replaces a 64-bit signed integer with the given value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | target | The target value to write into. |
| \[in\] | value | The source value used for exchange. |

> **Returns:** Returns the initial value before the replacement.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Exchange](page_category_threading_atomics#category_threading_atomics_exchange)

<a name="ga5d33689778d0f204225d5520d6e1e8a0"></a>
## fplAtomicExchangeSize()

```c
fpl_common_api size_t fplAtomicExchangeSize ( volatile size_t * target, const size_t value )
```

Replaces a size with the given value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | target | The target value to write into. |
| \[in\] | value | The source value used for exchange. |

> **Returns:** Returns the initial value before the replacement.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Exchange](page_category_threading_atomics#category_threading_atomics_exchange)

<a name="ga1671774bed051b526a43e194e4adb88e"></a>
## fplAtomicExchangeU32()

```c
fpl_platform_api uint32_t fplAtomicExchangeU32 ( volatile uint32_t * target, const uint32_t value )
```

Replaces a 32-bit unsigned integer with the given value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | target | The target value to write into. |
| \[in\] | value | The source value used for exchange. |

> **Returns:** Returns the initial value before the replacement.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Exchange](page_category_threading_atomics#category_threading_atomics_exchange)

<a name="ga1f35cc8f6c75e91e38c60f6fd85a174d"></a>
## fplAtomicExchangeU64()

```c
fpl_platform_api uint64_t fplAtomicExchangeU64 ( volatile uint64_t * target, const uint64_t value )
```

Replaces a 64-bit unsigned integer with the given value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | target | The target value to write into. |
| \[in\] | value | The source value used for exchange. |

> **Returns:** Returns the initial value before the replacement.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Exchange](page_category_threading_atomics#category_threading_atomics_exchange)

<a name="gaddb766539ad77ab1d52be48cb0505907"></a>
## fplAtomicFetchAndAddPtr()

```c
fpl_common_api void * fplAtomicFetchAndAddPtr ( volatile void ** dest, const intptr_t addend )
```

Adds a addend to the pointer atomically and returns the initial value before the add.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the initial value before the add.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="gaabf937e9f6b2a58238436f7a3caba199"></a>
## fplAtomicFetchAndAddS32()

```c
fpl_platform_api int32_t fplAtomicFetchAndAddS32 ( volatile int32_t * value, const int32_t addend )
```

Adds a 32-bit signed integer to the value by the given addend atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | value | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the initial value before the add.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="gae140fff5ece3fa9c2682e742b673cd4d"></a>
## fplAtomicFetchAndAddS64()

```c
fpl_platform_api int64_t fplAtomicFetchAndAddS64 ( volatile int64_t * value, const int64_t addend )
```

Adds a 64-bit signed integer to the value by the given addend atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | value | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the initial value before the add.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="gac19ef0a3abcf16d001f6e5eee108a7eb"></a>
## fplAtomicFetchAndAddSize()

```c
fpl_common_api size_t fplAtomicFetchAndAddSize ( volatile size_t * dest, const size_t addend )
```

Adds a size to the value by the given addend atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the initial value before the add.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga91130d0375347b8d139c2a49fd63f37b"></a>
## fplAtomicFetchAndAddU32()

```c
fpl_platform_api uint32_t fplAtomicFetchAndAddU32 ( volatile uint32_t * value, const uint32_t addend )
```

Adds a 32-bit unsigned integer to the value by the given addend atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | value | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the initial value before the add.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="ga228ef0a89d7790d43686b95cc53a37b2"></a>
## fplAtomicFetchAndAddU64()

```c
fpl_platform_api uint64_t fplAtomicFetchAndAddU64 ( volatile uint64_t * value, const uint64_t addend )
```

Adds a 64-bit unsigned integer to the value by the given addend atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | value | The target value to add to. |
| \[in\] | addend | The value used for adding. |

> **Returns:** Returns the initial value before the add.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Fetch-And-Add (Add)](page_category_threading_atomics#category_threading_atomics_add)

<a name="gaeaeaf21cb4403bb19c1028537da62b8d"></a>
## fplAtomicIncrementPtr()

```c
fpl_common_api void * fplAtomicIncrementPtr ( volatile void ** dest)
```

Increments/Advances the given pointer by one atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to increment to. |

> **Returns:** Returns the next address, after the increment.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Add-And-Fetch (Increment)](page_category_threading_atomics#category_threading_atomics_inc)

<a name="gacb9c5cf79dcffc69eaf3eea189a4d57a"></a>
## fplAtomicIncrementS32()

```c
fpl_platform_api int32_t fplAtomicIncrementS32 ( volatile int32_t * dest)
```

Increments the given 32-bit signed integer by one atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to increment to. |

> **Returns:** Returns the value after the increment.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Add-And-Fetch (Increment)](page_category_threading_atomics#category_threading_atomics_inc)

<a name="ga2656ea668c59f6207c28b8ed47b5334c"></a>
## fplAtomicIncrementS64()

```c
fpl_platform_api int64_t fplAtomicIncrementS64 ( volatile int64_t * dest)
```

Increments the given 64-bit signed integer by one atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to increment to. |

> **Returns:** Returns the value after the increment.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Add-And-Fetch (Increment)](page_category_threading_atomics#category_threading_atomics_inc)

<a name="ga4b12830b6072afea41457bf3820c20b8"></a>
## fplAtomicIncrementSize()

```c
fpl_common_api size_t fplAtomicIncrementSize ( volatile size_t * dest)
```

Increments the given size by one atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to increment to. |

> **Returns:** Returns the value after the increment.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Add-And-Fetch (Increment)](page_category_threading_atomics#category_threading_atomics_inc)

<a name="ga182c364b0978f048c2da1e3915547833"></a>
## fplAtomicIncrementU32()

```c
fpl_platform_api uint32_t fplAtomicIncrementU32 ( volatile uint32_t * dest)
```

Increments the given 32-bit unsigned integer by one atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to increment to. |

> **Returns:** Returns the value after the increment.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Add-And-Fetch (Increment)](page_category_threading_atomics#category_threading_atomics_inc)

<a name="ga25a414db16d405811c19490e661c8506"></a>
## fplAtomicIncrementU64()

```c
fpl_platform_api uint64_t fplAtomicIncrementU64 ( volatile uint64_t * dest)
```

Increments the given 64-bit unsigned integer by one atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to increment to. |

> **Returns:** Returns the value after the increment.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Add-And-Fetch (Increment)](page_category_threading_atomics#category_threading_atomics_inc)

<a name="gaa015c88c3bd8b8b210bf35077d847d6d"></a>
## fplAtomicIsCompareAndSwapPtr()

```c
fpl_common_api bool fplAtomicIsCompareAndSwapPtr ( volatile void ** dest, const void * comparand, const void * exchange )
```

Compares a pointer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns true when the exchange happened, false otherwise.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga50f5f04025b81657de09883152904e14"></a>
## fplAtomicIsCompareAndSwapS32()

```c
fpl_platform_api bool fplAtomicIsCompareAndSwapS32 ( volatile int32_t * dest, const int32_t comparand, const int32_t exchange )
```

Compares a 32-bit signed integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns true when the exchange happened, false otherwise.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="gad9b9d2921308d6f08cb62f0e85d7362d"></a>
## fplAtomicIsCompareAndSwapS64()

```c
fpl_platform_api bool fplAtomicIsCompareAndSwapS64 ( volatile int64_t * dest, const int64_t comparand, const int64_t exchange )
```

Compares a 64-bit signed integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns true when the exchange happened, false otherwise.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="gae8eb000600142b51a8b95a3a4a7fdee7"></a>
## fplAtomicIsCompareAndSwapSize()

```c
fpl_common_api bool fplAtomicIsCompareAndSwapSize ( volatile size_t * dest, const size_t comparand, const size_t exchange )
```

Compares a size with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns true when the exchange happened, false otherwise.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga226747fca732553fd793faeb3852c7f2"></a>
## fplAtomicIsCompareAndSwapU32()

```c
fpl_platform_api bool fplAtomicIsCompareAndSwapU32 ( volatile uint32_t * dest, const uint32_t comparand, const uint32_t exchange )
```

Compares a 32-bit unsigned integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns true when the exchange happened, false otherwise.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga6686e760d94cf29e3af3b36ee69346d8"></a>
## fplAtomicIsCompareAndSwapU64()

```c
fpl_platform_api bool fplAtomicIsCompareAndSwapU64 ( volatile uint64_t * dest, const uint64_t comparand, const uint64_t exchange )
```

Compares a 64-bit unsigned integer with a comparand and swaps it when comparand matches the destination and returns a bool indicating the result.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | dest | The target value to write into. |
| \[in\] | comparand | The value to compare with. |
| \[in\] | exchange | The value to exchange with. |

> **Returns:** Returns true when the exchange happened, false otherwise.

> **Note:** Ensures that memory operations are completed in order.

> **See also:** [Compare-And-Swap](page_category_threading_atomics#category_threading_atomics_cas)

<a name="ga06d51ccb4b946fce8101f5b1f90cdf45"></a>
## fplAtomicLoadPtr()

```c
fpl_common_api void * fplAtomicLoadPtr ( volatile void ** source)
```

Loads the pointer value atomically and returns the value.

> **Note:** Ensures that memory operations are completed before the reading.

This may use a CAS instruction when there are no suitable compiler intrinsics found.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source value to read from. |

> **Returns:** Returns the atomically loaded source value

> **See also:** [Load](page_category_threading_atomics#category_threading_atomics_load)

<a name="ga2d70e1a8ad3aa02108c6d6754914004c"></a>
## fplAtomicLoadS32()

```c
fpl_platform_api int32_t fplAtomicLoadS32 ( volatile int32_t * source)
```

Loads the 32-bit signed value atomically and returns the value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source value to read from. |

> **Returns:** Returns the atomically loaded source value

> **Note:** Ensures that memory operations are completed before the reading.

This may use a CAS instruction when there are no suitable compiler intrinsics found.

> **See also:** [Load](page_category_threading_atomics#category_threading_atomics_load)

<a name="gaae756bd1f06becacdcf2e0cdbb76942b"></a>
## fplAtomicLoadS64()

```c
fpl_platform_api int64_t fplAtomicLoadS64 ( volatile int64_t * source)
```

Loads the 64-bit signed value atomically and returns the value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source value to read from. |

> **Returns:** Returns the atomically loaded source value

> **Note:** Ensures that memory operations are completed before the reading.

This may use a CAS instruction when there are no suitable compiler intrinsics found.

> **See also:** [Load](page_category_threading_atomics#category_threading_atomics_load)

<a name="gae5ba09b61e420f5131886017530ac9bb"></a>
## fplAtomicLoadSize()

```c
fpl_common_api size_t fplAtomicLoadSize ( volatile size_t * source)
```

Loads the size value atomically and returns the value.

> **Note:** Ensures that memory operations are completed before the reading.

This may use a CAS instruction when there are no suitable compiler intrinsics found.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source value to read from. |

> **Returns:** Returns the atomically loaded source value

> **See also:** [Load](page_category_threading_atomics#category_threading_atomics_load)

<a name="gaa761352ee49a91ba17faffcae5d6a677"></a>
## fplAtomicLoadU32()

```c
fpl_platform_api uint32_t fplAtomicLoadU32 ( volatile uint32_t * source)
```

Loads the 32-bit unsigned value atomically and returns the value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source value to read from. |

> **Returns:** Returns the atomically loaded source value

> **Note:** Ensures that memory operations are completed before the reading.

This may use a CAS instruction when there are no suitable compiler intrinsics found.

> **See also:** [Load](page_category_threading_atomics#category_threading_atomics_load)

<a name="ga3c5b6e001b15cfb548858b301693ce51"></a>
## fplAtomicLoadU64()

```c
fpl_platform_api uint64_t fplAtomicLoadU64 ( volatile uint64_t * source)
```

Loads the 64-bit unsigned value atomically and returns the value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source value to read from. |

> **Returns:** Returns the atomically loaded source value

> **Note:** Ensures that memory operations are completed before the reading.

This may use a CAS instruction when there are no suitable compiler intrinsics found.

> **See also:** [Load](page_category_threading_atomics#category_threading_atomics_load)

<a name="gaf1305d983332c36e9c29da299160b177"></a>
## fplAtomicReadFence()

```c
fpl_platform_api void fplAtomicReadFence ( void )
```

Inserts a memory read fence/barrier.

> **Note:** This will complete previous reads before future reads and prevents the compiler from reordering memory reads across this fence.

> **See also:** [Memory Barriers](page_category_threading_atomics#section_category_threading_atomics_barriers)

<a name="ga31a9e8405153afaed2d83e71cf61acfc"></a>
## fplAtomicReadWriteFence()

```c
fpl_platform_api void fplAtomicReadWriteFence ( void )
```

Inserts a memory read and write fence/barrier.

> **Note:** This will complete previous reads and writes before future reads and writes and prevents the compiler from reordering memory access across this fence.

> **See also:** [Memory Barriers](page_category_threading_atomics#section_category_threading_atomics_barriers)

<a name="ga5da6064a8f9632dd013633e7b8acd306"></a>
## fplAtomicStorePtr()

```c
fpl_common_api void fplAtomicStorePtr ( volatile void ** dest, const void * value )
```

Overwrites the pointer value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination to write to. |
| \[in\] | value | The value to exchange with. |

> **Note:** Ensures that memory operations are completed before the write.

> **See also:** [Store](page_category_threading_atomics#category_threading_atomics_store)

<a name="ga2ad6303b129bcb64b381a771facd5e4f"></a>
## fplAtomicStoreS32()

```c
fpl_platform_api void fplAtomicStoreS32 ( volatile int32_t * dest, const int32_t value )
```

Overwrites the 32-bit signed value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination to write to. |
| \[in\] | value | The value to exchange with. |

> **Note:** Ensures that memory operations are completed before the write.

> **See also:** [Store](page_category_threading_atomics#category_threading_atomics_store)

<a name="gaf898981aea488951061ac7ce1da46247"></a>
## fplAtomicStoreS64()

```c
fpl_platform_api void fplAtomicStoreS64 ( volatile int64_t * dest, const int64_t value )
```

Overwrites the 64-bit signed value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination to write to. |
| \[in\] | value | The value to exchange with. |

> **Note:** Ensures that memory operations are completed before the write.

> **See also:** [Store](page_category_threading_atomics#category_threading_atomics_store)

<a name="ga66db189365991b30078ed06adbbf2c13"></a>
## fplAtomicStoreSize()

```c
fpl_common_api void fplAtomicStoreSize ( volatile size_t * dest, const size_t value )
```

Overwrites the size value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination to write to. |
| \[in\] | value | The value to exchange with. |

> **Note:** Ensures that memory operations are completed before the write.

> **See also:** [Store](page_category_threading_atomics#category_threading_atomics_store)

<a name="gaf015ef5ca5038ec9d2f2a9e1861490d8"></a>
## fplAtomicStoreU32()

```c
fpl_platform_api void fplAtomicStoreU32 ( volatile uint32_t * dest, const uint32_t value )
```

Overwrites the 32-bit unsigned value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination to write to. |
| \[in\] | value | The value to exchange with. |

> **Note:** Ensures that memory operations are completed before the write.

> **See also:** [Store](page_category_threading_atomics#category_threading_atomics_store)

<a name="ga918c2041ab13d4aafecd58d92482ecb7"></a>
## fplAtomicStoreU64()

```c
fpl_platform_api void fplAtomicStoreU64 ( volatile uint64_t * dest, const uint64_t value )
```

Overwrites the 64-bit unsigned value atomically.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination to write to. |
| \[in\] | value | The value to exchange with. |

> **Note:** Ensures that memory operations are completed before the write.

> **See also:** [Store](page_category_threading_atomics#category_threading_atomics_store)

<a name="ga21ac9e1fb6711db05f238a41c2f0699c"></a>
## fplAtomicWriteFence()

```c
fpl_platform_api void fplAtomicWriteFence ( void )
```

Inserts a memory write fence/barrier.

> **Note:** This will complete previous writes before future writes and prevents the compiler from reordering memory writes across this fence.

> **See also:** [Memory Barriers](page_category_threading_atomics#section_category_threading_atomics_barriers)
