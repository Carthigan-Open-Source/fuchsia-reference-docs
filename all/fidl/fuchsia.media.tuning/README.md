<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.media.tuning



## **PROTOCOLS**

## AudioTuner {#AudioTuner}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=93)*



### DeleteAudioDeviceProfile {#AudioTuner.DeleteAudioDeviceProfile}

<p>Deletes the current, tunable audio effects configuration and volume settings
for the given device.</p>


#### Request {#AudioTuner.DeleteAudioDeviceProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#AudioTuner.DeleteAudioDeviceProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetAudioDeviceProfile {#AudioTuner.GetAudioDeviceProfile}

<p>Provides the current, tunable audio effects configuration and
volume settings for the given device.</p>


#### Request {#AudioTuner.GetAudioDeviceProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#AudioTuner.GetAudioDeviceProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='#AudioDeviceTuningProfile'>AudioDeviceTuningProfile</a></code>
            </td>
        </tr></table>

### GetAvailableAudioEffects {#AudioTuner.GetAvailableAudioEffects}

<p>Provides names of audio effects classes available for tuning.</p>


#### Request {#AudioTuner.GetAvailableAudioEffects_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AudioTuner.GetAvailableAudioEffects_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>effects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioEffectType'>AudioEffectType</a>&gt;[16]</code>
            </td>
        </tr></table>

### GetDefaultAudioDeviceProfile {#AudioTuner.GetDefaultAudioDeviceProfile}

<p>Provides the device's current default audio effects configuration and
volume settings, which are read-only and unaffected by the audio tuner.</p>


#### Request {#AudioTuner.GetDefaultAudioDeviceProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#AudioTuner.GetDefaultAudioDeviceProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='#AudioDeviceTuningProfile'>AudioDeviceTuningProfile</a></code>
            </td>
        </tr></table>

### SetAudioDeviceProfile {#AudioTuner.SetAudioDeviceProfile}

<p>Updates the audio effects configuration and volume settings of the given
device with the provided profile.</p>


#### Request {#AudioTuner.SetAudioDeviceProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='#AudioDeviceTuningProfile'>AudioDeviceTuningProfile</a></code>
            </td>
        </tr></table>


#### Response {#AudioTuner.SetAudioDeviceProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAudioEffectConfig {#AudioTuner.SetAudioEffectConfig}

<p>Applies the provided <code>AudioEffectConfig</code> to the specified device's tuning profile in the media
pipeline.</p>
<p>A single audio effect class can be instantiated multiple times, with each instance
able to be applied to the same media pipeline.  The <code>AudioEffectConfig.instance_name</code> is scoped
to the specified device.</p>
<p>For example, two 'equalizer' effect instances named 'equalizer1' and 'equalizer2'
can be applied to the same media pipeline.</p>


#### Request {#AudioTuner.SetAudioEffectConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>effect</code></td>
            <td>
                <code><a class='link' href='#AudioEffectConfig'>AudioEffectConfig</a></code>
            </td>
        </tr></table>


#### Response {#AudioTuner.SetAudioEffectConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AudioMixGroup  {#AudioMixGroup data-text="AudioMixGroup"}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=65)*

<p>Audio effects configuration details applied to audio streams within
a device's media pipeline.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AudioMixGroup.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Identifier of the audio effects mix detailed in this object.</p>

</td>
            <td>No default</td>
        </tr><tr id="AudioMixGroup.loopback">
            <td><code>loopback</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the device profile is eligible for loopback capture.</p>

</td>
            <td>No default</td>
        </tr><tr id="AudioMixGroup.effects">
            <td><code>effects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioEffectConfig'>AudioEffectConfig</a>&gt;[16]</code>
            </td>
            <td><p>Audio effect configurations applied to the specified <code>streams</code>.</p>

</td>
            <td>No default</td>
        </tr><tr id="AudioMixGroup.inputs">
            <td><code>inputs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioMixGroup'>AudioMixGroup</a>&gt;[16]</code>
            </td>
            <td><p>Set of audio effect mixes, each of which consist of various effects configurations.</p>

</td>
            <td>No default</td>
        </tr><tr id="AudioMixGroup.streams">
            <td><code>streams</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StreamType'>StreamType</a>&gt;[8]</code>
            </td>
            <td><p>Names of the audio streams to which the <code>effects</code> are applied.</p>

</td>
            <td>No default</td>
        </tr><tr id="AudioMixGroup.output_rate">
            <td><code>output_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Framerate of the mix stage output, which can accommodate upsampling and downsampling.
A different rate may be chosen if the specified rate cannot be accommodated by hardware.</p>

</td>
            <td>No default</td>
        </tr><tr id="AudioMixGroup.output_channels">
            <td><code>output_channels</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Channelization of the mix stream output before any effects are applied; effects can apply
additional rechannelization.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Volume  {#Volume data-text="Volume"}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=56)*

<p>Association of a volume level with its decibel value.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Volume.level">
            <td><code>level</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Specific volume level identifier in the range [0.0, 1.0].</p>

</td>
            <td>No default</td>
        </tr><tr id="Volume.decibel">
            <td><code>decibel</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Decibel value of the associated volume level in the range [-120.0, 0.0].</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### StreamType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StreamType}
Type: <code>uint32</code>

*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=9)*

<p>Usage annotating the purpose of the stream that may be processed in tuning.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamType.RENDER_BACKGROUND">
            <td><code>RENDER_BACKGROUND</code></td>
            <td><code>0</code></td>
            <td><p>Stream is intended to be used for ambient or background renderer audio.</p>

</td>
        </tr><tr id="StreamType.RENDER_MEDIA">
            <td><code>RENDER_MEDIA</code></td>
            <td><code>1</code></td>
            <td><p>Stream is intended to be used for normal renderer functionality.</p>

</td>
        </tr><tr id="StreamType.RENDER_INTERRUPTION">
            <td><code>RENDER_INTERRUPTION</code></td>
            <td><code>2</code></td>
            <td><p>Renderer stream is intended to interrupt any ongoing function of the device.</p>

</td>
        </tr><tr id="StreamType.RENDER_SYSTEM_AGENT">
            <td><code>RENDER_SYSTEM_AGENT</code></td>
            <td><code>3</code></td>
            <td><p>Stream is for interaction with a system agent renderer.</p>

</td>
        </tr><tr id="StreamType.RENDER_COMMUNICATION">
            <td><code>RENDER_COMMUNICATION</code></td>
            <td><code>4</code></td>
            <td><p>Stream is intended to be used for some form of real time user to user
communication render.</p>

</td>
        </tr><tr id="StreamType.RENDER_ULTRASOUND">
            <td><code>RENDER_ULTRASOUND</code></td>
            <td><code>5</code></td>
            <td><p>Stream is intended to be used for ultrasound-specific renderer streams.
A standard renderer is not able to assign this usage; rather, an ultrasound
renderer is explicitly created with fuchsia.ultrasound.Factory.</p>

</td>
        </tr></table>



## **TABLES**

### AudioDeviceTuningProfile  {#AudioDeviceTuningProfile data-text="AudioDeviceTuningProfile"}


*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=85)*

<p>Specification of the audio effects mixes and volume curve for a device.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AudioDeviceTuningProfile.pipeline">
            <td>1</td>
            <td><code>pipeline</code></td>
            <td>
                <code><a class='link' href='#AudioMixGroup'>AudioMixGroup</a></code>
            </td>
            <td><p>Details of the media pipeline effects configuration.</p>

</td>
        </tr><tr id="AudioDeviceTuningProfile.volume_curve">
            <td>2</td>
            <td><code>volume_curve</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Volume'>Volume</a>&gt;[16]</code>
            </td>
            <td><p>Set of associations between volume level and decibel value.</p>

</td>
        </tr></table>

### AudioEffectConfig  {#AudioEffectConfig data-text="AudioEffectConfig"}


*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=43)*

<p>Details of an audio effect and its configuration to be applied to an audio stream(s).</p>
<p>An audio effect type can be instantiated multiple times, differentiable by its unique
name. For example, an 'equalizer' effect type can be instantiated twice as
'equalizer1' and 'equalizer2'.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AudioEffectConfig.instance_name">
            <td>1</td>
            <td><code>instance_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Unique identifier of the audio effect instance.</p>

</td>
        </tr><tr id="AudioEffectConfig.type">
            <td>2</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AudioEffectType'>AudioEffectType</a></code>
            </td>
            <td><p>Detailed specification of the audio effect type.</p>

</td>
        </tr><tr id="AudioEffectConfig.configuration">
            <td>3</td>
            <td><code>configuration</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>JSON string of the audio effect configuration to be applied to an audio stream(s).</p>

</td>
        </tr><tr id="AudioEffectConfig.output_channels">
            <td>4</td>
            <td><code>output_channels</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Rechannelization defined by the effect and applied to the audio stream output; this 
is in addition to channelization provided by the AudioMixGroup.</p>

</td>
        </tr></table>

### AudioEffectType  {#AudioEffectType data-text="AudioEffectType"}


*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl;l=31)*

<p>Specification of an audio stream effect name and compiled library module.</p>
<p>A valid <code>AudioEffectType</code> includes a specific module and audio effect name,
such as module 'google_audio_effects.so' with name 'equalizer'.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AudioEffectType.module_name">
            <td>1</td>
            <td><code>module_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Library module associated with the effect, such as 'my_audio_effects.so'.</p>

</td>
        </tr><tr id="AudioEffectType.effect_name">
            <td>2</td>
            <td><code>effect_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>Name of the effect type within the module.</p>

</td>
        </tr></table>









