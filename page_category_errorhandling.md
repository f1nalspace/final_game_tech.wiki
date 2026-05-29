# Error handling

### Table of Contents

- [Check platform result](#section_category_errorhandling_getplatformresult)
- [Get latest error](#section_category_errorhandling_getlatest)
- [Was there an error?](#section_category_errorhandling_count)
- [Get error by index](#section_category_errorhandling_getbyindex)
- [Clearing the errors](#section_category_errorhandling_clear)

# <a name="section_category_errorhandling_getplatformresult"></a> Check platform result

Use [fplGetPlatformResult()](group___platform#gadbe280d36f4dc5495b041acb4c0bd027) to query the current platform result. This is useful to check if [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) was already called or not. Also, this is useful to see which system failed in [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) .

Example:

```c
 resultType = ();
switch (resultType) {
    case :
        printf("Platform is not initialized yet!");
        break;
    case :
        printf("The audio system failed to initialize: %s", ());
        break;
}
```

> **Note:** You may combine
> 
> [fplGetPlatformResult()](group___platform#gadbe280d36f4dc5495b041acb4c0bd027)
> with
> 
> [fplGetLastError](group___error_handling#gab38a001e602177b8463df215bff5e779)
> , to get a more understanding of what exactly went wrong.

# <a name="section_category_errorhandling_getlatest"></a> Get latest error

In case something goes wrong you can always call [fplGetLastError()](group___error_handling#gab38a001e602177b8463df215bff5e779) - at any time, regardless if it is initialized or not. This either returns an empty string indicating everything is fine or a formatted string with a valid error message.

Example:

```c
const char *errStr = ();
// Do something with the error string
```

# <a name="section_category_errorhandling_count"></a> Was there an error?

If you just want to check if there was an error, you can call [fplGetErrorCount()](group___error_handling#gadcc7311b9360443219beb3670107b16b) to use the number of errors as a condition.

Example:

```c
if (()) {
    // Print out the error message
}
```

# <a name="section_category_errorhandling_getbyindex"></a> Get error by index

Use [fplGetErrorByIndex()](group___error_handling#ga34275be7de210f6ce83999abf36ff7f7) to get an error string for the given index in range [fplGetErrorCount()](group___error_handling#gadcc7311b9360443219beb3670107b16b) .

Example:

```c
size_t errorCount = ();
if (errorCount > 0) {
    const char *lastError = (errorCount - 1);
    // Do something with the last error
}
```

# <a name="section_category_errorhandling_clear"></a> Clearing the errors

Errors will never be cleared by FPL! You have to do this yourself using [fplErrorsClear()](group___error_handling#ga1c139317ebb30833db99e6466c42400d) .

Example:

```c
();
```
