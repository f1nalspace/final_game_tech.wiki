### Table of Contents

- [Initialize Vulkan](#section_category_video_vulkan_init)
- [Create a Vulkan Instance and a Surface](#section_category_video_vulkan_init_full)
  - [Fill in the application, engine and api versions](#subsection_category_video_vulkan_init_full_versions)
  - [Choose a Vulkan validation mode](#subsection_category_video_vulkan_init_full_validationmode)
- [Create a Vulkan Surface from an existing Instance](#section_category_video_vulkan_init_surfaceonly)
- [Vulkan Usage](#section_category_video_vulkan_usage)
- [Memory Allocator](#section_category_video_vulkan_allocator)

# <a name="section_category_video_vulkan_init"></a> Initialize Vulkan

Initializing Vulkan is different than initializing other graphics APIs such as OpenGL, but FPL helps you in the first steps.

The very first thing you need is a Vulkan Instance ([VkInstance](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkInstance.html)).

Secondly you require a Vulkan Surface ([VkSurfaceKHR](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkSurfaceKHR.html)) to present the graphical result to the screen.

FPL can create the Instance and the Surface for you.

The surface creation is mandatory, but an existing instance can optionally be passed to the [fplSettings](fplSettings-Struct-Reference) structure if needed.

- [Create a Vulkan Instance and a Surface](#section_category_video_vulkan_init_full)
- [Create a Vulkan Surface from an existing Instance](#section_category_video_vulkan_init_surfaceonly)

# <a name="section_category_video_vulkan_init_full"></a> Create a Vulkan Instance and a Surface

First you have to create a [fplSettings](fplSettings-Struct-Reference) structure and initialize it with default settings using [fplSetDefaultSettings()](Settings-Configurations#gac8ccc0c564c5f377fe8bc11de5a559f0).

Second you set the [fplVideoSettings::backend](fplVideoSettings-Struct-Reference#a78affe246b3287731225e801237cc25d) to [fplVideoBackendType_Vulkan](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927a2b3e5792b36f36fc0c9e10f71586664f) .

We can reference the [fplVulkanSettings](fplVulkanSettings-Struct-Reference) type stored in [fplGraphicsApiSettings::vulkan](fplGraphicsApiSettings-Struct-Reference#aa058e729c389317f8839f718e1c03543) for convenience usage later.

```c
 settings;
(&settings);

// Reference of the video settings
 *videoSettings = &settings.;

// Forcing the video backend to Vulkan
videoSettings-> = ;

// Reference of the vulkan settings for later usage
 *vulkanSettings = &videoSettings..;
```

## <a name="subsection_category_video_vulkan_init_full_versions"></a> Fill in the application, engine and api versions

```c
 *vulkanSettings = &videoSettings..;

vulkanSettings-> = "The name of your application";
vulkanSettings-> = (, "1.0.0", "1", "0", "0"); // Version of your application

vulkanSettings-> = "The name of your engine";
vulkanSettings-> = (, "1.0.0", "1", "0", "0"); // Version of your engine

vulkanSettings-> = (, "1.1.0", "1", "1", "0"); // Preferred Vulkan API version (should be greater or equal than 1.1.0)
```

## <a name="subsection_category_video_vulkan_init_full_validationmode"></a> Choose a Vulkan validation mode

```c
static void VulkanValidationLayerCallback(void *userData, const char *message, const VkDebugUtilsMessageSeverityFlagBitsEXT messageSeverity, const VkDebugUtilsMessageTypeFlagsEXT messageType, const VkDebugUtilsMessengerCallbackDataEXT *debugUtilsMessengerCallbackData) {
    ("Vulkan Validation: %s\n", message);
}

 *vulkanSettings = &videoSettings..;

vulkanSettings-> = ; // Do not use the Vulkan Validation Layer as an instance extension

// or
vulkanSettings-> = fplVulkanValidationLayerMode_Logging; // Enable Vulkan Validation Layer as an instance extension and log everything to FPL directly, using the FPL logging system

// or
vulkanSettings-> = fplVulkanValidationLayerMode_User; // Enable Vulkan Validation Layer as an instance extension and let the user handle the logging
vulkanSettings-> = VulkanValidationLayerCallback; // The user callback
vulkanSettings-> = (void *)YourUserData; // The user data passed to the callback
```

Continue with [Vulkan Usage](#section_category_video_vulkan_usage)

# <a name="section_category_video_vulkan_init_surfaceonly"></a> Create a Vulkan Surface from an existing Instance

If you already have a Vulkan Instance (VkInstance), you can simply pass that to the [fplVulkanSettings::instanceHandle](fplVulkanSettings-Struct-Reference#a708f1c04a3683b747a9bf8f427dda1d3) field and initialize FPL with [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383):

```c
VkInstance yourVulkanInstance;

 *vulkanSettings = &videoSettings..;

vulkanSettings->instance = yourVulkanInstance; // Pass in your vulkan instance to FPL

if ((, &settings)) {
    // ... Vulkan Surface is created now and ready to use
}
```

Continue with [Vulkan Usage](#section_category_video_vulkan_usage)

# <a name="section_category_video_vulkan_usage"></a> Vulkan Usage

After you have created a Vulkan Instance and a Surface, you can query it by calling [fplGetVideoSurface()](Video-functions#ga27e4503e1559cd73ef2db8beea30c629) directly after [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383):

```c
if ((, &settings)) {
    // Get video surface
    const  *surface = ();
    (surface != );

    // Get the VkInstance and VkSurfaceKHR
    VkInstance instanceHandle = (VkInstance)surface->.instanceHandle;
    VkSurfaceKHR surfaceHandle = (VkSurfaceKHR)surface->vulkan.surfaceKHR;
    (instanceHandle != VK_NULL_HANDLE);
    (surfaceHandle != VK_NULL_HANDLE);

    // ... continue the Vulkan initialization process
}
```

After that, the typical Vulkan process continues:

- Finding the physical device ([VkPhysicalDevice](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkPhysicalDevice.html))
- Creating a logical device ([VkDevice](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkDevice.html))
- Find the right queue families, surface formats, frame buffer formats, etc.
- Creating a [VkSwapChainKHR](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkSwapchainKHR.html) with [VkImageView](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkImageView.html), etc.
- Creating the full pipeline with [VkCommandPool](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkCommandPool.html), [VkCommandBuffer](https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VkCommandBuffer.html), etc.

See the FPL_Vulkan demo for more details or learn more about Vulkan: [Vulkan-Tutorials](https://vulkan-tutorial.com/)

# <a name="section_category_video_vulkan_allocator"></a> Memory Allocator

If you have an existing memory allocator for Vulkan, you can pass that to FPL before calling [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383):

```c
VkAllocationCallbacks *yourMemoryAllocator;

 *vulkanSettings = &videoSettings..;

vulkanSettings-> = (void *)yourMemoryAllocator; // Pass in your memory allocator
```
