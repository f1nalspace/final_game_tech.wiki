The process handle structure. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| int32_t | [exitCode](#a2f577c97f76c1c14413166ad03fb3150)<br>The cached exit code, valid when the process has exited. |
| [fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) | [flags](#afeefa91ea98e3b8391e57f1a6cba71b9)<br>The [fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) the process was started with. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [hasExited](#a082d72b963174fe5f241e2a0172f4584)<br>The process has exited and the exit code is cached. |
| uint64_t | [id](#ac762204cabdf8cd9f31add9465ed3482)<br>The id of the process. |
| [fplInternalProcessHandle](fplInternalProcessHandle-Union-Reference) | [internalHandle](#a6e4c9078f91bed2ad5b3cc42aa065265)<br>The internal process handle. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isValid](#a3dbb23e5688c18343f84792eefb38e0a)<br>The process handle is valid. |
| fpl__ProcessStreams \* | [streams](#a0ab804c88935edd6be22ab20fe450f41)<br>The internal stream state, do not touch. |
| int32_t | [terminationSignal](#a8dfeb0d203cdd10519db3dc6b492164c)<br>The cached signal number that has terminated the process or zero (POSIX only). |

<a name="details"></a>
## Detailed Description

The process handle structure.

Definition at line [8228](final-platform-layer-h#l08228) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a2f577c97f76c1c14413166ad03fb3150"></a>
## exitCode

```c
int32_t fplProcessHandle::exitCode
```

The cached exit code, valid when the process has exited.

Definition at line [8238](final-platform-layer-h#l08238) of file [final_platform_layer.h](final-platform-layer-h).

<a name="afeefa91ea98e3b8391e57f1a6cba71b9"></a>
## flags

```c
fplProcessFlags fplProcessHandle::flags
```

The [fplProcessFlags](Process-functions#ga8e53070a817e98f76c346e438c418dfb) the process was started with.

Definition at line [8236](final-platform-layer-h#l08236) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a082d72b963174fe5f241e2a0172f4584"></a>
## hasExited

```c
fpl_b32 fplProcessHandle::hasExited
```

The process has exited and the exit code is cached.

Definition at line [8244](final-platform-layer-h#l08244) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac762204cabdf8cd9f31add9465ed3482"></a>
## id

```c
uint64_t fplProcessHandle::id
```

The id of the process.

Definition at line [8234](final-platform-layer-h#l08234) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a6e4c9078f91bed2ad5b3cc42aa065265"></a>
## internalHandle

```c
fplInternalProcessHandle fplProcessHandle::internalHandle
```

The internal process handle.

Definition at line [8230](final-platform-layer-h#l08230) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3dbb23e5688c18343f84792eefb38e0a"></a>
## isValid

```c
fpl_b32 fplProcessHandle::isValid
```

The process handle is valid.

Definition at line [8242](final-platform-layer-h#l08242) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0ab804c88935edd6be22ab20fe450f41"></a>
## streams

```c
fpl__ProcessStreams* fplProcessHandle::streams
```

The internal stream state, do not touch.

Definition at line [8232](final-platform-layer-h#l08232) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8dfeb0d203cdd10519db3dc6b492164c"></a>
## terminationSignal

```c
int32_t fplProcessHandle::terminationSignal
```

The cached signal number that has terminated the process or zero (POSIX only).

Definition at line [8240](final-platform-layer-h#l08240) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
