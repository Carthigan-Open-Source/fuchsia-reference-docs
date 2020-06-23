[TOC]

# fuchsia.media.tuning


## **PROTOCOLS**

## AudioTuner {#AudioTuner}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl#67)*


### DeleteAudioDeviceProfile {#fuchsia.media.tuning/AudioTuner.DeleteAudioDeviceProfile}

<p>Deletes the current, tunable audio effects configuration and volume settings
for the given device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetAudioDeviceProfile {#fuchsia.media.tuning/AudioTuner.GetAudioDeviceProfile}

<p>Provides the current, tunable audio effects configuration and
volume settings for the given device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='#AudioDeviceTuningProfile'>AudioDeviceTuningProfile</a></code>
            </td>
        </tr></table>

### GetAvailableAudioEffects {#fuchsia.media.tuning/AudioTuner.GetAvailableAudioEffects}

<p>Provides names of audio effects classes available for tuning.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>effects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioEffectType'>AudioEffectType</a>&gt;[16]</code>
            </td>
        </tr></table>

### GetDefaultAudioDeviceProfile {#fuchsia.media.tuning/AudioTuner.GetDefaultAudioDeviceProfile}

<p>Provides the device's current default audio effects configuration and
volume settings, which are read-only and unaffected by the audio tuner.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='#AudioDeviceTuningProfile'>AudioDeviceTuningProfile</a></code>
            </td>
        </tr></table>

### SetAudioDeviceProfile {#fuchsia.media.tuning/AudioTuner.SetAudioDeviceProfile}

<p>Updates the audio effects configuration and volume settings of the given
device with the provided profile.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAudioEffectConfig {#fuchsia.media.tuning/AudioTuner.SetAudioEffectConfig}

<p>Applies the provided <code>AudioEffectConfig</code> to the specified device's tuning profile in the media
pipeline.</p>
<p>A single audio effect class can be instantiated multiple times, with each instance
able to be applied to the same media pipeline.  The <code>AudioEffectConfig.instance_name</code> is scoped
to the specified device.</p>
<p>For example, two 'equalizer' effect instances named 'equalizer1' and 'equalizer2'
can be applied to the same media pipeline.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AudioEffectConfig {#AudioEffectConfig}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl#26)*

<p>Details of an audio effect and its configuration to be applied to an audio stream(s).</p>
<p>An audio effect type can be instantiated multiple times, differentiable by its unique
name. For example, an 'equalizer' effect type can be instantiated twice as
'equalizer1' and 'equalizer2'.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>instance_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Unique identifier of the audio effect instance.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AudioEffectType'>AudioEffectType</a></code>
            </td>
            <td><p>Detailed specification of the audio effect type.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>configuration</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>JSON string of the audio effect configuration to be applied to an audio stream(s).</p>
</td>
            <td>No default</td>
        </tr>
</table>

### AudioEffectType {#AudioEffectType}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl#14)*

<p>Specification of an audio stream effect name and compiled library module.</p>
<p>A valid <code>AudioEffectType</code> includes a specific module and audio effect name,
such as module 'google_audio_effects.so' with name 'equalizer'.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>module_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Library module associated with the effect, such as 'my_audio_effects.so'.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>effect_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>Name of the effect type within the module.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### AudioMixGroup {#AudioMixGroup}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl#45)*

<p>Audio effects configuration details applied to audio streams within
a device's media pipeline.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Identifier of the audio effects mix detailed in this object.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>loopback</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the device profile is eligible for loopback capture.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>effects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioEffectConfig'>AudioEffectConfig</a>&gt;[16]</code>
            </td>
            <td><p>Audio effect configurations applied to the specified <code>streams</code>.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>inputs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioMixGroup'>AudioMixGroup</a>&gt;[16]</code>
            </td>
            <td><p>Set of audio effect mixes, each of which consist of various effects configurations.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>streams</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage'>AudioRenderUsage</a>&gt;[8]</code>
            </td>
            <td><p>Names of the audio streams to which the <code>effects</code> are applied.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Volume {#Volume}
*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl#36)*

<p>Association of a volume level with its decibel value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>level</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Specific volume level identifier in the range [0.0, 1.0].</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>decibel</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Decibel value of the associated volume level in the range [-120.0, 0.0].</p>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### AudioDeviceTuningProfile {#AudioDeviceTuningProfile}


*Defined in [fuchsia.media.tuning/audio_tuner.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.media.tuning/audio_tuner.fidl#59)*

<p>Specification of the audio effects mixes and volume curve for a device.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>pipeline</code></td>
            <td>
                <code><a class='link' href='#AudioMixGroup'>AudioMixGroup</a></code>
            </td>
            <td><p>Details of the media pipeline effects configuration.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>volume_curve</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Volume'>Volume</a>&gt;[16]</code>
            </td>
            <td><p>Set of associations between volume level and decibel value.</p>
</td>
        </tr></table>









