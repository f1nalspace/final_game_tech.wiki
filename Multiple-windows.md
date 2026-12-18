### Table of Contents

- [Overview](#section_category_window_multi_overview)
- [Creating and destroying a window](#section_category_window_multi_create)
- [Events of a window](#section_category_window_multi_events)
- [Closing a window](#section_category_window_multi_close)
- [Placing windows next to each other](#section_category_window_multi_position)
- [Keeping a window in front of another](#section_category_window_multi_parent)
- [Rendering with OpenGL](#section_category_window_multi_opengl)
- [Rendering with the software backend](#section_category_window_multi_software)
- [Rendering with Vulkan](#section_category_window_multi_vulkan)
- [Limitations](#section_category_window_multi_limits)
- [Example](#section_category_window_multi_example)

# <a name="section_category_window_multi_overview"></a> Overview

The window that [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) creates with [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) is the main window. Additional windows are created and destroyed at runtime with [fplWindowCreate()](Window-functions-for-a-given-window#gaeacf23543e106a495088f3e217650dc2) and [fplWindowDestroy()](Window-functions-for-a-given-window#gac2e2acb7641053d6d67be81828d8d9a0).

Each window is identified by its [fplWindowHandle](fplWindowHandle-Struct-Reference), the handle of the main window comes from [fplWindowGetMain()](Window-functions-for-a-given-window#gae5f27cf23aa579f5525e4536b534d098).

Every window function has a Multi variant that takes the handle as its first parameter, like [fplWindowSetTitleMulti()](Window-functions-for-a-given-window#ga74d013008ed4a4f0da1129e2f32c38e3) for [fplSetWindowTitle()](Window-functions#ga0324cd21d18f99d845ffc930bb0bb6be).

The functions without a handle work on the main window as before, so an application with one window does not change.

See [Window functions for a given window](Window-functions-for-a-given-window) for all Multi variants.

# <a name="section_category_window_multi_create"></a> Creating and destroying a window

[fplWindowCreate()](Window-functions-for-a-given-window#gaeacf23543e106a495088f3e217650dc2) takes the same [fplWindowSettings](fplWindowSettings-Struct-Reference) as the main window, null uses the defaults of [fplSetDefaultWindowSettings()](Settings-Configurations#gaf25bec09ab291fed01f325ad04f33a75).

It needs the main window, so call it after [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383).

```c
const uint32_t toolWindowWidth = 400;
const uint32_t toolWindowHeight = 300;
const int32_t toolWindowLeft = 100;
const int32_t toolWindowTop = 100;

 toolSettings;
(&toolSettings);
("Tools", toolSettings., (toolSettings.));
toolSettings.. = toolWindowWidth;
toolSettings.. = toolWindowHeight;
 *toolWindow = (&toolSettings);
if (toolWindow != ) {
    (toolWindow, toolWindowLeft, toolWindowTop);
}

// ... later
(toolWindow);
```

> **Note:** The handle is invalid after
> 
> [fplWindowDestroy()](Window-functions-for-a-given-window#gac2e2acb7641053d6d67be81828d8d9a0)
> .
> 
> [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd)
> destroys all additional windows that are still open.

The main window cannot be destroyed with
> 
> [fplWindowDestroy()](Window-functions-for-a-given-window#gac2e2acb7641053d6d67be81828d8d9a0)
> , use
> 
> [fplWindowShutdown()](Window-functions#ga6d8b16dd7710ccae49469df3fa49cbc2)
> to end the application.

A Multi function reports an unknown or destroyed handle as an error and returns false, zero or the unknown state instead of crashing.

The event and expose callbacks in
> 
> [fplWindowSettings::callbacks](fplWindowSettings-Struct-Reference#a9e86b62bb8a5aff5081a8183ccd884c3)
> belong to their window, every window calls the callbacks of its own settings.

# <a name="section_category_window_multi_events"></a> Events of a window

All windows share one event queue, so the main loop stays the same: [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6) and [fplPollEvent()](Window-events#ga108ef32f7257fb7f7def9104e14a30d7) deliver the events of every window.

The field [fplEvent::windowHandle](fplEvent-Struct-Reference#acd0e2467912bd54a1c2f913a8e2fde18) tells the window an event belongs to. Gamepad events have no window, their handle is null.

```c
 *mainWindow = ();
while (()) {
     ev;
    while ((&ev)) {
        if (ev. == toolWindow) {
            // ... An event of the tool window
        } else if (ev. == mainWindow) {
            // ... An event of the main window
        }
    }
}
```

> **Note:** Only compare the handle of an event: an event that is still in the queue can belong to a window that was destroyed meanwhile. After
> 
> [fplWindowDestroy()](Window-functions-for-a-given-window#gac2e2acb7641053d6d67be81828d8d9a0)
> no new event of that window comes.

# <a name="section_category_window_multi_close"></a> Closing a window

Closing the main window ends the application as before, [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6) returns false.

Closing an additional window (the close button or Alt+F4) destroys nothing: the window pushes a [fplWindowEventType_Closed](Window-events#gga0d4a534f85008142221408df6d0f7ffeaaf79397cc2097d1726384dfd3214ff33) event with its handle, and [fplWindowIsRunningMulti()](Window-functions-for-a-given-window#gae7040bd33cf8fcc1c95147fff466a583) returns false from then on.

The application decides whether it destroys the window or keeps it.

```c
bool isToolWindowClosed = ev. ==  && ev.window. ==  && ev. == toolWindow;
if (isToolWindowClosed) {
    (toolWindow);
    toolWindow = ;
}
```

# <a name="section_category_window_multi_position"></a> Placing windows next to each other

[fplWindowGetPositionMulti()](Window-functions-for-a-given-window#ga25bb492bf1910a20131a1a0475212499) and [fplWindowSetPositionMulti()](Window-functions-for-a-given-window#gaf12539349afa48d71bb16693711500a8) work with the position of the frame, like [fplGetWindowPosition()](Window-functions#gac6fe78abd4453e7649cf6c6cdde088f3).

To place a window relative to the content of another one, use the position of the client area: [fplWindowGetClientPositionMulti()](Window-functions-for-a-given-window#gab4ceee28d4f5569e5bd43078d88005a8) and [fplWindowSetClientPositionMulti()](Window-functions-for-a-given-window#gaed2f962f22b3288f954f4d14bb3b440c) work in screen coordinates without the frame and the title bar of the system.

The position of a mouse event plus the client position of its window is the position of the cursor on the screen, for example for a user interface that moves its panels into windows of their own (like the viewports of Dear ImGui, see the demo FPL_ImGuiMultiWindow).

```c
const int32_t toolWindowGap = 10;

// Puts the tool window right of the client area of the main window
 mainClientPosition;
 mainClientSize;
if ((mainWindow, &mainClientPosition) && (mainWindow, &mainClientSize)) {
    int32_t toolClientLeft = mainClientPosition. + (int32_t)mainClientSize. + toolWindowGap;
    (toolWindow, toolClientLeft, mainClientPosition.);
}
```

> **Note:** A window that starts hidden (
> 
> [fplWindowSettings::initialVisibility](fplWindowSettings-Struct-Reference#a4907c1d32bf89a6b644e9137ed8224a0)
> ) gets its position before it is shown: the move does not show it, and it appears at that position.

# <a name="section_category_window_multi_parent"></a> Keeping a window in front of another

A window that is shown without the focus ([fplWindowSettings::isFocusedOnStart](fplWindowSettings-Struct-Reference#ad3cc7f802ae9f22e93b94b3d87ae6824)) may appear behind the active window, KWin for example puts it there.

[fplWindowSetParentMulti()](Window-functions-for-a-given-window#ga04b43bba5e37457ed3f3d8b2bbaab10d) gives an additional window a parent, the window then always stays in front of it. Set the parent before the window is shown, so it appears in front right away.

```c
// The tool window stays in front of the main window, also while the main window has the focus
(toolWindow, mainWindow);
```

> **Note:** \[Win32\] The parent is the owner of the window, the window is minimized and restored together with its parent.

\[X11\] The parent is set as WM_TRANSIENT_FOR and the window becomes a utility window (_NET_WM_WINDOW_TYPE_UTILITY), so window managers like KWin show and close it without a fade animation, like a Win32 owned window. How the window manager shows such a window otherwise (for example in the taskbar) is up to it.

Destroying the parent removes it from its children, they stay open without a parent.

# <a name="section_category_window_multi_opengl"></a> Rendering with OpenGL

With the OpenGL video backend all windows share the rendering context of the main window, so textures, buffers and shaders are available in every window.

[fplVideoMakeCurrentMulti()](Video-functions#gab265265c6eb3ecebace7f031047d62a7) selects the window the rendering goes into, [fplVideoFlipMulti()](Video-functions#ga2601ee78dbaec117dbbc90b9ffe4db00) presents the frame of a window.

Each window has its own size, so set the viewport from [fplWindowGetSizeMulti()](Window-functions-for-a-given-window#gafab60d9236f65af1caca13cb35c6ab00) after switching.

```c
// The additional windows first
(toolWindow);
RenderToolWindow();
(toolWindow);

// The main window last, its flip waits for the vertical synchronisation
(mainWindow);
RenderMainWindow();
();
```

> **Note:** Only the main window waits for the vertical synchronisation (
> 
> [fplVideoSettings.isVSync](fplVideoSettings-Struct-Reference#acad8f18965664f22a462a3f4b2e836e7)
> ), the additional windows never do. Otherwise every window would wait for its own refresh and three windows would get a third of the frame rate. Render the main window last, so its flip paces the whole frame.

A window keeps what was rendered into it until its flip, also when another window is made current in between. So all windows can be rendered first and flipped afterwards, like Dear ImGui does with its viewports. \[GLX\] Every window draws into a GLXWindow for that, Mesa drops the back buffer of a plain X window that is no longer current.

Destroying the window that is current makes the main window current again.

[fplVideoGetSurfaceMulti()](Video-functions#gaf41b5fc7d26ecf928451589aa2287185)
> gives the video surface of a window, with the handles of that window and the rendering context of the main window.

# <a name="section_category_window_multi_software"></a> Rendering with the software backend

With the software video backend every window has its own backbuffer: [fplVideoGetBackBufferMulti()](Video-functions#ga9c8faf3126212b304a2eea5b022a0234) gives it, [fplVideoFlipMulti()](Video-functions#ga2601ee78dbaec117dbbc90b9ffe4db00) shows it in its window.

The backbuffer starts with the background color of the window ([fplWindowSettings::background](fplWindowSettings-Struct-Reference#a91992a135aaf636519deceeb43b1dcee)). With [fplVideoSettings::isAutoSize](fplVideoSettings-Struct-Reference#aca6ae78da02fcfa22211f4d99f7cd28a) it follows the size of its window, [fplVideoResizeBackBufferMulti()](Video-functions#ga4b515ffed6047680f146814b8e94e6a1) resizes it by hand.

```c
const uint32_t toolColor = 0xFF2040C0;

 *toolBackBuffer = (toolWindow);
if (toolBackBuffer != ) {
    for (uint32_t y = 0; y < toolBackBuffer->; ++y) {
        uint32_t *row = (uint32_t *)((uint8_t *)toolBackBuffer-> + y * toolBackBuffer->);
        for (uint32_t x = 0; x < toolBackBuffer->; ++x) {
            row[x] = toolColor;
        }
    }
    (toolWindow);
}
```

> **Note:** A resize builds the backbuffer anew, so get it again after
> 
> [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6)
> or
> 
> [fplPollEvent()](Window-events#ga108ef32f7257fb7f7def9104e14a30d7)
> instead of keeping the pointer.

[fplVideoMakeCurrentMulti()](Video-functions#gab265265c6eb3ecebace7f031047d62a7)
> does nothing with the software backend, every window draws its own backbuffer.

# <a name="section_category_window_multi_vulkan"></a> Rendering with Vulkan

With the Vulkan video backend every window has its own surface (VkSurfaceKHR), all surfaces belong to the instance of the main window.

[fplVideoGetSurfaceMulti()](Video-functions#gaf41b5fc7d26ecf928451589aa2287185) gives the surface of a window, the application creates a swap chain per window and presents by itself.

```c
const  *toolSurface = (toolWindow);
VkSurfaceKHR toolSurfaceHandle = (VkSurfaceKHR)toolSurface->.;
VkSwapchainKHR toolSwapchain = CreateSwapchain(toolSurfaceHandle);
// ... Present into the tool window with vkQueuePresentKHR()

// The swap chain goes first (vkDestroySwapchainKHR), the window destroys its surface
DestroySwapchain(toolSwapchain);
(toolWindow);
```

> **Note:** The surface of an additional window is destroyed with the window. Destroy its swap chain before
> 
> [fplWindowDestroy()](Window-functions-for-a-given-window#gac2e2acb7641053d6d67be81828d8d9a0)
> , also when the window was closed.

[fplVideoMakeCurrentMulti()](Video-functions#gab265265c6eb3ecebace7f031047d62a7)
> and
> 
> [fplVideoFlipMulti()](Video-functions#ga2601ee78dbaec117dbbc90b9ffe4db00)
> do nothing with Vulkan, the application presents with vkQueuePresentKHR().

# <a name="section_category_window_multi_limits"></a> Limitations

- The mouse grab, the relative mouse mode, the keyboard grab and the cursor warp are only available for the main window.
- [fplPollMouseState()](Input-types-and-functions#ga40c1f514d32cd8738da11c44e77f4710) reports the cursor position relative to the main window, also while the cursor is over another window. The mouse events carry the position inside their own window.
- The settings for the screen saver and the monitor power apply to the whole application, they are taken from the main window.
- All windows belong to the main thread, like every window function.
- There are no child windows and no windows owned by another window (dialogs).

# <a name="section_category_window_multi_example"></a> Example

A main window and a tool window, both drawing with legacy OpenGL. Closing the tool window destroys it, closing the main window ends the program.

The demo FPL_MultiWindow shows more: creating windows at runtime, the events of every window and a rotating quad per window.

```c
#define FPL_IMPLEMENTATION
#include "final_platform_layer.h"

// You have to include GL.h yourself or use any other OpenGL loader you want.
#include <GL/gl.h>

static const float mainWindowColor[3] = { 0.39f, 0.58f, 0.93f };
static const float toolWindowColor[3] = { 0.63f, 0.16f, 0.16f };

static void RenderWindow( *window, const float color[3]) {
    bool isCurrent = (window);
     size;
    bool hasSize = (window, &size);
    if (isCurrent && hasSize) {
        glViewport(0, 0, (GLsizei)size., (GLsizei)size.);
        glClearColor(color[0], color[1], color[2], 1.0f);
        glClear(GL_COLOR_BUFFER_BIT);
        (window);
    }
}

int main(int argc, char **argv) {
     settings = ();
    settings.. = ;
    settings.... = ;
    if (!(, &settings)) {
        return(-1);
    }
     *mainWindow = ();
     *toolWindow = ();
    while (()) {
         ev;
        while ((&ev)) {
            bool isToolWindowClosed = ev. ==  && ev.window. ==  && ev. == toolWindow;
            if (isToolWindowClosed) {
                (toolWindow);
                toolWindow = ;
            }
        }
        if (toolWindow != ) {
            RenderWindow(toolWindow, toolWindowColor);
        }
        RenderWindow(mainWindow, mainWindowColor);
    }
    ();
    return(0);
}
```
