# Manual Audio Initialization

### Table of Contents

- [Overview](#section_category_audio_manual_overview)

# <a name="section_category_audio_manual_overview"></a> Overview

If you want to initialize and release the audio system yourself, you can call [fplAudioInit()](group___audio#ga1d4338cd2acf0927914a44279d51a830) and [fplAudioRelease()](group___audio#ga72dd4eb3df0a0ce2a1028c75813b28c6) respectively.

In addition you can set [fplAudioSettings::manualLoad](structfpl_audio_settings#a92b7de4c2ecb5149c5636458b345c921) to true, so that [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) won't do any audio backend initialization.

```c
 audioSettings;
fplDefaultAudioSettings(&audioSettings);

 settings = ;
fplDefaultSettings(&settings);
settings.. = true;

const char *newMediaFilePath = ;

// Initialize
if ((, &settings)) {

    // Main loop
    bool isAppRunning = true;
    while (isAppRunning) {

        // Use case: Loading media file from a request
        MediaFormat mediaFormat = ;
        if (newMediaFilePath !=  && MyMediaLoad(newMediaFilePath, &mediaFormat)) {
             newAudioSettings;
            fplDefaultAudioSettings(&newAudioSettings);
            newAudioSettings.channels = mediaFormat.channels;
            newAudioSettings.format = mediaFormat.type;
            newAudioSettings.sampleRate = mediaFormat.sampleRate;

            // Manual initialize the audio system
             resultType = (&newAudioSettings);
            if (resultType != newAudioSettings_Success) {
                // Handle error
                // No need to stop or release the audio system, this is done automatically
            } else {
                // Success, you can start the playback now
                ();
            }
        }

    }

    // Manually release the audio system
    ();

    // Release the platform
    ();
}
```

> **Warning:** Do not remove the
> 
> [fplInitFlags_Audio](group___settings#gga293c13e9c1e86f845da8815f01cc254da101d3d98948fd70f2ed649f1654afda8)
> from
> 
> [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383)
> , otherwise the audio system initialization in
> 
> [fplAudioInit()](group___audio#ga1d4338cd2acf0927914a44279d51a830)
> will always fail!
