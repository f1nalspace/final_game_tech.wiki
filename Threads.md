### Table of Contents

- [Overview](#section_category_threading_threads_overview)
- [Creating a Thread](#section_category_threading_threads_create)
- [Destroying a Thread?](#section_category_threading_threads_destroy)
- [Waiting/Joining for Threads to Exit](#section_category_threading_threads_wait)
  - [Wait for a single Thread to Exit](#subsection_category_threading_threads_wait_single)
  - [Wait for any Thread to Exit](#subsection_category_threading_threads_wait_any)
  - [Wait for all Threads to Exit](#subsection_category_threading_threads_wait_all)
- [Terminate a thread](#section_category_threading_threads_terminate)
- [Query the Thread State](#section_category_threading_threads_states)
- [Notes](#section_category_threading_threads_notes)

# <a name="section_category_threading_threads_overview"></a> Overview

In this section, you will learn the Basics about creating and handling of Threads.

With Threads, you can run multiple pieces of code in parallel.

Threads require the use of [Synchronization methods](Synchronization-methods) to prevent race conditions.

# <a name="section_category_threading_threads_create"></a> Creating a Thread

Call [fplThreadCreate()](Threading-and-synchronizations-routines#ga983dbbdf5c5fa3a731402d7b7573690d) with a pointer to [callback](Threading-and-synchronizations-routines#gaa54962df65b03ccfcc0b243787136068) and a user pointer argument, to create and immediately run a Thread.

```c
void MyThreadProc(const  *context, void *data) {
    // ... do something here
}
void RunMyThread() {
    int myData = 42;
     *thread = (MyThreadProc, &myData);
    (thread, );
}
```

> **Note:** The internal Thread resources will be cleaned up automatically after your code has finished running.

> **Warning:** When a Thread has finished running, you cannot use the same
> 
> [fplThreadHandle](fplThreadHandle-Struct-Reference)
> anymore -&gt; It may be reassigned to another Thread in the future.

# <a name="section_category_threading_threads_destroy"></a> Destroying a Thread?

You don't have to manually release the Thread resources, this will be cleaned up automatically when either the Thread ends naturally or when it was terminated forcefully using [fplThreadTerminate()](Threading-and-synchronizations-routines#gadd3b9420922287e4381497232ab92116) .

> **Warning:** Do not call
> 
> [fplThreadTerminate()](Threading-and-synchronizations-routines#gadd3b9420922287e4381497232ab92116)
> to stop or release a Thread! Let the thread exit naturally.

# <a name="section_category_threading_threads_wait"></a> Waiting/Joining for Threads to Exit

## <a name="subsection_category_threading_threads_wait_single"></a> Wait for a single Thread to Exit

Call [fplThreadWaitForOne()](Threading-and-synchronizations-routines#gab6a4d587ebd24f65ef57f21791c4705d) with a pointer to [fplThreadHandle](fplThreadHandle-Struct-Reference) and a [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd) argument, to wait for a single Thread to finish.

```c
// Wait until the thread is finished
(thread, );

// ... or

// Wait at max for 5 seconds to finish the thread
(thread, 5000);
```

## <a name="subsection_category_threading_threads_wait_any"></a> Wait for any Thread to Exit

Call [fplThreadWaitForAny()](Threading-and-synchronizations-routines#gacaa233851d304060a9b55fbfa2c35337) to wait until at least for one Thread to finish.

Example, default thread handle array:

```c
 **threads; // Thread handle array already initialized

// Wait until one of the threads is finished
(threads, numOfThreads, sizeof( *), );

// ... or

// Wait at max for 5 seconds to finish at least one of the threads -> default stride
(threads, numOfThreads, sizeof( *), 5000);
```

Example, custom struct with stored thread handle:

```c
typedef struct MyCustomStruct {
    int a;
    void *ptr;
     *thread;
    short b;
} MyCustomStruct;

MyCustomStruct *customThreads; // Struct array already initialized

 **firstPointerToThread = &customThreads[0].thread;

// Wait until one of the threads is finished
(firstPointerToThread, numOfThreads, sizeof(MyCustomStruct), );

// ... or

// Wait at max for 5 seconds to finish at least one of the threads -> default stride
(firstPointerToThread, numOfThreads, sizeof(MyCustomStruct), 5000);
```

## <a name="subsection_category_threading_threads_wait_all"></a> Wait for all Threads to Exit

Call [fplThreadWaitForAll()](Threading-and-synchronizations-routines#ga98b948cb3c83fdd50a89b76634bba3c1) to wait for all Threads to be finished.

Example, default thread handle array:

```c
 **threads; // Thread handle array already initialized

// Wait until all of the threads are finished
(threads, numOfThreads, sizeof( *), );

// ... or

// Wait at max for 5 seconds to finish all threads
(threads, numOfThreads, sizeof( *), 5000);
```

Example, custom struct with stored thread handle:

```c
typedef struct MyCustomStruct {
    int a;
    void *ptr;
     *thread;
    short b;
} MyCustomStruct;

MyCustomStruct *customThreads; // Struct array already initialized

 **firstPointerToThread = &customThreads[0].thread;

// Wait until all of the threads are finished
(threads, numOfThreads, sizeof(MyCustomStruct), );

// ... or

// Wait at max for 5 seconds to finish all threads
(threads, numOfThreads, sizeof(MyCustomStruct), 5000);
```

# <a name="section_category_threading_threads_terminate"></a> Terminate a thread

Call [fplThreadTerminate()](Threading-and-synchronizations-routines#gadd3b9420922287e4381497232ab92116) with a pointer to [fplThreadHandle](fplThreadHandle-Struct-Reference) as an argument, to forcefully terminate a thread.

> **Note:** Using this will almost immediately terminate the thread and releases its resources.

It is safe to call this when a thread is already terminated.

# <a name="section_category_threading_threads_states"></a> Query the Thread State

Call [fplGetThreadState()](Threading-and-synchronizations-routines#ga589fe9d1e9a3987ec31ba824705cf8ab) with a pointer to [fplThreadHandle](fplThreadHandle-Struct-Reference) as an argument, to query the current state.

If a thread is stopped or in the process of getting stopped, it will return [fplThreadState_Stopped](Threading-and-synchronizations-routines#gga60081336f31437313a841e4f75f3fea8a9632a623ffd80d45cfb0085e4af12aa6) or [fplThreadState_Stopping](Threading-and-synchronizations-routines#gga60081336f31437313a841e4f75f3fea8a5a0ed48a81cc288ffe3ed47792d93492) respectively.

If a thread is started or in the process of getting started, it will return [fplThreadState_Running](Threading-and-synchronizations-routines#gga60081336f31437313a841e4f75f3fea8aac5a9dff62688b384f9e6cf0b8706268) or [fplThreadState_Starting](Threading-and-synchronizations-routines#gga60081336f31437313a841e4f75f3fea8a06700d980f21a71f4a158a7596e40b36) respectively.

# <a name="section_category_threading_threads_notes"></a> Notes

> **Note:** Your code should always ensure that it will exit eventually. You can use
> 
> [Synchronization methods](Synchronization-methods)
> to achieve this.

It is bad practice to "Terminate" a thread, you should design your code to let threads end naturally.
