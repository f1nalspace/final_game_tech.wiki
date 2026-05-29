### Table of Contents

- [Overview](#section_category_audio_writesamples_overview)
- [Useful functions](#section_category_audio_writesamples_functions)
- [Writing 16-bit signed integer samples](#section_category_audio_writesamples_s16)
- [Important Notes](#section_category_audio_writesamples_notes)

# <a name="section_category_audio_writesamples_overview"></a> Overview

To write audio samples in the audio client callback, you have to know the following parameters:

- Target format (S16, S24, F32, etc.)
- Target number of channels (1 = Mono, 2 = Stereo, 4 = Quad or Surround, 6 = 5.1 etc.)
- Target sample rate (22050, 44100 Hz, 48000 Hz, etc.)
- Number of audio frames required
- If your sound device uses more than two channels, you have to call [fplGetAudioChannelMap()](Audio-functions#gac1e12ff6e2af667060455560e538dc9b) to get the channel mapping for each audio channel.

All this information is provided by the [fpl_audio_client_read_callback](Settings-Configurations#ga28906cd41149ce74fbbffa31ab3ff2f2) callback function.

The required format is stored as an argument to your call, see [fplAudioFormat](fplAudioFormat-Struct-Reference) or call [fplGetAudioHardwareFormat()](Audio-functions#gab642e09b9bb48ca5ca6875ab2df9deac) to get this information before the audio playback is started.

# <a name="section_category_audio_writesamples_functions"></a> Useful functions

To help with sample computation there are several functions available:

- [fplGetAudioHardwareFormat()](Audio-functions#gab642e09b9bb48ca5ca6875ab2df9deac)
- [fplGetAudioBufferSizeInFrames()](Audio-functions#ga794e34d88baa9bc19e438a217bf973b3)
- [fplGetAudioBufferSizeInMilliseconds()](Audio-functions#ga7f3b9971a6cb511fbe03183f63b44910)
- [fplGetAudioBackendName()](Audio-functions#ga652362ee93ebc657c9716e848a443597)
- [fplGetAudioFormatName()](Audio-functions#ga289529782e3d1d763ea80aa396eb3829)
- [fplGetAudioSampleSizeInBytes()](Audio-functions#ga70401cfebfae6c209496b3e418de4708)
- [fplGetAudioFrameSizeInBytes()](Audio-functions#ga475cbfc0e46a56c2e6784e2d7ffebe54)
- [fplGetAudioBufferSizeInBytes()](Audio-functions#gade2005d6cc275d2bdf33ad9613f796c3)

# <a name="section_category_audio_writesamples_s16"></a> Writing 16-bit signed integer samples

```c
static uint32_t MyAudioPlaybackCallback(const  *nativeFormat, const uint32_t frameCount, void *outputSamples, void *userData) {
    uint32_t result = 0;
    if (nativeFormat-> == ) {
        int16_t *outSamples = (int16_t *)outputSamples;
        for (uint32_t frameIndex = 0; frameIndex < frameCount; ++frameIndex) {
            for (uint32_t channelIndex = 0; channelIndex < nativeFormat->; ++channelIndex) {
                 *outSamples++ = // ... Getting a sample for the current frame/channel
                ++result;
            }
        }
    } else {
        // ... handle other formats here
    }
    return result;
}
```

# <a name="section_category_audio_writesamples_notes"></a> Important Notes

> **Note:** FPL does not provide any functionality for doing any kind of DSP or format conversion!

You are responsible for filling out the samples in the correct format your audio device expects!

Respect the audio channel map, otherwise samples may be played back on the wrong speaker!
