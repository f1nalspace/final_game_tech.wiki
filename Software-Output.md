### Table of Contents

- [Initialize a software backbuffer](#section_category_video_software_init)
- [Usage](#section_category_video_software_usage)
  - [Presenting your frame](#subsection_category_video_software_present)
  - [Drawing](#subsection_category_video_software_drawing)
  - [Limiting the output rectangle (Stretching vs non-stretched)](#subsection_category_video_software_outrect)
  - [Resizing the backbuffer](#subsection_category_video_software_resize)
- [Notes](#section_category_video_software_notes)

# <a name="section_category_video_software_init"></a> Initialize a software backbuffer

To initialize software rendering output, you simply set the [fplInitFlags_Video](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4) flag in the [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) call and change the video backend type to [fplVideoBackendType_Software](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52).

Call [fplGetVideoBackBuffer()](Video-functions#ga0881fc916d85aa12015534745b57b8d7) to get access to the pixel data.

```c
 settings;
(&settings);
 &videoSettings = settings.;

// Forcing the video backend to be software
videoSettings. = ;

if ((, &settings)) {
    // Video software backbuffer is ready
     *videoBackBuffer = ();
}
```

# <a name="section_category_video_software_usage"></a> Usage

To use the software backbuffer you simply access the [fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference) from the [fplGetVideoBackBuffer()](Video-functions#ga0881fc916d85aa12015534745b57b8d7) function and update the pixels as needed.

## <a name="subsection_category_video_software_present"></a> Presenting your frame

Call [fplVideoFlip()](Video-functions#ga19b956f108b9647b293a6366b0d8b63f) to draw the pixels from the backbuffer to the window.

It is recommended to call this after each draw call of your frame at the end of the main-loop.

## <a name="subsection_category_video_software_drawing"></a> Drawing

Drawing is done by manually changing the pixels in the [fplVideoBackBuffer::pixels](fplVideoBackBuffer-Struct-Reference#a0da0b36e81ef2f07b1bdb15d3db3d889) field.

Each pixel is stored as 32-bit with 4 RGBA components in little-endian (AA BB GG RR).

Lines are stored in top-down order - meaning that position "0" in the [fplVideoBackBuffer::pixels](fplVideoBackBuffer-Struct-Reference#a0da0b36e81ef2f07b1bdb15d3db3d889) field is always the top-left corner of the bitmap!

To calculate the actual position for the current line, you simply multiply your Y-Index with the [fplVideoBackBuffer::lineWidth](fplVideoBackBuffer-Struct-Reference#a791659e290749dff8832e013f169388f) field.

**Example (Filling all pixels to purple):**

```c
 *backBuffer = ();
for (uint32_t y = 0; y < backBuffer->; ++y) {
    uint32_t *p = (uint32_t *)((uint8_t *)backBuffer-> + y * backBuffer->);
    for (uint32_t x = 0; x < backBuffer->; ++x) {
        uint32_t color = 0xFFFF00FF;
         *p++ = color;
    }
}
```

## <a name="subsection_category_video_software_outrect"></a> Limiting the output rectangle (Stretching vs non-stretched)

To force the pixels to be shown in a fixed rectangle you simply enable the [fplVideoBackBuffer::useOutputRect](fplVideoBackBuffer-Struct-Reference#ae6fbf7420942138ff72778d66200b025) field and update the [fplVideoBackBuffer::outputRect](fplVideoBackBuffer-Struct-Reference#a2cdfb547892b1922103ecc4badc177f8) as needed.

This mimics a "viewport" which is similar to OpenGL's glViewport().

If you don't use this feature all pixels are fully stretched to the current window area always!

> **Note:** This viewport should not be greater than the actual window area dimension!

**Example (Resize window event):**

```c
static  ComputeLetterbox(int windowWidth, int windowHeight, int backWidth, int backHeight) {
    return {};
}
 *backBuffer = ();
backBuffer-> = true;
while (()) {
     ev;
    while ((&ev)) {
        if (ev. == ) {
            if (ev.window. == ) {
                 newRect = ComputeLetterbox(ev.window.width, ev.window.height, backBuffer->, backBuffer->); // ... Compute new rectangle here (Letterbox or something)
                backBuffer-> = newRect;
            }
        }
    }

    // ... Modify the pixels here (Draw call)

    ();
}
```

**Example (Always before the draw call):**

```c
 *backBuffer = ();
backBuffer-> = true;
while (()) {
     ev;
    while ((ev)) {}

     windowArea = ();
     newRect = ComputeLetterbox(windowArea, backBuffer->, backBuffer->); // ... Compute new rectangle here (Letterbox or something)
    backBuffer-> = newRect;

    // ... Modify the pixels here (Draw call)

    ();
}
```

## <a name="subsection_category_video_software_resize"></a> Resizing the backbuffer

By default, the video backbuffer is automatically resized when the dimension of the window area changes.

If you want to manually do this, you disable this feature in the [fplVideoSettings::isAutoSize](fplVideoSettings-Struct-Reference#aca6ae78da02fcfa22211f4d99f7cd28a) field - in the [fplSettings::video](fplSettings-Struct-Reference#af107f19d489a9b6c9b03a5534ea7a187) configuration section.

Call [fplResizeVideoBackBuffer()](Video-functions#gaae39d2ae39ba2f7e8004a87cc88c2221) with a new width and height as an argument, to force the backbuffer to be resized to the new dimension.

> **Warning:** Do not call this method while you are modifying pixels!

# <a name="section_category_video_software_notes"></a> Notes

- There are no software rendering functions built-in! If you want to draw a circle for example, you have to roll your own drawCircle() function - which may use Bresenham as its base or something.
- Vertical synchronization is not supported for software video backends!
