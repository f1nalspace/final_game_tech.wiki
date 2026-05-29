### Table of Contents

- [Default initialization](#section_category_audio_multichannel_default_init)
- [Setting an Audio Channel Layout](#section_category_audio_multichannel_layout)
- [Channel Mapping](#section_category_audio_multichannel_mapping)

# <a name="section_category_audio_multichannel_default_init"></a> Default initialization

By default you don't have to setup anything in FPL, if your audio device supports multiple channels you can get the [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55) and the number of channels from the [fplAudioFormat](fplAudioFormat-Struct-Reference).

```c
 settings;
(&settings);

if ((, &settings)) {
    // ... your code here
}
```

# <a name="section_category_audio_multichannel_layout"></a> Setting an Audio Channel Layout

By default, FPL uses the native audio channel layout for your default sound device, but you can overwrite it by setting the [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55) in the [fplAudioSettings](fplAudioSettings-Struct-Reference) structure:

```c
 settings;
(&settings);
 &audioSettings = settings.;

// Forcing to use a 5.1 audio channel layout with 6 channels
audioSettings.layout = ;

// Or you can set the number of channels to 6 for 5.1 as well
audioSettings.channels = 6;

if ((, &settings)) {
    // ... your code here
}
```

> **Note:** You have to call
> 
> [fplGetAudioChannelMap()](Audio-functions#gac1e12ff6e2af667060455560e538dc9b)
> to get the actual audio channel mapping table, which maps each audio channel to a
> 
> [fplAudioChannelType](Settings-Configurations#gac3aeb4837a20dbe686852ec9d2aeddc1)
> .

# <a name="section_category_audio_multichannel_mapping"></a> Channel Mapping

A channel map is a table of channel indices to a [fplAudioChannelType](Settings-Configurations#gac3aeb4837a20dbe686852ec9d2aeddc1).

If you have a [fplAudioChannelLayout_Stereo](Settings-Configurations#ggaf850039ce502362733468fea366cda55a9d2ace0906c630ddea031217ee024542) or even [fplAudioChannelLayout_Mono](Settings-Configurations#ggaf850039ce502362733468fea366cda55ae44af13773ac15c4500c199ffe13c586), you can simply use the default indices (0|1) or just zero for mono.

As soon as you have more than two channels, you have to get the [fplAudioChannelMap](fplAudioChannelMap-Struct-Reference) from the current audio backend and map your source channel indices. You can get the current [fplAudioChannelMap](fplAudioChannelMap-Struct-Reference) by calling [fplGetAudioChannelMap()](Audio-functions#gac1e12ff6e2af667060455560e538dc9b).

This must be called, after the audio system has been initialized, either after [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) or after [fplAudioInit()](Audio-functions#ga1d4338cd2acf0927914a44279d51a830).

```c
 channelMap = ;
if ((&channelMap)) {
    // Do your own channel mapping from your source samples
}
```
