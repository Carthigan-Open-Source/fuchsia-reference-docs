<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.haptics

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=121)*


### GetProperties {#Device.GetProperties}

<p>Returns the haptics-related properties of the haptics device.</p>



#### Request {#Device.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Result'>Device_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### PlayCompositeWaveform {#Device.PlayCompositeWaveform}

<p>Play a composite waveform. Returns <code>ZX_ERR_BAD_STATE</code> if a vibration is
currently playing.</p>
<p>Function does not return until the vibration has completed.</p>



#### Request {#Device.PlayCompositeWaveform_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>composite_waveform</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CompositeEffect'>CompositeEffect</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.PlayCompositeWaveform_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_PlayCompositeWaveform_Result'>Device_PlayCompositeWaveform_Result</a></code>
            </td>
        </tr>
</table>

### PlayEffect {#Device.PlayEffect}

<p>Play an effect. Returns <code>ZX_ERR_BAD_STATE</code> if a vibration is currently
playing.</p>
<p>Function does not return until the vibration has completed.</p>



#### Request {#Device.PlayEffect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>effect</code></td>
            <td>
                <code><a class='link' href='#Effect'>Effect</a></code>
            </td>
        </tr>
        <tr>
            <td><code>strength</code></td>
            <td>
                <code><a class='link' href='#EffectStrength'>EffectStrength</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.PlayEffect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_PlayEffect_Result'>Device_PlayEffect_Result</a></code>
            </td>
        </tr>
</table>

### PlayVibration {#Device.PlayVibration}

<p>Play a constant vibration for a period of time. Returns
<code>ZX_ERR_BAD_STATE</code> if a vibration is currently playing.</p>
<p>Function does not return until the vibration has completed.</p>



#### Request {#Device.PlayVibration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.PlayVibration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_PlayVibration_Result'>Device_PlayVibration_Result</a></code>
            </td>
        </tr>
</table>

### SetAmplitude {#Device.SetAmplitude}

<p>Alters the gain on vibrations played in the future.</p>



#### Request {#Device.SetAmplitude_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>amplitude</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetAmplitude_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetAmplitude_Result'>Device_SetAmplitude_Result</a></code>
            </td>
        </tr>
</table>

### StartVibration {#Device.StartVibration}

<p>Deprecated. Do not use.
TODO(b/419629139): Remove once no longer used.</p>



#### Request {#Device.StartVibration_Request}

&lt;EMPTY&gt;


#### Response {#Device.StartVibration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StartVibration_Result'>Device_StartVibration_Result</a></code>
            </td>
        </tr>
</table>

### StopVibration {#Device.StopVibration}

<p>Stops the vibration that is currently playing. Does nothing if there
isn't a vibration currently playing.</p>
<p>Function does not return until the vibration has stopped and its
corresponding FIDL request to play the vibration has completed.</p>



#### Request {#Device.StopVibration_Request}

&lt;EMPTY&gt;


#### Response {#Device.StopVibration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StopVibration_Result'>Device_StopVibration_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CompositeEffect  {#CompositeEffect data-text="CompositeEffect"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=95)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CompositeEffect.delay">
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Delay before <a class='link' href='../fuchsia.hardware.haptics/'>fuchsia.hardware.haptics</a>/<a class='link' href='../fuchsia.hardware.haptics/#SupportedEffect.waveform'>SupportedEffect.waveform</a> is
played.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CompositeEffect.waveform">
            <td><code>waveform</code></td>
            <td>
                <code><a class='link' href='#CompositeEffectWaveform'>CompositeEffectWaveform</a></code>
            </td>
            <td><p>Waveform to be played.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CompositeEffect.scale">
            <td><code>scale</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Adjusts the gain applied to
<a class='link' href='../fuchsia.hardware.haptics/'>fuchsia.hardware.haptics</a>/<a class='link' href='../fuchsia.hardware.haptics/#SupportedEffect.waveform'>SupportedEffect.waveform</a> when played. Must
be in range [0.0, 1.0] where 0.0 is the minimum &quot;feelable&quot; amplitude.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetProperties_Response  {#Device_GetProperties_Response data-text="Device_GetProperties_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=172)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetProperties_Response.fundamental_resonant_frequency_hz">
            <td><code>fundamental_resonant_frequency_hz</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The fundamental resonant frequency (in hertz) of the haptics
device. Also known as F0.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetProperties_Response.quality_factor">
            <td><code>quality_factor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The quality factor of the haptics device. Also known as the Q
factor.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetProperties_Response.supported_effects">
            <td><code>supported_effects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedEffect'>SupportedEffect</a>&gt;</code>
            </td>
            <td><p>List of effects that the haptics device can play.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetProperties_Response.supported_composite_effect_waveforms">
            <td><code>supported_composite_effect_waveforms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedCompositeEffectWaveform'>SupportedCompositeEffectWaveform</a>&gt;</code>
            </td>
            <td><p>List of composite effect waveforms that the haptics device can
play.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetProperties_Response.max_composite_waveform_effect_count">
            <td><code>max_composite_waveform_effect_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The max number of <code>CompositeEffect</code>'s that a composite waveform can
be composed of.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetProperties_Response.max_composite_effect_delay">
            <td><code>max_composite_effect_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Returns the max delay a <code>CompositeEffect</code> can have in a composite
waveform.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_PlayCompositeWaveform_Response  {#Device_PlayCompositeWaveform_Response data-text="Device_PlayCompositeWaveform_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=154)*

&lt;EMPTY&gt;

### Device_PlayEffect_Response  {#Device_PlayEffect_Response data-text="Device_PlayEffect_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=145)*

&lt;EMPTY&gt;

### Device_PlayVibration_Response  {#Device_PlayVibration_Response data-text="Device_PlayVibration_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=133)*

&lt;EMPTY&gt;

### Device_SetAmplitude_Response  {#Device_SetAmplitude_Response data-text="Device_SetAmplitude_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=169)*

&lt;EMPTY&gt;

### Device_StartVibration_Response  {#Device_StartVibration_Response data-text="Device_StartVibration_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=124)*

&lt;EMPTY&gt;

### Device_StopVibration_Response  {#Device_StopVibration_Response data-text="Device_StopVibration_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=161)*

&lt;EMPTY&gt;

### SupportedCompositeEffectWaveform  {#SupportedCompositeEffectWaveform data-text="SupportedCompositeEffectWaveform"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=110)*
<p>Composite effect waveform that the haptics device can play.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SupportedCompositeEffectWaveform.waveform">
            <td><code>waveform</code></td>
            <td>
                <code><a class='link' href='#CompositeEffectWaveform'>CompositeEffectWaveform</a></code>
            </td>
            <td><p>Composite effect waveform that the haptics device can play.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SupportedCompositeEffectWaveform.duration">
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Duration of
<a class='link' href='../fuchsia.hardware.haptics/'>fuchsia.hardware.haptics</a>/<a class='link' href='../fuchsia.hardware.haptics/#SupportedCompositeEffectWaveform.waveform'>SupportedCompositeEffectWaveform.waveform</a>
when played by the haptics device.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SupportedEffect  {#SupportedEffect data-text="SupportedEffect"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=57)*
<p>Effect that the haptics device can play.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SupportedEffect.effect">
            <td><code>effect</code></td>
            <td>
                <code><a class='link' href='#Effect'>Effect</a></code>
            </td>
            <td><p>Effect that the haptics device can play.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SupportedEffect.duration">
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Duration of <a class='link' href='../fuchsia.hardware.haptics/'>fuchsia.hardware.haptics</a>/<a class='link' href='../fuchsia.hardware.haptics/#SupportedEffect.effect'>SupportedEffect.effect</a> when
played by the haptics device.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### CompositeEffectWaveform [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CompositeEffectWaveform data-text="CompositeEffectWaveform"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=66)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CompositeEffectWaveform.NOOP">
<td><h3 id="CompositeEffectWaveform.NOOP" class="add-link hide-from-toc">NOOP</h3></td>
            <td><code>0</code></td>
            <td><p>No vibration.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.CLICK">
<td><h3 id="CompositeEffectWaveform.CLICK" class="add-link hide-from-toc">CLICK</h3></td>
            <td><code>1</code></td>
            <td><p>A sharp, crisp click waveform.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.THUD">
<td><h3 id="CompositeEffectWaveform.THUD" class="add-link hide-from-toc">THUD</h3></td>
            <td><code>2</code></td>
            <td><p>A dull, heavy impact waveform.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.SPIN">
<td><h3 id="CompositeEffectWaveform.SPIN" class="add-link hide-from-toc">SPIN</h3></td>
            <td><code>3</code></td>
            <td><p>A spinning or rotating sensation.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.QUICK_RISE">
<td><h3 id="CompositeEffectWaveform.QUICK_RISE" class="add-link hide-from-toc">QUICK_RISE</h3></td>
            <td><code>4</code></td>
            <td><p>A waveform with a rapid onset.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.SLOW_RISE">
<td><h3 id="CompositeEffectWaveform.SLOW_RISE" class="add-link hide-from-toc">SLOW_RISE</h3></td>
            <td><code>5</code></td>
            <td><p>A waveform with a gradual onset.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.QUICK_FALL">
<td><h3 id="CompositeEffectWaveform.QUICK_FALL" class="add-link hide-from-toc">QUICK_FALL</h3></td>
            <td><code>6</code></td>
            <td><p>A waveform with a rapid decay.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.LIGHT_TICK">
<td><h3 id="CompositeEffectWaveform.LIGHT_TICK" class="add-link hide-from-toc">LIGHT_TICK</h3></td>
            <td><code>7</code></td>
            <td><p>A light, short tick waveform.</p>
</td>
        </tr>
        <tr id="CompositeEffectWaveform.LOW_TICK">
<td><h3 id="CompositeEffectWaveform.LOW_TICK" class="add-link hide-from-toc">LOW_TICK</h3></td>
            <td><code>8</code></td>
            <td><p>A low-frequency tick waveform.</p>
</td>
        </tr>
</table>

### Effect [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Effect data-text="Effect"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=9)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Effect.CLICK">
<td><h3 id="Effect.CLICK" class="add-link hide-from-toc">CLICK</h3></td>
            <td><code>0</code></td>
            <td><p>A sharp, crisp click.</p>
</td>
        </tr>
        <tr id="Effect.DOUBLE_CLICK">
<td><h3 id="Effect.DOUBLE_CLICK" class="add-link hide-from-toc">DOUBLE_CLICK</h3></td>
            <td><code>1</code></td>
            <td><p>Two sharp, crisp clicks in quick succession.</p>
</td>
        </tr>
        <tr id="Effect.TICK">
<td><h3 id="Effect.TICK" class="add-link hide-from-toc">TICK</h3></td>
            <td><code>2</code></td>
            <td><p>A short, light tap.</p>
</td>
        </tr>
        <tr id="Effect.THUD">
<td><h3 id="Effect.THUD" class="add-link hide-from-toc">THUD</h3></td>
            <td><code>3</code></td>
            <td><p>A dull, heavy impact.</p>
</td>
        </tr>
        <tr id="Effect.POP">
<td><h3 id="Effect.POP" class="add-link hide-from-toc">POP</h3></td>
            <td><code>4</code></td>
            <td><p>A sudden, percussive sensation.</p>
</td>
        </tr>
        <tr id="Effect.HEAVY_CLICK">
<td><h3 id="Effect.HEAVY_CLICK" class="add-link hide-from-toc">HEAVY_CLICK</h3></td>
            <td><code>5</code></td>
            <td><p>A more intense version of CLICK.</p>
</td>
        </tr>
        <tr id="Effect.RINGTONE_1">
<td><h3 id="Effect.RINGTONE_1" class="add-link hide-from-toc">RINGTONE_1</h3></td>
            <td><code>6</code></td>
            <td><p>The ringtone effects are vendor-specific variations. A method to query
these may be added in the future if needed.</p>
</td>
        </tr>
        <tr id="Effect.RINGTONE_2">
<td><h3 id="Effect.RINGTONE_2" class="add-link hide-from-toc">RINGTONE_2</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_3">
<td><h3 id="Effect.RINGTONE_3" class="add-link hide-from-toc">RINGTONE_3</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_4">
<td><h3 id="Effect.RINGTONE_4" class="add-link hide-from-toc">RINGTONE_4</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_5">
<td><h3 id="Effect.RINGTONE_5" class="add-link hide-from-toc">RINGTONE_5</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_6">
<td><h3 id="Effect.RINGTONE_6" class="add-link hide-from-toc">RINGTONE_6</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_7">
<td><h3 id="Effect.RINGTONE_7" class="add-link hide-from-toc">RINGTONE_7</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_8">
<td><h3 id="Effect.RINGTONE_8" class="add-link hide-from-toc">RINGTONE_8</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_9">
<td><h3 id="Effect.RINGTONE_9" class="add-link hide-from-toc">RINGTONE_9</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_10">
<td><h3 id="Effect.RINGTONE_10" class="add-link hide-from-toc">RINGTONE_10</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_11">
<td><h3 id="Effect.RINGTONE_11" class="add-link hide-from-toc">RINGTONE_11</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_12">
<td><h3 id="Effect.RINGTONE_12" class="add-link hide-from-toc">RINGTONE_12</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_13">
<td><h3 id="Effect.RINGTONE_13" class="add-link hide-from-toc">RINGTONE_13</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_14">
<td><h3 id="Effect.RINGTONE_14" class="add-link hide-from-toc">RINGTONE_14</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="Effect.RINGTONE_15">
<td><h3 id="Effect.RINGTONE_15" class="add-link hide-from-toc">RINGTONE_15</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="Effect.TEXTURE_TICK">
<td><h3 id="Effect.TEXTURE_TICK" class="add-link hide-from-toc">TEXTURE_TICK</h3></td>
            <td><code>21</code></td>
            <td><p>A tick with a textured feel.</p>
</td>
        </tr>
</table>

### EffectStrength [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EffectStrength data-text="EffectStrength"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=50)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EffectStrength.LIGHT">
<td><h3 id="EffectStrength.LIGHT" class="add-link hide-from-toc">LIGHT</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="EffectStrength.MEDIUM">
<td><h3 id="EffectStrength.MEDIUM" class="add-link hide-from-toc">MEDIUM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="EffectStrength.STRONG">
<td><h3 id="EffectStrength.STRONG" class="add-link hide-from-toc">STRONG</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>



## **UNIONS**

### Device_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetProperties_Result data-text="Device_GetProperties_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=172)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetProperties_Result.response">
<td><h3 id="Device_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Response'>Device_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetProperties_Result.err">
<td><h3 id="Device_GetProperties_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetProperties_Result.framework_err">
<td><h3 id="Device_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_PlayCompositeWaveform_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_PlayCompositeWaveform_Result data-text="Device_PlayCompositeWaveform_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=154)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_PlayCompositeWaveform_Result.response">
<td><h3 id="Device_PlayCompositeWaveform_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_PlayCompositeWaveform_Response'>Device_PlayCompositeWaveform_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayCompositeWaveform_Result.err">
<td><h3 id="Device_PlayCompositeWaveform_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayCompositeWaveform_Result.framework_err">
<td><h3 id="Device_PlayCompositeWaveform_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_PlayEffect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_PlayEffect_Result data-text="Device_PlayEffect_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=145)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_PlayEffect_Result.response">
<td><h3 id="Device_PlayEffect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_PlayEffect_Response'>Device_PlayEffect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayEffect_Result.err">
<td><h3 id="Device_PlayEffect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayEffect_Result.framework_err">
<td><h3 id="Device_PlayEffect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_PlayVibration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_PlayVibration_Result data-text="Device_PlayVibration_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=133)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_PlayVibration_Result.response">
<td><h3 id="Device_PlayVibration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_PlayVibration_Response'>Device_PlayVibration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayVibration_Result.err">
<td><h3 id="Device_PlayVibration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayVibration_Result.framework_err">
<td><h3 id="Device_PlayVibration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetAmplitude_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetAmplitude_Result data-text="Device_SetAmplitude_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=169)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetAmplitude_Result.response">
<td><h3 id="Device_SetAmplitude_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetAmplitude_Response'>Device_SetAmplitude_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetAmplitude_Result.err">
<td><h3 id="Device_SetAmplitude_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetAmplitude_Result.framework_err">
<td><h3 id="Device_SetAmplitude_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StartVibration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_StartVibration_Result data-text="Device_StartVibration_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=124)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StartVibration_Result.response">
<td><h3 id="Device_StartVibration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StartVibration_Response'>Device_StartVibration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartVibration_Result.err">
<td><h3 id="Device_StartVibration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartVibration_Result.framework_err">
<td><h3 id="Device_StartVibration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StopVibration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_StopVibration_Result data-text="Device_StopVibration_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=161)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StopVibration_Result.response">
<td><h3 id="Device_StopVibration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StopVibration_Response'>Device_StopVibration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StopVibration_Result.err">
<td><h3 id="Device_StopVibration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StopVibration_Result.framework_err">
<td><h3 id="Device_StopVibration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=198)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=199">device</a></td>
            <td>
                <code>fuchsia.hardware.haptics/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
