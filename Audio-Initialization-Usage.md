### Table of Contents

- [Default initialization](#section_category_audio_general_default_init)
  - [Setting the client callback](#subsection_category_audio_general_default_init_clientcallback)
- [Custom Settings](#section_category_audio_general_custom_init)
- [Choosing the audio backend](#section_category_audio_general_choosing_driver)
- [Automatic play/stop of audio samples playback](#section_category_audio_general_autoplay)
- [Manual play/stop of audio samples playback](#section_category_audio_general_manualplay)
- [Notes](#section_category_audio_general_notes)

# <a name="section_category_audio_general_default_init"></a> Default initialization

To initialize audio playback with default settings, you have to include the [fplInitFlags_Audio](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da101d3d98948fd70f2ed649f1654afda8) flag in the [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) call and ensure that audio is not disabled by a preprocessor directive **FPL_NO_AUDIO**.

```c
 settings;
(&settings);

if ((, &settings)) {
    // ... your code here
}
```

## <a name="subsection_category_audio_general_default_init_clientcallback"></a> Setting the client callback

Next is to specify the client user callback which gets invoked regularly when the audio device requires new samples to play.

This [client callback](Settings-Configurations#ga28906cd41149ce74fbbffa31ab3ff2f2) can be set up in the [fplAudioSettings::clientReadCallback](fplAudioSettings-Struct-Reference#a90466243b315f6d9ea43b7bf2f23034a) field from the [fplSettings::audio](fplSettings-Struct-Reference#a930b054988c05c2fe13271dc94f75d9f) or changed by calling [fplSetAudioClientReadCallback()](Audio-functions#gaf56fde1b34be60096f36d479a437a70b) :

```c
static uint32_t MyAudioPlaybackCallback(const  *nativeFormat, const uint32_t frameCount, void *outputSamples, void *userData) {
    // ... Fill audio frames here
}

 settings;
(&settings);
 *audioSettings = &settings->;
audioSettings. = MyAudioPlaybackCallback;
audioSettings. = // ... pointer to some user data
if ((, &settings)) {
    // ... your code here
}
```

> **Note:** This step must be done before you can start playing the audio!

You can specify a user data pointer that gets passed to the client callback as well.

# <a name="section_category_audio_general_custom_init"></a> Custom Settings

You can change several audio settings (Sample rate, Number of Channels, Format, Channel layout, etc.) before initializing the audio playback like this:

```c
 settings;
(&settings);
 &audioSettings = settings.;
audioSettings. = MyAudioPlaybackCallback;
audioSettings.userData = // ... pointer to some user data
 &audioDeviceFormat = audioSettings.deviceFormat;
audioDeviceFormat. = 48000;
audioDeviceFormat. = 2;
audioDeviceFormat.layout = ;
audioDeviceFormat. = ;
if ((, &settings)) {
    // ... your code here
}
```

> **Note:** Please see the
> 
> [Notes](#section_category_audio_general_notes)
> for possible limitations!

If the
> 
> [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55)
> does not match the number of channels, the layout are automatically detected by the number of channels.

# <a name="section_category_audio_general_choosing_driver"></a> Choosing the audio backend

By default, FPL uses the first available audio backend which is supported on your platform.

If you want to force FPL to use a certain audio backend, you can do this by changing the [fplAudioSettings::backend](fplAudioSettings-Struct-Reference#ace4c53acc04e27c6672421e28aef3ae8) field in the [fplAudioSettings](fplAudioSettings-Struct-Reference) structure:

```c
 settings;
(&settings);
 &audioSettings = settings.;

// Forcing to use the DirectSound audio backend
audioSettings. = ;

if ((, &settings)) {
    // ... your code here
}
```

It is recommended to use the default [fplAudioBackendType_Auto](Settings-Configurations#ggac41feaa9de380bc3fff766c37c62579caaac3c0b2fa5aa8562e9c92bad3c42bea) which tries all audio backends until a suitable is found.

> **Warning:** If your platform/system does not support the desired backend, the audio and platform initialization will fail!

# <a name="section_category_audio_general_autoplay"></a> Automatic play/stop of audio samples playback

By default, FPL starts the playback of audio samples automatically, but only when [fplAudioSettings::clientReadCallback](fplAudioSettings-Struct-Reference#a90466243b315f6d9ea43b7bf2f23034a) was set!

Also audio playback will be stopped when [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd) is called as well.

You can disable this behavior by changing the fields [fplAudioSettings::startAuto](fplAudioSettings-Struct-Reference#a5a2ee5890f2da43b7477ac0aa45671a1) and [fplAudioSettings.stopAuto](fplAudioSettings-Struct-Reference#a9efc8059b1474ac169ab8d4b4d7ef774) in the [fplAudioSettings](fplAudioSettings-Struct-Reference) configuration respectively.

# <a name="section_category_audio_general_manualplay"></a> Manual play/stop of audio samples playback

For manual control of start/stop playback of audio samples use the following functions:

- [fplPlayAudio()](Audio-functions#ga08f9e8ab8d25b248d68f9c70e6cb98ae) to start requesting and play audio samples.
- [fplStopAudio()](Audio-functions#ga1bc2b1b638290461a1099127af9023a4) to stop the audio playback.

> **Warning:** Please ensure that
> 
> [fplStopAudio()](Audio-functions#ga1bc2b1b638290461a1099127af9023a4)
> is called before
> 
> [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd)
> always!

# <a name="section_category_audio_general_notes"></a> Notes

There is no guarantee that you get the desired audio format you specified back!

You should always check the [nativeAudioFormat](fplAudioFormat-Struct-Reference) in your client callback and convert/write the correct samples the audio device expects!

For more details see the page: [Audio Samples Writing](Audio-Samples-Writing)

If needed you can use [fplSetDefaultAudioSettings()](Settings-Configurations#ga0bc08cbbebed2aa35381f4701db29e24) to fill in just the default video settings inside the [fplAudioSettings](fplAudioSettings-Struct-Reference) structure.
