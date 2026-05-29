# Window basics

### Table of Contents

- [Initialization](#section_window_basics_init)
- [Main loop](#section_window_basics_mainloop)
- [Shutdown the window](#section_window_basics_shutdown)

# <a name="section_window_basics_init"></a> Initialization

To create a window, you add the [fplInitFlags_Window](group___settings#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) flag to the [fplInitFlags](group___settings#ga293c13e9c1e86f845da8815f01cc254d) argument in the [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) call. It makes no sense to create a window alone, so we combine it at least with something else, like for example a video context or audio playback.

```c
( | , );
```

# <a name="section_window_basics_mainloop"></a> Main loop

After you initialize FPL with a window, you have to create some sort of a loop to keep the window open until you close it. This is required because the operating systems use an event-based system to communicate with the window and your application. If no communication happens with your window and your app, the window will no longer be responsive - so make sure to communicate properly. To solve this, you have to use [fplWindowUpdate()](group___window_base#ga34a1b00f8242ccf7359f7037353aecc6) and [fplPollEvent()](group___window_events#ga108ef32f7257fb7f7def9104e14a30d7) respectively. First, you need to call [fplWindowUpdate()](group___window_base#ga34a1b00f8242ccf7359f7037353aecc6) for every 'tick' for your application. This will clear the internal event queue and update input devices properly. After that, you have to poll all events from the operating systems event queue using [fplPollEvent()](group___window_events#ga108ef32f7257fb7f7def9104e14a30d7) .

```c
while (()) {
     ev;
    while ((&ev)) {
        // ... Handle event here
    }
}
```

See [Window events](page_category_window_events) for more details.

> **Attention:** All window-based calls are required to be executed from the main-thread only!

# <a name="section_window_basics_shutdown"></a> Shutdown the window

Simply call [fplWindowShutdown](group___window_base#ga6d8b16dd7710ccae49469df3fa49cbc2) to shut down the window while it is still running. You can also query the running state of the window by calling [fplIsWindowRunning()](group___window_base#ga76f2b0ad804d91af43b39d3b8146a2aa) .

> **Note:** The window is not immediately shut-down, one tick of window/input events may still be executed after that.
> 
> To forcefully terminate the window, use
> 
> [fplPlatformRelease()](group___platform#gab7c4dbe38171030081703f71f777f9bd)
> instead.
