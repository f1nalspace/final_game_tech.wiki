### Table of Contents

- [main.c](#section_maincprocess)

# <a name="section_maincprocess"></a> main.c

```c
#define FPL_IMPLEMENTATION
#include "final_platform_layer.h"

int main(int argc, char **argv) {
    int result = -1;
    if ((, )) {
         context = ;
#if defined(FPL_PLATFORM_WINDOWS)
        context. = "cmd.exe";
        context. = "/c ver";
#else
        context. = "uname";
        context. = "-a";
#endif
        // Both streams end up merged in the output buffer and the start waits for the program
        context. = ;
        context. = ;

         handle = ;
         processResult = ;
        if ((&context, &handle, &processResult)) {
            ("'%s' has exited with %d and has written:\n", context., processResult.);
            if (processResult.. != ) {
                (processResult..);
            }
            result = 0;
        } else {
            ("could not start '%s'\n", context.);
        }

        // The captured buffers and the handle are released in any case
        (&processResult);
        (&handle);

        ();
    }
    return(result);
}
```
