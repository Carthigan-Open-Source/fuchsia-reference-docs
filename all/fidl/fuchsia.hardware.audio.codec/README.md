[TOC]

# fuchsia.hardware.audio.codec


## **PROTOCOLS**

## Codec {#Codec}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#148)*


### GetDaiFormats {#fuchsia.hardware.audio.codec/Codec.GetDaiFormats}

<p>Retrieves the DAI formats supported by the codec, if not available at the time the codec
may reply with an error status and the controller may retry at a later time.
Retrieving multiple DaiSupportedFormats allows for cases where exclusive
combinations of the parameters in DaiSupportedFormats may be supported.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;[64]</code>
            </td>
        </tr></table>

### GetGainFormat {#fuchsia.hardware.audio.codec/Codec.GetGainFormat}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#GainFormat'>GainFormat</a></code>
            </td>
        </tr></table>

### GetGainState {#fuchsia.hardware.audio.codec/Codec.GetGainState}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr></table>

### GetInfo {#fuchsia.hardware.audio.codec/Codec.GetInfo}

<p>Retrieves textual information about the codec.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
        </tr></table>

### GetPlugState {#fuchsia.hardware.audio.codec/Codec.GetPlugState}

<p>Retrieves plug detect state.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
        </tr></table>

### IsBridgeable {#fuchsia.hardware.audio.codec/Codec.IsBridgeable}

<p>Retrieves bridgeable mode from a codec.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>supports_bridged_mode</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### Reset {#fuchsia.hardware.audio.codec/Codec.Reset}

<p>Resets the codec.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBridgedMode {#fuchsia.hardware.audio.codec/Codec.SetBridgedMode}

<p>Sets a codec's bridged mode.  Only required if the codec supports bridged mode as specified
by IsBridgeable's reply.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable_bridged_mode</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetDaiFormat {#fuchsia.hardware.audio.codec/Codec.SetDaiFormat}

<p>Sets the DAI format to be used in the interface between the controller and codec, if
the codec is not able to support the DAI format anymore, e.g. for a removable component
then the function may return an error status.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#DaiFormat'>DaiFormat</a></code>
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

### SetGainState {#fuchsia.hardware.audio.codec/Codec.SetGainState}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr></table>



### Start {#fuchsia.hardware.audio.codec/Codec.Start}

<p>Start/Re-start the codec operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#fuchsia.hardware.audio.codec/Codec.Stop}

<p>Stops the codec operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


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

### DaiFormat {#DaiFormat}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DaiFormat.number_of_channels">
            <td><code>number_of_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of channels in the DAI.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.channels_to_use_bitmask">
            <td><code>channels_to_use_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Which channels to use in the DAI.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.sample_format">
            <td><code>sample_format</code></td>
            <td>
                <code><a class='link' href='#SampleFormat'>SampleFormat</a></code>
            </td>
            <td><p>The format of all samples in the DAI.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.frame_format">
            <td><code>frame_format</code></td>
            <td>
                <code><a class='link' href='#FrameFormat'>FrameFormat</a></code>
            </td>
            <td><p>The format of all samples in the DAI.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.frame_format_custom">
            <td><code>frame_format_custom</code></td>
            <td>
                <code><a class='link' href='#FrameFormatCustom'>FrameFormatCustom</a></code>
            </td>
            <td><p>Frame format if frame_format is set to CUSTOM, ignored otherwise.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.frame_rate">
            <td><code>frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The frame rate for all samples in the DAI.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.bits_per_slot">
            <td><code>bits_per_slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The bits per slot for all channels in the DAI.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiFormat.bits_per_sample">
            <td><code>bits_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The bits per sample for all samples in the DAI.  Must be smaller than bits per channel for
samples to fit.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DaiSupportedFormats {#DaiSupportedFormats}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#85)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DaiSupportedFormats.number_of_channels">
            <td><code>number_of_channels</code></td>
            <td>
                <code>vector&lt;uint32&gt;[64]</code>
            </td>
            <td><p>All possible number of channels supported by the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiSupportedFormats.sample_formats">
            <td><code>sample_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleFormat'>SampleFormat</a>&gt;[64]</code>
            </td>
            <td><p>Sample formats supported by the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiSupportedFormats.frame_formats">
            <td><code>frame_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FrameFormat'>FrameFormat</a>&gt;[64]</code>
            </td>
            <td><p>Frame formats supported by the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiSupportedFormats.frame_formats_custom">
            <td><code>frame_formats_custom</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FrameFormatCustom'>FrameFormatCustom</a>&gt;[64]</code>
            </td>
            <td><p>For frame formats supported by the codec specified to be CUSTOM.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiSupportedFormats.frame_rates">
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;[64]</code>
            </td>
            <td><p>Rates supported by the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiSupportedFormats.bits_per_slot">
            <td><code>bits_per_slot</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>The bits per slot supported by the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="DaiSupportedFormats.bits_per_sample">
            <td><code>bits_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Bits per sample supported by the codec.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### FrameFormatCustom {#FrameFormatCustom}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#52)*

<p>Frame format only used if FrameFormat is set to CUSTOM.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameFormatCustom.left_justified">
            <td><code>left_justified</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Justification of the samples within a slot.</p>
</td>
            <td>No default</td>
        </tr><tr id="FrameFormatCustom.sclk_on_raising">
            <td><code>sclk_on_raising</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Clocking of data samples and frame sync output on either raising or falling sclk.</p>
</td>
            <td>No default</td>
        </tr><tr id="FrameFormatCustom.frame_sync_sclks_offset">
            <td><code>frame_sync_sclks_offset</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Number of sclks between the beginning of a frame sync change and audio samples.
For example, for I2S set to 1 and for stereo left justified set to 0.</p>
</td>
            <td>No default</td>
        </tr><tr id="FrameFormatCustom.frame_sync_size">
            <td><code>frame_sync_size</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of sclks the frame sync is high within a frame.
For example, for I2S with 32 bits slots set to 32, for TDM usually set to 1.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### GainFormat {#GainFormat}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GainFormat.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#GainType'>GainType</a></code>
            </td>
            <td><p>Specifies what the numbers for gain represent, e.g. a percentage.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainFormat.min_gain">
            <td><code>min_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain that could be set in the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainFormat.max_gain">
            <td><code>max_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain that could be set in the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainFormat.gain_step">
            <td><code>gain_step</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Smallest increment for gain values starting from min_gain.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainFormat.can_mute">
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is the codec capable of muting.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainFormat.can_agc">
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is the codec capable of automatic gain control.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### GainState {#GainState}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#124)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GainState.gain">
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain amount, this will have different meanings depending on the GainType value.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainState.muted">
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Codec muted state.</p>
</td>
            <td>No default</td>
        </tr><tr id="GainState.agc_enable">
            <td><code>agc_enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Codec AGC enabled state.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Info {#Info}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#133)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.unique_id">
            <td><code>unique_id</code></td>
            <td>
                <code>string[16]</code>
            </td>
            <td><p>Unique identifier for the codec.</p>
</td>
            <td>No default</td>
        </tr><tr id="Info.manufacturer">
            <td><code>manufacturer</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>Name of the codec manufacturer.</p>
</td>
            <td>No default</td>
        </tr><tr id="Info.product_name">
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>Product name of the codec.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PlugState {#PlugState}
*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#142)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PlugState.hardwired">
            <td><code>hardwired</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PlugState.plugged">
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FrameFormat {#FrameFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#29)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FrameFormat.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>No frame format as in samples without a frame sync like PDM.</p>
</td>
        </tr><tr id="FrameFormat.I2S">
            <td><code>I2S</code></td>
            <td><code>2</code></td>
            <td><p>Format as specified in the I2S specification (left justified, 2 channels, 32 bits per
channel, frame sync stays low for the left channel and high for the right channel, data
starts one clock cycle after frame sync changes clocked out at the falling edge of sclk).</p>
</td>
        </tr><tr id="FrameFormat.STEREO_LEFT">
            <td><code>STEREO_LEFT</code></td>
            <td><code>3</code></td>
            <td><p>Left justified, 2 channels, data starts at frame sync changes from low to high clocked out
at the falling edge of sclk. The frame sync must stay high for bits_per_channel bits for the
first channel and low for bits_per_channel bits for the second channel.</p>
</td>
        </tr><tr id="FrameFormat.STEREO_RIGHT">
            <td><code>STEREO_RIGHT</code></td>
            <td><code>4</code></td>
            <td><p>Right justified, 2 channels. The frame sync must stay high for bits_per_channel bits for the
first channel and low for bits_per_channel bits for the second channel.</p>
</td>
        </tr><tr id="FrameFormat.TDM1">
            <td><code>TDM1</code></td>
            <td><code>5</code></td>
            <td><p>Left justified, variable number of channels, data starts at frame sync changes from low to
high clocked out at the rising edge of sclk. The frame sync must stay high for exactly 1
clock cycle.</p>
</td>
        </tr><tr id="FrameFormat.CUSTOM">
            <td><code>CUSTOM</code></td>
            <td><code>6</code></td>
            <td><p>Custom format specified via FrameFormatCustom.</p>
</td>
        </tr></table>

### GainType {#GainType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#102)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GainType.DECIBELS">
            <td><code>DECIBELS</code></td>
            <td><code>1</code></td>
            <td><p>Gain specified in dB, for example -103.0dB or +3.2dB.</p>
</td>
        </tr><tr id="GainType.PERCENT">
            <td><code>PERCENT</code></td>
            <td><code>2</code></td>
            <td><p>Gain specified as a percentage, for example 10.0% or 80.5%.</p>
</td>
        </tr></table>

### SampleFormat {#SampleFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.codec/codec.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SampleFormat.PDM">
            <td><code>PDM</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SampleFormat.PCM_SIGNED">
            <td><code>PCM_SIGNED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="SampleFormat.PCM_UNSIGNED">
            <td><code>PCM_UNSIGNED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="SampleFormat.PCM_FLOAT">
            <td><code>PCM_FLOAT</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_COUNT_CHANNELS_TO_USE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#13">MAX_COUNT_CHANNELS_TO_USE</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_FORMATS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#20">MAX_COUNT_FORMATS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_BITS_PER_SAMPLE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#19">MAX_COUNT_SUPPORTED_BITS_PER_SAMPLE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_BITS_PER_SLOT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#18">MAX_COUNT_SUPPORTED_BITS_PER_SLOT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_FRAME_FORMATS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#16">MAX_COUNT_SUPPORTED_FRAME_FORMATS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#14">MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_RATES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#17">MAX_COUNT_SUPPORTED_RATES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_SAMPLE_FORMATS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#15">MAX_COUNT_SUPPORTED_SAMPLE_FORMATS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_UI_STRING_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#12">MAX_UI_STRING_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="UNIQUE_ID_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.audio.codec/codec.fidl#11">UNIQUE_ID_SIZE</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



