<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.audio


## **PROTOCOLS**

## Codec {#Codec}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=70)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_codec">[Audio Codec Interface]</a>.</p>

### GetDaiFormats {#Codec.GetDaiFormats}

<p>Retrieves the DAI formats supported by the codec, if not available at the time the codec
may reply with an error status and the controller may retry at a later time.
Retrieving multiple DaiSupportedFormats allows for cases where exclusive
combinations of the parameters in DaiSupportedFormats may be supported.</p>

#### Request {#Codec.GetDaiFormats_Request}

&lt;EMPTY&gt;


#### Response {#Codec.GetDaiFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Codec_GetDaiFormats_Result'>Codec_GetDaiFormats_Result</a></code>
            </td>
        </tr>
</table>

### GetGainFormat {#Codec.GetGainFormat}

<p>Retrieves gain format.</p>

#### Request {#Codec.GetGainFormat_Request}

&lt;EMPTY&gt;


#### Response {#Codec.GetGainFormat_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>gain_format</code></td>
            <td>
                <code><a class='link' href='#GainFormat'>GainFormat</a></code>
            </td>
        </tr>
</table>

### GetHealthState {#Codec.GetHealthState}

<p>Retrieves top level health state.
A driver not responding promptly can be used as an indication of an unhealthy driver.</p>

#### Request {#Codec.GetHealthState_Request}

&lt;EMPTY&gt;


#### Response {#Codec.GetHealthState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#HealthState'>HealthState</a></code>
            </td>
        </tr>
</table>

### GetInfo {#Codec.GetInfo}

<p>Retrieves textual information about the codec.</p>

#### Request {#Codec.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#Codec.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#CodecInfo'>CodecInfo</a></code>
            </td>
        </tr>
</table>

### GetPlugDetectCapabilities {#Codec.GetPlugDetectCapabilities}

<p>Retrieves Plug Detect Capabilities.</p>

#### Request {#Codec.GetPlugDetectCapabilities_Request}

&lt;EMPTY&gt;


#### Response {#Codec.GetPlugDetectCapabilities_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
        </tr>
</table>

### IsBridgeable {#Codec.IsBridgeable}

<p>Retrieves bridgeable mode from a codec.</p>

#### Request {#Codec.IsBridgeable_Request}

&lt;EMPTY&gt;


#### Response {#Codec.IsBridgeable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>supports_bridged_mode</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### Reset {#Codec.Reset}

<p>Resets the codec.
<code>Reset</code> returns when the reset is completed. If the driver can't successfully reset the
codec it will close the codec protocol channel, in this case the client may obtain a new
codec protocol channel and retry.</p>

#### Request {#Codec.Reset_Request}

&lt;EMPTY&gt;


#### Response {#Codec.Reset_Response}

&lt;EMPTY&gt;

### SetBridgedMode {#Codec.SetBridgedMode}

<p>Sets a codec's bridged mode.  Only required if the codec supports bridged mode as specified
by IsBridgeable's reply.</p>

#### Request {#Codec.SetBridgedMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enable_bridged_mode</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


### SetDaiFormat {#Codec.SetDaiFormat}

<p>Sets the DAI format to be used in the interface between the controller and codec, if
the codec is not able to support the DAI format anymore, e.g. for a removable component
then the function may return an error status.</p>

#### Request {#Codec.SetDaiFormat_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#DaiFormat'>DaiFormat</a></code>
            </td>
        </tr>
</table>


#### Response {#Codec.SetDaiFormat_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Codec_SetDaiFormat_Result'>Codec_SetDaiFormat_Result</a></code>
            </td>
        </tr>
</table>

### SetGainState {#Codec.SetGainState}

<p>Client update of the gain state.</p>

#### Request {#Codec.SetGainState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr>
</table>


### SignalProcessingConnect {#Codec.SignalProcessingConnect}

<p>Connect to a <code>SingalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
channel will be closed with an ZX_ERR_ALREADY_BOUND epitaph.
If signal processing is not supported at all, then the channel will be closed with a
ZX_ERR_NOT_SUPPORTED epitaph.</p>

#### Request {#Codec.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>request&lt;<a class='link' href='#SignalProcessing'>SignalProcessing</a>&gt;</code>
            </td>
        </tr>
</table>


### Start {#Codec.Start}

<p>Start/Re-start the codec operation.
<code>Start</code> returns when configuring the codec to start is completed but it does not wait for
the hardware to actually start playback/capture, i.e. <code>turn_on_delay</code> impact is not
taken into account to return from <code>Start</code>.
The <code>start_time</code> value (in the CLOCK_MONOTONIC timeline) indicates when when configuring
the codec to start is completed.
If the driver can't successfully start the codec it will close the codec protocol channel,
in this case the client may obtain a new codec protocol channel and retry.</p>

#### Request {#Codec.Start_Request}

&lt;EMPTY&gt;


#### Response {#Codec.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr>
</table>

### Stop {#Codec.Stop}

<p>Stops the codec operation.
<code>Stop</code> returns when configuring the codec to stop is completed but it does not wait for
the hardware to actually stop playback/capture, i.e. <code>turn_off_delay</code> impact is not
taken into account to return from <code>Stop</code>.
The <code>stop_time</code> value (in the CLOCK_MONOTONIC timeline) indicates when when configuring
the codec to stop is completed.
If the driver can't successfully configure the codec to stop it will close the codec
protocol channel, in this case the client may obtain a new codec protocol channel and retry.</p>

#### Request {#Codec.Stop_Request}

&lt;EMPTY&gt;


#### Response {#Codec.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr>
</table>

### WatchGainState {#Codec.WatchGainState}

<p>Get the gain state via a hanging get. The driver will reply to the first <code>WatchGainState</code>
sent by the client and this reply must include a <code>gain_db</code> set to 0dB or lower. The driver
will not respond to subsequent client <code>WatchGainState</code> calls until the gain state changes
from what was most recently reported.</p>

#### Request {#Codec.WatchGainState_Request}

&lt;EMPTY&gt;


#### Response {#Codec.WatchGainState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr>
</table>

### WatchPlugState {#Codec.WatchPlugState}

<p>Get the plug detect state via a hanging get. The driver will reply to the first
<code>WatchPlugState</code> sent by the client. The driver will not respond to subsequent client
<code>WatchPlugState</code> calls until the plug state changes from what was most recently reported.</p>

#### Request {#Codec.WatchPlugState_Request}

&lt;EMPTY&gt;


#### Response {#Codec.WatchPlugState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
        </tr>
</table>

## CodecConnect {#CodecConnect}
*Defined in [fuchsia.hardware.audio/codec_connect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec_connect.fidl;l=8)*
<p>For an overview of the Codec protocols see
<a href="//docs/concepts/drivers/driver_architectures/audio_drivers/audio_codec.md">Codec Interface</a></p>

### Connect {#CodecConnect.Connect}

<p>Connect to a Codec protocol server.
This indirection into the Codec protocol allows us to support independent codec client
connections.</p>

#### Request {#CodecConnect.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>codec_protocol</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Codec'>Codec</a>&gt;</code>
            </td>
        </tr>
</table>


## Dai {#Dai}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=26)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_dai">Digital Audio Interface</a>.</p>

### CreateRingBuffer {#Dai.CreateRingBuffer}

<p><code>CreateRingBuffer</code> is sent by clients to select both a DAI format and a ring buffer format
based on information that the driver provides in <code>GetDaiFormats</code> and <code>GetRingBufferFormats</code>,
what is supported by the client, and any other requirement. The <code>ring_buffer</code> channel is
used to control the audio buffer, if a previous ring buffer channel had been established and
was still active, the driver must close that (ring buffer) channel and make every attempt to
gracefully quiesce any on-going streaming operations in the process.</p>

#### Request {#Dai.CreateRingBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dai_format</code></td>
            <td>
                <code><a class='link' href='#DaiFormat'>DaiFormat</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ring_buffer_format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RingBuffer'>RingBuffer</a>&gt;</code>
            </td>
        </tr>
</table>


### GetDaiFormats {#Dai.GetDaiFormats}

<p>Retrieves the DAI formats supported by the DAI, if not available at the time the DAI
may reply with an error status and the client may retry at a later time.
Retrieving multiple <code>DaiSupportedFormats</code> allows for cases where exclusive combinations of
the parameters in SupportedFormats may be supported.</p>

#### Request {#Dai.GetDaiFormats_Request}

&lt;EMPTY&gt;


#### Response {#Dai.GetDaiFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Dai_GetDaiFormats_Result'>Dai_GetDaiFormats_Result</a></code>
            </td>
        </tr>
</table>

### GetHealthState {#Dai.GetHealthState}

<p>Retrieves top level health state.
A driver not responding promptly can be used as an indication of an unhealthy driver.</p>

#### Request {#Dai.GetHealthState_Request}

&lt;EMPTY&gt;


#### Response {#Dai.GetHealthState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#HealthState'>HealthState</a></code>
            </td>
        </tr>
</table>

### GetProperties {#Dai.GetProperties}

<p>Retrieves top level static properties.</p>

#### Request {#Dai.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Dai.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#DaiProperties'>DaiProperties</a></code>
            </td>
        </tr>
</table>

### GetRingBufferFormats {#Dai.GetRingBufferFormats}

<p>Retrieves the ring buffer formats supported by the DAI, if not available at the time the DAI
may reply with an error status and the client may retry at a later time.
Retrieving multiple <code>SupportedFormats</code> allows for cases where exclusive combinations of
the parameters in <code>SupportedFormats</code> may be supported.</p>

#### Request {#Dai.GetRingBufferFormats_Request}

&lt;EMPTY&gt;


#### Response {#Dai.GetRingBufferFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Dai_GetRingBufferFormats_Result'>Dai_GetRingBufferFormats_Result</a></code>
            </td>
        </tr>
</table>

### Reset {#Dai.Reset}

<p>Resets the DAI HW. The <code>ring_buffer</code> channel obtained via <code>CreateRingBuffer</code> may be closed
by the driver, in this case the client needs to obtain a new <code>ring_buffer</code>.
<code>Reset</code> returns when the reset is completed. If the driver can't successfully reset the HW,
it will close the DAI protocol channel, in this case the client may obtain a new DAI
protocol channel and retry.</p>

#### Request {#Dai.Reset_Request}

&lt;EMPTY&gt;


#### Response {#Dai.Reset_Response}

&lt;EMPTY&gt;

### SignalProcessingConnect {#Dai.SignalProcessingConnect}

<p>Connect to a <code>SingalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
channel will be closed with an ZX_ERR_ALREADY_BOUND epitaph.
If signal processing is not supported at all, then the channel will be closed with a
ZX_ERR_NOT_SUPPORTED epitaph.</p>

#### Request {#Dai.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>request&lt;<a class='link' href='#SignalProcessing'>SignalProcessing</a>&gt;</code>
            </td>
        </tr>
</table>


## DaiConnect {#DaiConnect}
*Defined in [fuchsia.hardware.audio/dai_connect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_connect.fidl;l=8)*
<p>For an overview of the DAI protocols see
<a href="//docs/concepts/drivers/driver_architectures/audio_drivers/audio_dai.md">Digital Audio Interface</a></p>

### Connect {#DaiConnect.Connect}

<p>This connects to a DAI protocol server.</p>

#### Request {#DaiConnect.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dai_protocol</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Dai'>Dai</a>&gt;</code>
            </td>
        </tr>
</table>


## Device {#Device}
*Defined in [fuchsia.hardware.audio/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/audio.fidl;l=8)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a>.</p>

### GetChannel {#Device.GetChannel}

<p>This method obtains a channel in order to serve FIDL over it outside the devhost's control.</p>

#### Request {#Device.GetChannel_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#StreamConfig'>StreamConfig</a></code>
            </td>
        </tr>
</table>

## Health {#Health}
*Defined in [fuchsia.hardware.audio/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/health.fidl;l=15)*

### GetHealthState {#Health.GetHealthState}

<p>Retrieves top level health state.
A driver not responding promptly can be used as an indication of an unhealthy driver.</p>

#### Request {#Health.GetHealthState_Request}

&lt;EMPTY&gt;


#### Response {#Health.GetHealthState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#HealthState'>HealthState</a></code>
            </td>
        </tr>
</table>

## RingBuffer {#RingBuffer}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=90)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a></p>

### GetProperties {#RingBuffer.GetProperties}

<p>Accessor for top level static properties.</p>

#### Request {#RingBuffer.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#RingBufferProperties'>RingBufferProperties</a></code>
            </td>
        </tr>
</table>

### GetVmo {#RingBuffer.GetVmo}

<p>Requests a shared buffer to be used for moving bulk audio data. Requests the buffer size to
fit at least <code>min_frames</code>, and returns the actual <code>num_frames</code> allocated in
<code>ring_buffer</code>.</p>
<p>If <code>clock_recovery_notifications_per_ring</code> is non-zero, the driver will send replies to
<code>WatchClockRecoveryPositionInfo</code> client requests at most at
<code>clock_recovery_notifications_per_ring</code> frequency. These notifications are meant to be used
for clock recovery.</p>

#### Request {#RingBuffer.GetVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>clock_recovery_notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#RingBuffer.GetVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_GetVmo_Result'>RingBuffer_GetVmo_Result</a></code>
            </td>
        </tr>
</table>

### SetActiveChannels {#RingBuffer.SetActiveChannels}

<p>Sets which channels are active via a bitmask.
The least significant bit corresponds to channel index 0.
Channels not set (bits are 0) in the bitmask are inactive.
Inactive channels indicate to the driver that it may turn off hardware associated with the
inactive channels. A subsequent <code>SetActiveChannels</code> setting an inactive channel to active
may incur in a <code>turn_on_delay</code> to actually restart playback/capture of the channels.
The total number of channels is the <code>number_of_channels</code> in <code>Format</code>, specifically in
<code>PcmFormat</code>, i.e. this bitmask has up to <code>number_of_channels</code> bits set (maximum 64).
Deactivating one, several, or all channels does not <code>Stop</code> the ring buffer.
<code>SetActiveChannels</code> does not change the ring buffer's behavior with regard to
<code>Start</code>/<code>Stop</code>, specifically position.  Once <code>Start</code> is called, a ring buffer's position
advances (and position notifications sent as needed) regardless of the number of active
channels, including if no channels are active. This means that the format in the
ring buffer is not changed.
By default all channels are active.
If the driver does not support deactivating channels it must return <code>ZX_ERR_NOT_SUPPORTED</code>.
If the mask is incorrect, i.e. enables channels outside the number of bits
to use for a given <code>number_of_channels</code>, then the driver may return <code>ZX_ERR_INVALID_ARGS</code>.
The <code>set_time</code> value (in the CLOCK_MONOTONIC timeline) indicates when configuring
the hardware to activate or deactivate channels is completed. <code>set_time</code> does not include
the potential <code>turn_on_delay</code>, the driver does not delay the reply waiting for the
hardware to actually turn on, the driver replies with a <code>set_time</code> indicating when the
hardware configuration was completed.
For input channels, it is not required that the driver zero-out inactive channels.</p>

#### Request {#RingBuffer.SetActiveChannels_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>active_channels_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#RingBuffer.SetActiveChannels_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_SetActiveChannels_Result'>RingBuffer_SetActiveChannels_Result</a></code>
            </td>
        </tr>
</table>

### Start {#RingBuffer.Start}

<p>Start the ring buffer. The <code>start_time</code> value (in the CLOCK_MONOTONIC timeline) indicates
when position began moving, starting at the beginning of the ring buffer.
external_delay impact should not be incorporated into 'start_time'.
If <code>SetActiveChannels</code> is not called before <code>Start</code>, then by default all channels will be
active.</p>

#### Request {#RingBuffer.Start_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr>
</table>

### Stop {#RingBuffer.Stop}

<p>Stop the ring buffer. Once this call's response is received, no further position
notifications will be sent until <code>Start</code> is called again.</p>

#### Request {#RingBuffer.Stop_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.Stop_Response}

&lt;EMPTY&gt;

### WatchClockRecoveryPositionInfo {#RingBuffer.WatchClockRecoveryPositionInfo}

<p>Gets the ring buffer current position via a hanging get. The driver must respond to a
client's first <code>WatchClockRecoveryPositionInfo</code> call, but will not respond to subsequent
client calls until the position information has changed from what was most recently
provided to that client. The driver must not respond to a
<code>WatchClockRecoveryPositionInfo</code> until after it has replied to the <code>Start</code> command. If
<code>clock_recovery_notifications_per_ring</code> is not zero, the driver will reply with its
estimated position to be used for clock recovery at most at
<code>clock_recovery_notifications_per_ring</code> frequency.
<code>WatchClockRecoveryPositionInfo</code> may only be called after <code>GetVmo</code> was called, hence a
<code>clock_recovery_notifications_per_ring</code> was specified.
Must be delivered with timestamps that are monotonically increasing.</p>

#### Request {#RingBuffer.WatchClockRecoveryPositionInfo_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.WatchClockRecoveryPositionInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>position_info</code></td>
            <td>
                <code><a class='link' href='#RingBufferPositionInfo'>RingBufferPositionInfo</a></code>
            </td>
        </tr>
</table>

## SignalProcessing {#SignalProcessing}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=343)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_signal_processing">[Signal Processing Interface]</a>.</p>

### GetProcessingElements {#SignalProcessing.GetProcessingElements}

<p>Returns a vector of supported processing elements.
Must return one or more processing elements, or ZX_ERR_NOT_SUPORTED.</p>

#### Request {#SignalProcessing.GetProcessingElements_Request}

&lt;EMPTY&gt;


#### Response {#SignalProcessing.GetProcessingElements_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_GetProcessingElements_Result'>SignalProcessing_GetProcessingElements_Result</a></code>
            </td>
        </tr>
</table>

### GetTopologies {#SignalProcessing.GetTopologies}

<p>Returns a vector of supported topologies.
Must return one or more topologies, or ZX_ERR_NOT_SUPORTED.
If more than one topology is returned, then the client may choose any of the topologies from
the list with <code>SetTopology</code>.
If only one topology is returned, then the topology definition is informational only since
the one and only topology used can't be changed with <code>SetTopology</code>.
If <code>GetProcessingElements</code> returns one or more elements, <code>GetTopologies</code> must return one or
more topologies.</p>

#### Request {#SignalProcessing.GetTopologies_Request}

&lt;EMPTY&gt;


#### Response {#SignalProcessing.GetTopologies_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_GetTopologies_Result'>SignalProcessing_GetTopologies_Result</a></code>
            </td>
        </tr>
</table>

### SetProcessingElementState {#SignalProcessing.SetProcessingElementState}

<p>Controls a processing element using a unique id returned by <code>GetProcessingElements</code>.
Returns <code>ZX_ERR_INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetProcessingElements</code> or the type of <code>ProcessingElementTypeSpecificState</code> does not
match the <code>ProcessingElementType</code> of the processing element returned by
<code>GetProcessingElements</code> for this id.
The driver may return <code>ZX_ERR_INVALID_ARGS</code> if the <code>state</code> values are invalid, i.e. any
of the values violates rules specified in this protocol, e.g. trying to change an
<code>EQUALIZER</code> processing element's <code>EqualizerBandState</code> <code>frequency</code> when this processing
element did not advertise <code>CAN_CONTROL_FREQUENCY</code> in its <code>supported_controls</code>.</p>
<p><code>SetProcessingElementState</code> may be called before or after non-<code>SignalProcessing</code> protocol
calls. If called after non-<code>SignalProcessing</code> protocol calls then
<code>SetProcessingElementState</code> may or may not require renegotiation of the driver state as
reached with calls of the protocol composing <code>SignalProcessing</code>, e.g. <code>Dai</code>.
For instance, <code>SetProcessingElementState</code> changing an <code>AGL</code> processing element's parameters
may not require renegotiation of the <code>Dai</code> state because changing a gain parameter usually
does not change the set of supported audio formats.
By contrast, if <code>SetProcessingElementState</code> changes the parameters of a <code>CONNECTION_POINT</code>
element, the change may require renegotiation becuase it may invalidate the set of
supported formats returned in a previous <code>GetDaiFormats</code> <code>Dai</code> protocol call.</p>
<p>It is the driver's job to determine when renegotiation is required. If renegotiation is
required, then <code>SetProcessingElementState</code> must return ZX_ERR_BAD_STATE and the client must
close the protocol channel such that the protocol negotiations are started over.
The client then must make the <code>SetProcessingElementState</code> call that returned
ZX_ERR_BAD_STATE before any non-<code>SignalProcessing</code> protocol calls.</p>

#### Request {#SignalProcessing.SetProcessingElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ProcessingElementState'>ProcessingElementState</a></code>
            </td>
        </tr>
</table>


#### Response {#SignalProcessing.SetProcessingElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetProcessingElementState_Result'>SignalProcessing_SetProcessingElementState_Result</a></code>
            </td>
        </tr>
</table>

### SetTopology {#SignalProcessing.SetTopology}

<p>Sets the topology to be used using an id to the vector returned by <code>GetTopologies</code>.
If <code>GetTopologies</code> returns more than one <code>Topology</code>, <code>SetTopology</code> must be called to put the
driver in an initialized state. If <code>GetTopologies</code> returns only one <code>Topology</code>,
<code>SetTopology</code> is optional and has no effect.</p>
<p><code>SetTopology</code> may be called before or after non-<code>SignalProcessing</code> protocol calls.
If called after non-<code>SignalProcessing</code> protocol calls, then <code>SetTopology</code> may return
ZX_ERR_BAD_STATE to indicate that the operation can not proceed without renegotiation of the
driver state. See <code>SetProcessingElementState</code> for further discussion.</p>

#### Request {#SignalProcessing.SetTopology_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>topology_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#SignalProcessing.SetTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetTopology_Result'>SignalProcessing_SetTopology_Result</a></code>
            </td>
        </tr>
</table>

### WatchProcessingElementState {#SignalProcessing.WatchProcessingElementState}

<p>Get the processing element state via a hanging get. For a given <code>processing_element_id</code>,
the driver will reply to the first <code>WatchProcessingElement</code> sent by the client.
The driver will not respond to subsequent client <code>WatchProcessingElement</code> calls for a
given <code>processing_element_id</code> until any field of the <code>ProcessingElement</code> table
changes from what was most recently reported for that <code>processing_element_id</code>.</p>

#### Request {#SignalProcessing.WatchProcessingElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#SignalProcessing.WatchProcessingElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ProcessingElementState'>ProcessingElementState</a></code>
            </td>
        </tr>
</table>

## SignalProcessingConnector {#SignalProcessingConnector}
*Defined in [fuchsia.hardware.audio/signal_processing_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing_connector.fidl;l=8)*
<p>For an overview of the signal processing protocols see
<a href="//docs/concepts/drivers/driver_architectures/audio_drivers/audio_signal_processing.md">Audio Signal Processing</a></p>

### SignalProcessingConnect {#SignalProcessingConnector.SignalProcessingConnect}

<p>Connect to a <code>SingalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
channel will be closed with an ZX_ERR_ALREADY_BOUND epitaph.
If signal processing is not supported at all, then the channel will be closed with a
ZX_ERR_NOT_SUPPORTED epitaph.</p>

#### Request {#SignalProcessingConnector.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>request&lt;<a class='link' href='#SignalProcessing'>SignalProcessing</a>&gt;</code>
            </td>
        </tr>
</table>


## StreamConfig {#StreamConfig}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=200)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a></p>

### CreateRingBuffer {#StreamConfig.CreateRingBuffer}

<p><code>CreateRingBuffer</code> is sent by clients to select a stream format based on information that
the driver provides in <code>GetSupportedFormats</code> what is supported by the client, and any other
requirement. The <code>ring_buffer</code> channel is used to control the audio buffer, if a previous
ring buffer channel had been established and was still active, the driver must close that
(ring buffer) channel and make every attempt to gracefully quiesce any on-going streaming
operations in the process.</p>

#### Request {#StreamConfig.CreateRingBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RingBuffer'>RingBuffer</a>&gt;</code>
            </td>
        </tr>
</table>


### GetHealthState {#StreamConfig.GetHealthState}

<p>Retrieves top level health state.
A driver not responding promptly can be used as an indication of an unhealthy driver.</p>

#### Request {#StreamConfig.GetHealthState_Request}

&lt;EMPTY&gt;


#### Response {#StreamConfig.GetHealthState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#HealthState'>HealthState</a></code>
            </td>
        </tr>
</table>

### GetProperties {#StreamConfig.GetProperties}

<p>Retrieves top level static properties.</p>

#### Request {#StreamConfig.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#StreamConfig.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#StreamProperties'>StreamProperties</a></code>
            </td>
        </tr>
</table>

### GetSupportedFormats {#StreamConfig.GetSupportedFormats}

<p>Gets formats supported by a given driver. When not all combinations supported by the
driver can be described with one <code>SupportedFormats</code>, the driver returns more than one
<code>SupportedFormats</code> in the returned vector. For example, if one <code>SupportedFormats</code> allows
for 32 bits samples at 48KHz, and 16 bits samples at 96KHz, but not 32 bits samples at
96KHz, then the driver replies with 2 <code>SupportedFormats</code>: &lt;&lt;32bits&gt;,&lt;48KHz&gt;&gt; and
&lt;&lt;16bits&gt;,&lt;96KHz&gt;&gt;. For simplicity, this example ignores parameters other than rate and
bits per sample. In the case where the driver supports either 16 or 32 bits samples at
either 48 or 96KHz, the driver would reply with 1 <code>SupportedFormats</code>:
&lt;&lt;16bits,32bits&gt;,&lt;48KHz,96KHz&gt;&gt;.</p>

#### Request {#StreamConfig.GetSupportedFormats_Request}

&lt;EMPTY&gt;


#### Response {#StreamConfig.GetSupportedFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>supported_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;[64]</code>
            </td>
        </tr>
</table>

### SetGain {#StreamConfig.SetGain}

<p>Client update of the gain state.</p>

#### Request {#StreamConfig.SetGain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr>
</table>


### SignalProcessingConnect {#StreamConfig.SignalProcessingConnect}

<p>Connect to a <code>SingalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
channel will be closed with an ZX_ERR_ALREADY_BOUND epitaph.
If signal processing is not supported at all, then the channel will be closed with a
ZX_ERR_NOT_SUPPORTED epitaph.</p>

#### Request {#StreamConfig.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>request&lt;<a class='link' href='#SignalProcessing'>SignalProcessing</a>&gt;</code>
            </td>
        </tr>
</table>


### WatchGainState {#StreamConfig.WatchGainState}

<p>Get the gain state via a hanging get. The driver will reply to the first <code>WatchGainState</code>
sent by the client and this reply must include a <code>gain_db</code> set to 0dB or lower. The driver
will not respond to subsequent client <code>WatchGainState</code> calls until the gain state changes
from what was most recently reported.</p>

#### Request {#StreamConfig.WatchGainState_Request}

&lt;EMPTY&gt;


#### Response {#StreamConfig.WatchGainState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr>
</table>

### WatchPlugState {#StreamConfig.WatchPlugState}

<p>Get the plug detect state via a hanging get. The driver will reply to the first
<code>WatchPlugState</code> sent by the client. The driver will not respond to subsequent client
<code>WatchPlugState</code> calls until the plug state changes from what was most recently reported.</p>

#### Request {#StreamConfig.WatchPlugState_Request}

&lt;EMPTY&gt;


#### Response {#StreamConfig.WatchPlugState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
        </tr>
</table>

## **STRUCTS**

### CodecInfo  {#CodecInfo data-text="CodecInfo"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=9)*
<p>Textual information about the codec.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CodecInfo.unique_id">
            <td><code>unique_id</code></td>
            <td>
                <code>string[16]</code>
            </td>
            <td><p>Unique identifier for the codec.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CodecInfo.manufacturer">
            <td><code>manufacturer</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>Name of the codec manufacturer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CodecInfo.product_name">
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>Product name of the codec.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Codec_GetDaiFormats_Response  {#Codec_GetDaiFormats_Response data-text="Codec_GetDaiFormats_Response"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=127)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Codec_GetDaiFormats_Response.formats">
            <td><code>formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Codec_SetDaiFormat_Response  {#Codec_SetDaiFormat_Response data-text="Codec_SetDaiFormat_Response"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=136)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Codec_SetDaiFormat_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CodecFormatInfo'>CodecFormatInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DaiFormat  {#DaiFormat data-text="DaiFormat"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=74)*
<p>DAI format. Frames are made up of <code>number_of_channels</code> samples which have <code>bits_per_sample</code> bits
of data within <code>bits_per_slot</code> arranged in <code>frame_format</code>. For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_dai">Digital Audio Interface</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DaiFormat.number_of_channels">
            <td><code>number_of_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of channels.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.channels_to_use_bitmask">
            <td><code>channels_to_use_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Sets which channels are active via a bitmask.
The least significant bit corresponds to channel index 0.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.sample_format">
            <td><code>sample_format</code></td>
            <td>
                <code><a class='link' href='#DaiSampleFormat'>DaiSampleFormat</a></code>
            </td>
            <td><p>The sample format of all samples.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.frame_format">
            <td><code>frame_format</code></td>
            <td>
                <code><a class='link' href='#DaiFrameFormat'>DaiFrameFormat</a></code>
            </td>
            <td><p>The frame format of all samples.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.frame_rate">
            <td><code>frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The frame rate for all samples.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.bits_per_slot">
            <td><code>bits_per_slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The bits per slot for all channels.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.bits_per_sample">
            <td><code>bits_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The bits per sample for all samples.  Must be smaller than bits per channel for samples to
fit.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DaiFrameFormatCustom  {#DaiFrameFormatCustom data-text="DaiFrameFormatCustom"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=58)*
<p>Custom Frame format.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DaiFrameFormatCustom.left_justified">
            <td><code>left_justified</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Justification of the samples within a slot.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFrameFormatCustom.sclk_on_raising">
            <td><code>sclk_on_raising</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Clocking of data samples and frame sync output on either raising or falling sclk.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFrameFormatCustom.frame_sync_sclks_offset">
            <td><code>frame_sync_sclks_offset</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Number of sclks between the beginning of a frame sync change and audio samples.
For example, for I2S set to 1 and for stereo left justified set to 0.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFrameFormatCustom.frame_sync_size">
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

### DaiSupportedFormats  {#DaiSupportedFormats data-text="DaiSupportedFormats"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=100)*
<p>Formats supported by the DAI. Frames are made up of <code>number_of_channels</code> samples which have
<code>bits_per_sample</code> bits of data within <code>bits_per_slot</code> bits arranged in <code>frame_formats</code>.
All values listed in each vector are supported. When not all combinations supported by the driver
can be described with one <code>DaiSupportedFormats</code>, <code>GetDaiSupportedFormats</code> returns more than one
<code>DaiSupportedFormats</code> in the returned vector.
For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_dai">Digital Audio Interface</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DaiSupportedFormats.number_of_channels">
            <td><code>number_of_channels</code></td>
            <td>
                <code>vector&lt;uint32&gt;[64]</code>
            </td>
            <td><p>Possible number of channels supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.sample_formats">
            <td><code>sample_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSampleFormat'>DaiSampleFormat</a>&gt;[4]</code>
            </td>
            <td><p>Sample formats supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.frame_formats">
            <td><code>frame_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiFrameFormat'>DaiFrameFormat</a>&gt;[64]</code>
            </td>
            <td><p>Frame formats supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.frame_rates">
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;[64]</code>
            </td>
            <td><p>Rates supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.bits_per_slot">
            <td><code>bits_per_slot</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>The bits per slot supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.bits_per_sample">
            <td><code>bits_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Bits per sample supported.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Dai_GetDaiFormats_Response  {#Dai_GetDaiFormats_Response data-text="Dai_GetDaiFormats_Response"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=49)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dai_GetDaiFormats_Response.dai_formats">
            <td><code>dai_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dai_GetRingBufferFormats_Response  {#Dai_GetRingBufferFormats_Response data-text="Dai_GetRingBufferFormats_Response"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=57)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dai_GetRingBufferFormats_Response.ring_buffer_formats">
            <td><code>ring_buffer_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EdgePair  {#EdgePair data-text="EdgePair"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=322)*
<p>Edge pairs between processing elements used to define ordering in processing elements
arrangements.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="EdgePair.processing_element_id_from">
            <td><code>processing_element_id_from</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="EdgePair.processing_element_id_to">
            <td><code>processing_element_id_to</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PcmFormat  {#PcmFormat data-text="PcmFormat"}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=101)*
<p>Format supporting non-compressed PCM audio. Frames are made up of <code>number_of_channels</code> samples
which have <code>valid_bits_per_sample</code> bits of left-justified data within <code>bytes_per_channel</code>.
bytes. For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PcmFormat.number_of_channels">
            <td><code>number_of_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of channels.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PcmFormat.sample_format">
            <td><code>sample_format</code></td>
            <td>
                <code><a class='link' href='#SampleFormat'>SampleFormat</a></code>
            </td>
            <td><p>The format of all samples.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PcmFormat.bytes_per_sample">
            <td><code>bytes_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Bytes allocated to hold a sample, equal or bigger than the valid sample size in
<code>valid_bits_per_sample</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PcmFormat.valid_bits_per_sample">
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of valid bits in a sample, must be equal or smaller than bits in <code>bytes_per_sample</code>.
If smaller, bits are left justified, and any additional bits must be ignored by the
receiver.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PcmFormat.frame_rate">
            <td><code>frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The frame rate for all samples.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RingBufferPositionInfo  {#RingBufferPositionInfo data-text="RingBufferPositionInfo"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=68)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBufferPositionInfo.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The driver's best estimate of the time (in the CLOCK_MONOTONIC timeline) at which the
playback/capture pointer reached the position indicated by <code>position</code>.
external_delay impact should not be incorporated into 'timestamp'.
turn_on_delay impact should not be incorporated into 'timestamp'.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RingBufferPositionInfo.position">
            <td><code>position</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The playback/capture pointer position (in bytes) in the ring buffer at time
<code>timestamp</code> as estimated by the driver.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RingBuffer_GetVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RingBuffer_GetVmo_Response data-text="RingBuffer_GetVmo_Response"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=123)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBuffer_GetVmo_Response.num_frames">
            <td><code>num_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="RingBuffer_GetVmo_Response.ring_buffer">
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RingBuffer_SetActiveChannels_Response  {#RingBuffer_SetActiveChannels_Response data-text="RingBuffer_SetActiveChannels_Response"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=168)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBuffer_SetActiveChannels_Response.set_time">
            <td><code>set_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SignalProcessing_GetProcessingElements_Response  {#SignalProcessing_GetProcessingElements_Response data-text="SignalProcessing_GetProcessingElements_Response"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=346)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SignalProcessing_GetProcessingElements_Response.processing_elements">
            <td><code>processing_elements</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProcessingElement'>ProcessingElement</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SignalProcessing_GetTopologies_Response  {#SignalProcessing_GetTopologies_Response data-text="SignalProcessing_GetTopologies_Response"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=400)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SignalProcessing_GetTopologies_Response.topologies">
            <td><code>topologies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Topology'>Topology</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SignalProcessing_SetProcessingElementState_Response  {#SignalProcessing_SetProcessingElementState_Response data-text="SignalProcessing_SetProcessingElementState_Response"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=379)*

&lt;EMPTY&gt;

### SignalProcessing_SetTopology_Response  {#SignalProcessing_SetTopology_Response data-text="SignalProcessing_SetTopology_Response"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=415)*

&lt;EMPTY&gt;

## **ENUMS**

### DaiFrameFormatStandard [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DaiFrameFormatStandard}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=37)*
<p>Standard Frame format.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DaiFrameFormatStandard.NONE">
<td><h3 id="DaiFrameFormatStandard.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>1</code></td>
            <td><p>No frame format as in samples without a frame sync like PDM.</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.I2S">
<td><h3 id="DaiFrameFormatStandard.I2S" class="add-link hide-from-toc">I2S</h3></td>
            <td><code>2</code></td>
            <td><p>Format as specified in the I2S specification (left justified, 2 channels, 32 bits per
channel, frame sync stays low for the left channel and high for the right channel, data
starts one clock cycle after frame sync changes clocked out at the falling edge of sclk).</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.STEREO_LEFT">
<td><h3 id="DaiFrameFormatStandard.STEREO_LEFT" class="add-link hide-from-toc">STEREO_LEFT</h3></td>
            <td><code>3</code></td>
            <td><p>Left justified, 2 channels. Data starts at frame sync changes from low to high clocked out
at the falling edge of sclk. The frame sync must stay high for bits_per_channel bits for the
first channel and low for bits_per_channel bits for the second channel.</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.STEREO_RIGHT">
<td><h3 id="DaiFrameFormatStandard.STEREO_RIGHT" class="add-link hide-from-toc">STEREO_RIGHT</h3></td>
            <td><code>4</code></td>
            <td><p>Right justified, 2 channels. The frame sync must stay high for bits_per_channel bits for the
first channel and low for bits_per_channel bits for the second channel.</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.TDM1">
<td><h3 id="DaiFrameFormatStandard.TDM1" class="add-link hide-from-toc">TDM1</h3></td>
            <td><code>5</code></td>
            <td><p>Left justified, variable number of channels, data starts at frame sync changes from low to
high clocked out at the rising edge of sclk. The frame sync must stay high for exactly 1
clock cycle.</p>
</td>
        </tr>
</table>

### DaiSampleFormat [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DaiSampleFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=13)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DaiSampleFormat.PDM">
<td><h3 id="DaiSampleFormat.PDM" class="add-link hide-from-toc">PDM</h3></td>
            <td><code>1</code></td>
            <td><p>Pulse Density Modulation samples.</p>
</td>
        </tr>
        <tr id="DaiSampleFormat.PCM_SIGNED">
<td><h3 id="DaiSampleFormat.PCM_SIGNED" class="add-link hide-from-toc">PCM_SIGNED</h3></td>
            <td><code>2</code></td>
            <td><p>Signed Linear Pulse Code Modulation samples at the host endianness.</p>
</td>
        </tr>
        <tr id="DaiSampleFormat.PCM_UNSIGNED">
<td><h3 id="DaiSampleFormat.PCM_UNSIGNED" class="add-link hide-from-toc">PCM_UNSIGNED</h3></td>
            <td><code>3</code></td>
            <td><p>Unsigned Linear Pulse Code Modulation samples at the host endianness.</p>
</td>
        </tr>
        <tr id="DaiSampleFormat.PCM_FLOAT">
<td><h3 id="DaiSampleFormat.PCM_FLOAT" class="add-link hide-from-toc">PCM_FLOAT</h3></td>
            <td><code>4</code></td>
            <td><p>Floating point samples IEEE-754 encoded.</p>
</td>
        </tr>
</table>

### EqualizerBandType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EqualizerBandType}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=103)*
<p>Type of the equalizer band.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EqualizerBandType.PEAK">
<td><h3 id="EqualizerBandType.PEAK" class="add-link hide-from-toc">PEAK</h3></td>
            <td><code>1</code></td>
            <td><p>Increase/decrease in <code>gain_db</code> in the vicinity of a <code>frequency</code> with an optional <code>q</code>.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.NOTCH">
<td><h3 id="EqualizerBandType.NOTCH" class="add-link hide-from-toc">NOTCH</h3></td>
            <td><code>2</code></td>
            <td><p>Narrow band rejection significantly attenuating a <code>frequency</code> with an optional <code>q</code>.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.LOW_CUT">
<td><h3 id="EqualizerBandType.LOW_CUT" class="add-link hide-from-toc">LOW_CUT</h3></td>
            <td><code>3</code></td>
            <td><p>Decresase gain below a <code>frequency</code> with an optional <code>q</code>, a.k.a high pass.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.HIGH_CUT">
<td><h3 id="EqualizerBandType.HIGH_CUT" class="add-link hide-from-toc">HIGH_CUT</h3></td>
            <td><code>4</code></td>
            <td><p>Decresase gain above a <code>frequency</code> with an optional <code>q</code>, a.k.a low pass.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.LOW_SHELF">
<td><h3 id="EqualizerBandType.LOW_SHELF" class="add-link hide-from-toc">LOW_SHELF</h3></td>
            <td><code>5</code></td>
            <td><p>Decresase gain below a <code>frequency</code> for a <code>gain_db</code> amount with a plateau effect.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.HIGH_SHELF">
<td><h3 id="EqualizerBandType.HIGH_SHELF" class="add-link hide-from-toc">HIGH_SHELF</h3></td>
            <td><code>6</code></td>
            <td><p>Decresase gain above a <code>frequency</code> for a <code>gain_db</code> amount with a plateau effect.</p>
</td>
        </tr>
</table>

### GainDomain [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GainDomain}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=60)*
<p>Hardware domain of the gain, e.g. ANALOG.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GainDomain.DIGITAL">
<td><h3 id="GainDomain.DIGITAL" class="add-link hide-from-toc">DIGITAL</h3></td>
            <td><code>1</code></td>
            <td><p>The processing element gain is applied in the digital domain.</p>
</td>
        </tr>
        <tr id="GainDomain.ANALOG">
<td><h3 id="GainDomain.ANALOG" class="add-link hide-from-toc">ANALOG</h3></td>
            <td><code>2</code></td>
            <td><p>The processing element gain is applied in the analog domain.</p>
</td>
        </tr>
        <tr id="GainDomain.MIXED">
<td><h3 id="GainDomain.MIXED" class="add-link hide-from-toc">MIXED</h3></td>
            <td><code>3</code></td>
            <td><p>The processing element gain is mixed using digital and analog hardware.</p>
</td>
        </tr>
</table>

### GainType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GainType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=72)*
<p>Gain type of representation.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GainType.DECIBELS">
<td><h3 id="GainType.DECIBELS" class="add-link hide-from-toc">DECIBELS</h3></td>
            <td><code>1</code></td>
            <td><p>Gain specified in dB, for example -103.0dB or +3.2dB.</p>
</td>
        </tr>
        <tr id="GainType.PERCENT">
<td><h3 id="GainType.PERCENT" class="add-link hide-from-toc">PERCENT</h3></td>
            <td><code>2</code></td>
            <td><p>Gain specified as a percentage, for example 10.0% or 80.5%.</p>
</td>
        </tr>
</table>

### GetVmoError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetVmoError}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=80)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GetVmoError.INVALID_ARGS">
<td><h3 id="GetVmoError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>The ring buffer setup failed due to an invalid argument, e.g. min_frames is too big.</p>
</td>
        </tr>
        <tr id="GetVmoError.INTERNAL_ERROR">
<td><h3 id="GetVmoError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>2</code></td>
            <td><p>The ring buffer setup failed due to an internal error.</p>
</td>
        </tr>
</table>

### PlugDetectCapabilities [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PlugDetectCapabilities}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=142)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PlugDetectCapabilities.HARDWIRED">
<td><h3 id="PlugDetectCapabilities.HARDWIRED" class="add-link hide-from-toc">HARDWIRED</h3></td>
            <td><code>0</code></td>
            <td><p>Stream is hardwired (will always be plugged in).</p>
</td>
        </tr>
        <tr id="PlugDetectCapabilities.CAN_ASYNC_NOTIFY">
<td><h3 id="PlugDetectCapabilities.CAN_ASYNC_NOTIFY" class="add-link hide-from-toc">CAN_ASYNC_NOTIFY</h3></td>
            <td><code>1</code></td>
            <td><p>Stream is able to asynchronously notify of plug state changes.</p>
</td>
        </tr>
</table>

### ProcessingElementType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ProcessingElementType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=16)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ProcessingElementType.VENDOR_SPECIFIC">
<td><h3 id="ProcessingElementType.VENDOR_SPECIFIC" class="add-link hide-from-toc">VENDOR_SPECIFIC</h3></td>
            <td><code>1</code></td>
            <td><p>Vendor Specific. A type of processing element not covered by any subsequent type definition.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.END_POINT">
<td><h3 id="ProcessingElementType.END_POINT" class="add-link hide-from-toc">END_POINT</h3></td>
            <td><code>2</code></td>
            <td><p>Define pipelines start/end.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.CONNECTION_POINT">
<td><h3 id="ProcessingElementType.CONNECTION_POINT" class="add-link hide-from-toc">CONNECTION_POINT</h3></td>
            <td><code>3</code></td>
            <td><p>Controls pipelines channel mixing and routing.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.GAIN">
<td><h3 id="ProcessingElementType.GAIN" class="add-link hide-from-toc">GAIN</h3></td>
            <td><code>4</code></td>
            <td><p>Gain control, a.k.a. Volume control.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.AUTOMATIC_GAIN_CONTROL">
<td><h3 id="ProcessingElementType.AUTOMATIC_GAIN_CONTROL" class="add-link hide-from-toc">AUTOMATIC_GAIN_CONTROL</h3></td>
            <td><code>5</code></td>
            <td><p>Automatic Gain Control.
Automatically maintains a suitable signal level regardless of variation of its input.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.AUTOMATIC_GAIN_LIMITER">
<td><h3 id="ProcessingElementType.AUTOMATIC_GAIN_LIMITER" class="add-link hide-from-toc">AUTOMATIC_GAIN_LIMITER</h3></td>
            <td><code>6</code></td>
            <td><p>Automatic Gain Limiter.
Automatically maintains a signal level below a level specified.
Input below the level is unaffected, and peaks above the level are attenuated.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.DYNAMIC_RANGE_COMPRESSION">
<td><h3 id="ProcessingElementType.DYNAMIC_RANGE_COMPRESSION" class="add-link hide-from-toc">DYNAMIC_RANGE_COMPRESSION</h3></td>
            <td><code>7</code></td>
            <td><p>Dynamic Range Compression.
Reduces the dynamic range by lowering higher signal levels and increasing lower signal
levels.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.MUTE">
<td><h3 id="ProcessingElementType.MUTE" class="add-link hide-from-toc">MUTE</h3></td>
            <td><code>8</code></td>
            <td><p>Mute.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.DELAY">
<td><h3 id="ProcessingElementType.DELAY" class="add-link hide-from-toc">DELAY</h3></td>
            <td><code>9</code></td>
            <td><p>Delay.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.EQUALIZER">
<td><h3 id="ProcessingElementType.EQUALIZER" class="add-link hide-from-toc">EQUALIZER</h3></td>
            <td><code>10</code></td>
            <td><p>Equalizer.</p>
</td>
        </tr>
        <tr id="ProcessingElementType.SAMPLE_RATE_CONVERSION">
<td><h3 id="ProcessingElementType.SAMPLE_RATE_CONVERSION" class="add-link hide-from-toc">SAMPLE_RATE_CONVERSION</h3></td>
            <td><code>11</code></td>
            <td><p>Sample Rate Conversion.</p>
</td>
        </tr>
</table>

### SampleFormat [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SampleFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=23)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SampleFormat.PCM_SIGNED">
<td><h3 id="SampleFormat.PCM_SIGNED" class="add-link hide-from-toc">PCM_SIGNED</h3></td>
            <td><code>1</code></td>
            <td><p>Signed Linear Pulse Code Modulation samples at the host endianness.</p>
</td>
        </tr>
        <tr id="SampleFormat.PCM_UNSIGNED">
<td><h3 id="SampleFormat.PCM_UNSIGNED" class="add-link hide-from-toc">PCM_UNSIGNED</h3></td>
            <td><code>2</code></td>
            <td><p>Unsigned Linear Pulse Code Modulation samples at the host endianness.</p>
</td>
        </tr>
        <tr id="SampleFormat.PCM_FLOAT">
<td><h3 id="SampleFormat.PCM_FLOAT" class="add-link hide-from-toc">PCM_FLOAT</h3></td>
            <td><code>3</code></td>
            <td><p>Floating point samples IEEE-754 encoded.</p>
</td>
        </tr>
</table>

## **TABLES**

### ChannelAttributes  {#ChannelAttributes data-text="ChannelAttributes"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=34)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelAttributes.min_frequency">
<td><h3 id="ChannelAttributes.min_frequency" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum frequency guaranteed to be emitted by (or captured in) this channel, in Hz. Optional.
If both <code>min_frequency</code> and <code>max_frequency</code> are not included, then this channel is assumed
to cover the full frequency range of this device.
TODO(fxbug.dev/81743): Define expectations beyond these min/max limits and enable drivers
to express tolerances related to this.</p>
</td>
        </tr>
        <tr id="ChannelAttributes.max_frequency">
<td><h3 id="ChannelAttributes.max_frequency" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frequency guaranteed to be emitted by (or captured in) this channel, in Hz. Optional.
If both <code>min_frequency</code> and <code>max_frequency</code> are not included, then this channel is assumed
to cover the full frequency range of this device.
TODO(fxbug.dev/81743): Define expectations beyond these min/max limits and enable drivers
to express tolerances related to this.</p>
</td>
        </tr>
</table>

### ChannelSet  {#ChannelSet data-text="ChannelSet"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=50)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelSet.attributes">
<td><h3 id="ChannelSet.attributes" class="add-link hide-from-toc">1</h3></td>
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelAttributes'>ChannelAttributes</a>&gt;[64]</code>
            </td>
            <td><p>Describes attributes for this channel set. Required.
The size of this vector defines the number of channels supported by this <code>ChannelSet</code>.
Each element of the vector defines attributes of a single channel.</p>
</td>
        </tr>
</table>

### CodecFormatInfo  {#CodecFormatInfo data-text="CodecFormatInfo"}


*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=44)*
<p>Codec format information.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecFormatInfo.external_delay">
<td><h3 id="CodecFormatInfo.external_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The driver's best estimate of the external delay (in nanoseconds) present in the pipeline
for the chosen format. When precisely synchronizing presentation across multiple entities
(e.g. devices), the external delay should be taken into account. Optional.
If not included <code>external_delay</code> is unknown.</p>
</td>
        </tr>
        <tr id="CodecFormatInfo.turn_on_delay">
<td><h3 id="CodecFormatInfo.turn_on_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>turn_on_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The driver's best estimate of the amount of time (in nanoseconds) it takes the hardware to
actually start playback/capture after a <code>Start</code> command is issued.
It may take some time for the hardware to get into fully operational mode, for example due
a power state change. This delay must be taken into account if not getting the initial audio
samples played or captured is not acceptable. Optional.
If not included <code>turn_on_delay</code> is unknown.</p>
</td>
        </tr>
        <tr id="CodecFormatInfo.turn_off_delay">
<td><h3 id="CodecFormatInfo.turn_off_delay" class="add-link hide-from-toc">3</h3></td>
            <td><code>turn_off_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The driver's best estimate of the amount of time (in nanoseconds) it takes the hardware to
actually stop playback/capture after a <code>Stop</code> command is issued.
It may take some time for the hardware to get into fully stopped mode, for example due
a power state change. This delay must be taken into account if playback/capture of samples
after a 'Stop' command is not acceptable. Optional.
If not included <code>turn_off_delay</code> is unknown.</p>
</td>
        </tr>
</table>

### DaiProperties  {#DaiProperties data-text="DaiProperties"}


*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=11)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DaiProperties.is_input">
<td><h3 id="DaiProperties.is_input" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Dai type is input or output. Required.</p>
</td>
        </tr>
        <tr id="DaiProperties.manufacturer">
<td><h3 id="DaiProperties.manufacturer" class="add-link hide-from-toc">2</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>Name of the DAI interface provider manufacturer. If not included, the manufacturer is
unspecified.</p>
</td>
        </tr>
        <tr id="DaiProperties.product_name">
<td><h3 id="DaiProperties.product_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>Product name of the DAI interface provider. If not included, the product name is
unspecified.</p>
</td>
        </tr>
</table>

### EqualizerBand  {#EqualizerBand data-text="EqualizerBand"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=124)*
<p>Parameters for an equalizer Band.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerBand.id">
<td><h3 id="EqualizerBand.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for this band, only required to be unique within the corresponding
<code>ProcessingElement</code>, and valid until the channel associated with the <code>SignalProcessing</code>
protocol is closed. Required.</p>
</td>
        </tr>
</table>

### EqualizerBandState  {#EqualizerBandState data-text="EqualizerBandState"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=249)*
<p>State for a single band within a <code>ProcessingElement</code> with <code>type</code> equal to <code>EQUALIZER</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerBandState.id">
<td><h3 id="EqualizerBandState.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for the band. Must match one of the <code>id</code>s specified in
<code>EqualizerTypeSpecific</code> <code>bands</code>. Required.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.type">
<td><h3 id="EqualizerBandState.type" class="add-link hide-from-toc">2</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#EqualizerBandType'>EqualizerBandType</a></code>
            </td>
            <td><p>Type of band. Optional.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.frequency">
<td><h3 id="EqualizerBandState.frequency" class="add-link hide-from-toc">3</h3></td>
            <td><code>frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Center frequency for the band. Optional.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.q">
<td><h3 id="EqualizerBandState.q" class="add-link hide-from-toc">4</h3></td>
            <td><code>q</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Quality factor, usually denoted as &quot;Q&quot;. Optional.
Indicates how narrow the frequency transition is. Higher Q values imply narrower
notches/peaks and steeper cuts/shelves. Must be positive.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.gain_db">
<td><h3 id="EqualizerBandState.gain_db" class="add-link hide-from-toc">5</h3></td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain in dB. Required for <code>EqualizerBandType</code> <code>PEAK</code>, <code>LOW_SHELF</code> and <code>HIGH_SHELF</code>.
May not be included for <code>EqualizerBandType</code> <code>NOTCH</code>, <code>LOW_CUT</code> or <code>HIGH_CUT</code>.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.enabled">
<td><h3 id="EqualizerBandState.enabled" class="add-link hide-from-toc">6</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable/disable the band. Optional. By default all bands are enabled.
Disabling the enclosing processing element by setting <code>ProcessingElementState.enabled</code> to
false disables the whole equalizer and it does not change this field. For a band to be
functional its enclosing equalizer processing element has to be enabled.</p>
</td>
        </tr>
</table>

### EqualizerProcessingElementState  {#EqualizerProcessingElementState data-text="EqualizerProcessingElementState"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=277)*
<p>State for a <code>ProcessingElement</code> with <code>type</code> equal to <code>EQUALIZER</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerProcessingElementState.bands_state">
<td><h3 id="EqualizerProcessingElementState.bands_state" class="add-link hide-from-toc">1</h3></td>
            <td><code>bands_state</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EqualizerBandState'>EqualizerBandState</a>&gt;[64]</code>
            </td>
            <td><p>The number of elements of the <code>bands_state</code> vector must be equal or smaller than the
number of elements of the <code>bands</code> returned in returned in the corresponding
<code>EqualizerTypeSpecific</code>. <code>bands_state</code> must have at least one element.
The bands controlled by <code>bands_state</code> are determined by each <code>band.id</code>.</p>
</td>
        </tr>
</table>

### EqualizerTypeSpecific  {#EqualizerTypeSpecific data-text="EqualizerTypeSpecific"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=166)*
<p>Parameters for a <code>ProcessingElement</code> with <code>type</code> equal to <code>EQUALIZER</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerTypeSpecific.bands">
<td><h3 id="EqualizerTypeSpecific.bands" class="add-link hide-from-toc">1</h3></td>
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EqualizerBand'>EqualizerBand</a>&gt;[64]</code>
            </td>
            <td><p>Equalizers in this protocol are built by a number of bands, each specifying a number of
parameters here and <code>EqualizerProcessingElementState</code> that can be changed with
<code>SetProcessingElement</code>.
The number of elements of the <code>bands</code> vector determines the number of bands
supported by this processing element.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.supported_controls">
<td><h3 id="EqualizerTypeSpecific.supported_controls" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_controls</code></td>
            <td>
                <code><a class='link' href='#EqualizerSupportedControls'>EqualizerSupportedControls</a></code>
            </td>
            <td><p>The controls supported by this equalizer.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.can_disable_bands">
<td><h3 id="EqualizerTypeSpecific.can_disable_bands" class="add-link hide-from-toc">3</h3></td>
            <td><code>can_disable_bands</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If included and true, individual bands can be disabled via <code>ProcessingElementState</code>.
If not included or false, the bands are always enabled.
For a band to be functional its enclosing equalizer processing element has to be enabled.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.min_frequency">
<td><h3 id="EqualizerTypeSpecific.min_frequency" class="add-link hide-from-toc">4</h3></td>
            <td><code>min_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum frequency for the bands in Hz. Required.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.max_frequency">
<td><h3 id="EqualizerTypeSpecific.max_frequency" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frequency for the bands in Hz. Required.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.max_q">
<td><h3 id="EqualizerTypeSpecific.max_q" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_q</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum quality factor, usually denoted by &quot;Q&quot;, for the bands. Optional.
Indicates how narrow the frequency transition is. Higher Q values imply narrower
notches/peaks and steeper cuts/shelves. Must be positive.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.min_gain_db">
<td><h3 id="EqualizerTypeSpecific.min_gain_db" class="add-link hide-from-toc">7</h3></td>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in dB.
Required if any <code>EqualizerBand.EqualizerBandType</code> is set to <code>PEAK</code>, <code>LOW_SHELF</code>,
<code>HIGH_SHELF</code>.</p>
</td>
        </tr>
        <tr id="EqualizerTypeSpecific.max_gain_db">
<td><h3 id="EqualizerTypeSpecific.max_gain_db" class="add-link hide-from-toc">8</h3></td>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in dB.
Required if any <code>EqualizerBand.EqualizerBandType</code> is set to <code>PEAK</code>, <code>LOW_SHELF</code>,
<code>HIGH_SHELF</code>.</p>
</td>
        </tr>
</table>

### Format  {#Format data-text="Format"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=92)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Format.pcm_format">
<td><h3 id="Format.pcm_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_format</code></td>
            <td>
                <code><a class='link' href='#PcmFormat'>PcmFormat</a></code>
            </td>
            <td><p>Format supporting non-compressed PCM samples. Required.</p>
</td>
        </tr>
</table>

### GainFormat  {#GainFormat data-text="GainFormat"}


*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=21)*
<p>Gain format/parameters.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainFormat.type">
<td><h3 id="GainFormat.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#GainType'>GainType</a></code>
            </td>
            <td><p>Specifies what the numbers for gain represent, e.g. a percentage. Required.</p>
</td>
        </tr>
        <tr id="GainFormat.min_gain">
<td><h3 id="GainFormat.min_gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>min_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain. Required.</p>
</td>
        </tr>
        <tr id="GainFormat.max_gain">
<td><h3 id="GainFormat.max_gain" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain. Required.</p>
</td>
        </tr>
        <tr id="GainFormat.gain_step">
<td><h3 id="GainFormat.gain_step" class="add-link hide-from-toc">4</h3></td>
            <td><code>gain_step</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain step in decibels, this value must not be negative, but may be zero to convey an
effectively continuous range of values. Must not exceed <code>max_gain_db</code> - <code>min_gain_db</code>.
Required.</p>
</td>
        </tr>
        <tr id="GainFormat.can_mute">
<td><h3 id="GainFormat.can_mute" class="add-link hide-from-toc">5</h3></td>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Gain mute capability. If not included, mute is not supported.</p>
</td>
        </tr>
        <tr id="GainFormat.can_agc">
<td><h3 id="GainFormat.can_agc" class="add-link hide-from-toc">6</h3></td>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Automatic Gain Control (AGC) capability. If not included, AGC is not supported.</p>
</td>
        </tr>
</table>

### GainProcessingElementState  {#GainProcessingElementState data-text="GainProcessingElementState"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=243)*
<p>State for a <code>ProcessingElement</code> with <code>type</code> equal to <code>GAIN</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainProcessingElementState.gain">
<td><h3 id="GainProcessingElementState.gain" class="add-link hide-from-toc">1</h3></td>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Current gain in <code>GainType</code> format. Required.</p>
</td>
        </tr>
</table>

### GainState  {#GainState data-text="GainState"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=122)*
<p>Gain state requested by the client or returned by the driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainState.muted">
<td><h3 id="GainState.muted" class="add-link hide-from-toc">1</h3></td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Current mute state. If not included, the state is unmuted.</p>
</td>
        </tr>
        <tr id="GainState.agc_enabled">
<td><h3 id="GainState.agc_enabled" class="add-link hide-from-toc">2</h3></td>
            <td><code>agc_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Current Automatic Gain Control (AGC) state. If not included, AGC is disabled.</p>
</td>
        </tr>
        <tr id="GainState.gain_db">
<td><h3 id="GainState.gain_db" class="add-link hide-from-toc">3</h3></td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Current gain in decibels. Required.</p>
</td>
        </tr>
</table>

### GainTypeSpecific  {#GainTypeSpecific data-text="GainTypeSpecific"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=81)*
<p>Parameters for a <code>ProcessingElement</code> with <code>type</code> equal to <code>GAIN</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainTypeSpecific.type">
<td><h3 id="GainTypeSpecific.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#GainType'>GainType</a></code>
            </td>
            <td><p>Specifies what the numbers for gain represent, e.g. a percentage. Required.</p>
</td>
        </tr>
        <tr id="GainTypeSpecific.domain">
<td><h3 id="GainTypeSpecific.domain" class="add-link hide-from-toc">2</h3></td>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#GainDomain'>GainDomain</a></code>
            </td>
            <td><p>If included, the gain is applied in the specified <code>GainDomain</code>.
If not included, the gain domain is unspecified.</p>
</td>
        </tr>
        <tr id="GainTypeSpecific.min_gain">
<td><h3 id="GainTypeSpecific.min_gain" class="add-link hide-from-toc">3</h3></td>
            <td><code>min_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in <code>GainType</code> format. Required.</p>
</td>
        </tr>
        <tr id="GainTypeSpecific.max_gain">
<td><h3 id="GainTypeSpecific.max_gain" class="add-link hide-from-toc">4</h3></td>
            <td><code>max_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in <code>GainType</code> format. Required.</p>
</td>
        </tr>
        <tr id="GainTypeSpecific.min_gain_step">
<td><h3 id="GainTypeSpecific.min_gain_step" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_gain_step</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain step in <code>GainType</code> format, this value must not be negative, but may be zero to
convey an effectively continuous range of values. Must not exceed <code>max_gain</code> - <code>min_gain</code>.
The actual gain set may be queried by the client with a <code>WatchProcessingElement</code> call.
Required.</p>
</td>
        </tr>
</table>

### HealthState  {#HealthState data-text="HealthState"}


*Defined in [fuchsia.hardware.audio/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/health.fidl;l=6)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthState.healthy">
<td><h3 id="HealthState.healthy" class="add-link hide-from-toc">1</h3></td>
            <td><code>healthy</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Driver is currently healthy. Optional.
No health information is provided if this field is not included.
This allows drivers to signal their health state in scenarios where they have not enough
capabilities or resources to recover on their own, for instance not able to power down the
hardware via a GPIO or control over the power subsystem.</p>
</td>
        </tr>
</table>

### PcmSupportedFormats  {#PcmSupportedFormats data-text="PcmSupportedFormats"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=68)*
<p>Format supporting non-compressed PCM audio. Frames are made up of number of channels samples
which have <code>valid_bits_per_sample</code> bits of left-justified data within <code>bytes_per_sample</code>
bytes. All values listed in each vector are supported. When not all combinations supported by
the driver can be described with one <code>SupportedFormats</code> (and hence one <code>PcmSupportedFormats</code>),
<code>GetSupportedFormats</code> returns more than one <code>SupportedFormats</code> in the returned vector.
For more detailed information see <a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PcmSupportedFormats.channel_sets">
<td><h3 id="PcmSupportedFormats.channel_sets" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelSet'>ChannelSet</a>&gt;[64]</code>
            </td>
            <td><p>Vector of possible <code>ChannelSets</code> supported. Required.
A <code>ChannelSet</code> defines a number of channels supported plus a number of optional
attributes for these channels.
Only one <code>ChannelSet</code> is allowed for each unique number of channels.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.sample_formats">
<td><h3 id="PcmSupportedFormats.sample_formats" class="add-link hide-from-toc">2</h3></td>
            <td><code>sample_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleFormat'>SampleFormat</a>&gt;[3]</code>
            </td>
            <td><p>Vector of possible <code>SampleFormat</code>s supported. Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.bytes_per_sample">
<td><h3 id="PcmSupportedFormats.bytes_per_sample" class="add-link hide-from-toc">3</h3></td>
            <td><code>bytes_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Vector of possible number of bits allocated to hold a sample,
equal or bigger than the actual sample size in <code>valid_bits_per_sample</code> in ascending order.
Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.valid_bits_per_sample">
<td><h3 id="PcmSupportedFormats.valid_bits_per_sample" class="add-link hide-from-toc">4</h3></td>
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Vector of possible number of bits in a sample in ascending order, must be equal or smaller
than <code>bytes_per_channel</code> for samples to fit. If smaller, bits are left justified, and any
additional bits will be ignored. Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.frame_rates">
<td><h3 id="PcmSupportedFormats.frame_rates" class="add-link hide-from-toc">5</h3></td>
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;[64]</code>
            </td>
            <td><p>Vector of possible frame rates supported in ascending order. Required.</p>
</td>
        </tr>
</table>

### PlugState  {#PlugState data-text="PlugState"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=134)*
<p>Plug state as returned by the driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PlugState.plugged">
<td><h3 id="PlugState.plugged" class="add-link hide-from-toc">1</h3></td>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Stream is currently plugged in. Required</p>
</td>
        </tr>
        <tr id="PlugState.plug_state_time">
<td><h3 id="PlugState.plug_state_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>plug_state_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Timestamps the information provided in the rest of the fields of this struct. Required.</p>
</td>
        </tr>
</table>

### ProcessingElement  {#ProcessingElement data-text="ProcessingElement"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=218)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessingElement.id">
<td><h3 id="ProcessingElement.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for this element. The scope of this id is only within the <code>SignalProcessing</code>
protocol lifespan, i.e. until the channel associated with the protocol is closed.
Required.</p>
</td>
        </tr>
        <tr id="ProcessingElement.type">
<td><h3 id="ProcessingElement.type" class="add-link hide-from-toc">2</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ProcessingElementType'>ProcessingElementType</a></code>
            </td>
            <td><p>Processing element type. Required.</p>
</td>
        </tr>
        <tr id="ProcessingElement.type_specific">
<td><h3 id="ProcessingElement.type_specific" class="add-link hide-from-toc">3</h3></td>
            <td><code>type_specific</code></td>
            <td>
                <code><a class='link' href='#ProcessingElementTypeSpecific'>ProcessingElementTypeSpecific</a></code>
            </td>
            <td><p>If included, type specific parameters for the processing element.</p>
</td>
        </tr>
        <tr id="ProcessingElement.can_disable">
<td><h3 id="ProcessingElement.can_disable" class="add-link hide-from-toc">4</h3></td>
            <td><code>can_disable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If included and true, the processing element can be disabled via
<code>ProcessingElementSetState</code>.
If not included or false, the processing element is always enabled.</p>
</td>
        </tr>
        <tr id="ProcessingElement.description">
<td><h3 id="ProcessingElement.description" class="add-link hide-from-toc">5</h3></td>
            <td><code>description</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>If included, a textual description of the processing element.</p>
</td>
        </tr>
</table>

### ProcessingElementState  {#ProcessingElementState data-text="ProcessingElementState"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=296)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessingElementState.state">
<td><h3 id="ProcessingElementState.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ProcessingElementTypeSpecificState'>ProcessingElementTypeSpecificState</a></code>
            </td>
            <td><p>Type specific state parameters for the processing element.
Required if this processing element is enabled.</p>
<p>If this processing element is disabled and its type specific state is provided, then the
type specific state is only informational, for instance when a <code>SetProcessingElementState</code>
enables a disabled processing element it must provide a <code>ProcessingElementTypeSpecificState</code>
hence any previous informational <code>ProcessingElementTypeSpecificState</code> is superceded.</p>
</td>
        </tr>
        <tr id="ProcessingElementState.enabled">
<td><h3 id="ProcessingElementState.enabled" class="add-link hide-from-toc">2</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Process element enable/disable state. Optional. By default processing elements are enabled.
If the corresponding <code>ProcessingElement</code> returned <code>can_disable</code> equals to <code>false</code>, then
this field can't be set to <code>false</code>.
If <code>enabled</code> is not included, then <code>state</code> must be included if and only if the processing
element is currently enabled.</p>
</td>
        </tr>
        <tr id="ProcessingElementState.latency">
<td><h3 id="ProcessingElementState.latency" class="add-link hide-from-toc">3</h3></td>
            <td><code>latency</code></td>
            <td>
                <code><a class='link' href='#Latency'>Latency</a></code>
            </td>
            <td><p>If included, how much latency is added to the pipeline if this processing element is
enabled. This field must not be present in a <code>SetProcessingElementState</code> <code>state</code> since
the latency can't be set by a client, it can only provided by the server in a
<code>WatchProcessingElementState</code> reply.</p>
</td>
        </tr>
</table>

### RingBufferProperties  {#RingBufferProperties data-text="RingBufferProperties"}


*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=9)*
<p>Properties of the ring buffer. These values don't change once the ring buffer is created.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBufferProperties.external_delay">
<td><h3 id="RingBufferProperties.external_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The driver's best estimate of the external delay present in the presentation pipeline for
the chosen format. When precisely synchronizing presentation across multiple entities
(e.g. devices), the external delay should be taken into account.
If not included <code>external_delay</code> is unknown.</p>
</td>
        </tr>
        <tr id="RingBufferProperties.fifo_depth">
<td><h3 id="RingBufferProperties.fifo_depth" class="add-link hide-from-toc">2</h3></td>
            <td><code>fifo_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size (in bytes) representing a temporary buffer used by the driver in order to consume or
generate the ring buffer contents. Required.
The ring buffer contents must be produced and consumed at the rate specified with the
<code>CreateRingBuffer</code> command, however some amount of buffering is required when the data is
written into and read from the ring buffer. For playback the data is consumed by the driver
by reading ahead up to <code>fifo_depth</code> bytes. For capture the data is produced by the driver
holding up to <code>fifo_depth</code> bytes at the time before committing it to main system
memory. Hence <code>fifo_depth</code> must be taken into account by the client when determining either
the minimum lead time requirement (for playback) or the maximum capture delay (for capture).</p>
<p>To convert <code>fifo_depth</code> to the corresponding number of audio frames, use the frame size
returned by <code>CreateRingBuffer</code> in the <code>StreamConfig</code> protocol, note that the <code>fifo_depth</code>
is not necessarily a multiple size of an audio frame.</p>
<p>The ring buffer data may be directly consumed/generated by hardware, in this case
<code>fifo_depth</code> maps directly to the size of a hardware FIFO block, since the hardware FIFO
block determines the amount of data read ahead or held back.</p>
<p>The ring buffer data may instead be consumed/generated by audio driver software that is
conceptually situated between the ring buffer and the audio hardware. In this case, for
playback the <code>fifo_depth</code> read ahead amount is set large enough such that the driver
guarantees no undetected underruns, this assuming the client is generating the data as
determined by the <code>CreateRingBuffer</code> and <code>Start</code> commands. For capture, the
<code>fifo_depth</code> held back amount is set large enough such that the driver guarantees no
undetected underruns when generating the data as determined by the <code>CreateRingBuffer</code> and
<code>Start</code> commands. The driver must set <code>fifo_depth</code> big enough such that the potential
delays added by any software interfacing with the audio hardware do not occur under most
scenarios, and must detect and report underruns. How an underrun is reported is not defined
in this API.</p>
</td>
        </tr>
        <tr id="RingBufferProperties.needs_cache_flush_or_invalidate">
<td><h3 id="RingBufferProperties.needs_cache_flush_or_invalidate" class="add-link hide-from-toc">3</h3></td>
            <td><code>needs_cache_flush_or_invalidate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to true, indicates that clients need to make sure that their data has been flushed
all the way to physical memory (in the case of playback) or that their view of the ring
buffer will need to be invalidated before read (in the case of capture). Required.</p>
</td>
        </tr>
        <tr id="RingBufferProperties.turn_on_delay">
<td><h3 id="RingBufferProperties.turn_on_delay" class="add-link hide-from-toc">4</h3></td>
            <td><code>turn_on_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The driver's best estimate of the amount of time it takes the hardware to actually start
playback/capture after:</p>
<ol>
<li>A <code>Start</code> command is completed as defined by the returned <code>start_time</code>, or</li>
<li>A channel is moved from the inactive to the active state using the <code>SetActiveChannels</code>
command and is completed as defined by the returned <code>set_time</code> making a channel active to
actually playback/capture some time after the same channel was made inactive by a previous
<code>SetActiveChannels</code> command.
It may take some time for the hardware to get into fully operational mode, for example due
a power state change or communication delays within the driver's multiple hardware entities
as in a Bluetooth driver. This delay must be taken into account if not getting the initial
audio samples played or captured is not acceptable. If not included, turn_on_delay is
considered 0.
If not included <code>turn_on_delay</code> is unknown.</li>
</ol>
</td>
        </tr>
</table>

### StreamProperties  {#StreamProperties data-text="StreamProperties"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=150)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamProperties.unique_id">
<td><h3 id="StreamProperties.unique_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>unique_id</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>A unique identifier. If not included, there is no unique id for the StreamConfig.</p>
</td>
        </tr>
        <tr id="StreamProperties.is_input">
<td><h3 id="StreamProperties.is_input" class="add-link hide-from-toc">2</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Stream type is input or output. Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.can_mute">
<td><h3 id="StreamProperties.can_mute" class="add-link hide-from-toc">3</h3></td>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Gain mute capability. If not included, the StreamConfig can't mute.</p>
</td>
        </tr>
        <tr id="StreamProperties.can_agc">
<td><h3 id="StreamProperties.can_agc" class="add-link hide-from-toc">4</h3></td>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Automatic Gain Control (AGC) capability. If not included, the StreamConfig can't AGC.</p>
</td>
        </tr>
        <tr id="StreamProperties.min_gain_db">
<td><h3 id="StreamProperties.min_gain_db" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in decibels. Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.max_gain_db">
<td><h3 id="StreamProperties.max_gain_db" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in decibels. Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.gain_step_db">
<td><h3 id="StreamProperties.gain_step_db" class="add-link hide-from-toc">7</h3></td>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain step in decibels, this value must not be negative, but may be zero to convey an
effectively continuous range of values. Must not exceed <code>max_gain_db</code> - <code>min_gain_db</code>.
Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.plug_detect_capabilities">
<td><h3 id="StreamProperties.plug_detect_capabilities" class="add-link hide-from-toc">8</h3></td>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>Plug Detect Capabilities. Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.manufacturer">
<td><h3 id="StreamProperties.manufacturer" class="add-link hide-from-toc">9</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>UI string for the manufacturer name. If not included, the manufacturer is unspecified.</p>
</td>
        </tr>
        <tr id="StreamProperties.product">
<td><h3 id="StreamProperties.product" class="add-link hide-from-toc">10</h3></td>
            <td><code>product</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>UI string for the product name. If not included, the product name is unspecified.</p>
</td>
        </tr>
        <tr id="StreamProperties.clock_domain">
<td><h3 id="StreamProperties.clock_domain" class="add-link hide-from-toc">11</h3></td>
            <td><code>clock_domain</code></td>
            <td>
                <code><a class='link' href='#clock_domain'>clock_domain</a></code>
            </td>
            <td><p>An identifier for the clock domain in which this hardware operates. If the hardware is
operating in CLOCK_DOMAIN_MONOTONIC, its nominal rate is locked to that of the
ZX_CLOCK_MONOTONIC time reference. Given the start time, and a nominal rate, the position
of the playback/capture pointer may always be calculated using a clock monotonic timestamp
as the pointer's movement is locked to that of ZX_CLOCK_MONOTONIC.</p>
<p>Other values indicate that playback/capture is not locked to ZX_CLOCK_MONOTONIC, and moves
at its own rate depending on a number of factors. Client will need to make use of the
timing information present in the position notification updates in order to recover the
clock of the audio stream. The clock_domain comes from an system wide entity (or instance a
platform bus or clock tree/global driver). Audio drivers retrieve clock_domain from such
system wide entity. Required.</p>
</td>
        </tr>
</table>

### SupportedFormats  {#SupportedFormats data-text="SupportedFormats"}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=57)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SupportedFormats.pcm_supported_formats">
<td><h3 id="SupportedFormats.pcm_supported_formats" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_supported_formats</code></td>
            <td>
                <code><a class='link' href='#PcmSupportedFormats'>PcmSupportedFormats</a></code>
            </td>
            <td><p>Supported formats for non-compressed PCM samples with attributes. Required.</p>
</td>
        </tr>
</table>

### Topology  {#Topology data-text="Topology"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=328)*
<p>A <code>Topology</code> specifies one way processing elements are arranged within the hardware.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Topology.id">
<td><h3 id="Topology.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for this topology. The scope of this id is only within the <code>SignalProcessing</code>
protocol lifespan, i.e. until the channel associated with the protocol is closed.
Required.</p>
</td>
        </tr>
        <tr id="Topology.processing_elements_edge_pairs">
<td><h3 id="Topology.processing_elements_edge_pairs" class="add-link hide-from-toc">2</h3></td>
            <td><code>processing_elements_edge_pairs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EdgePair'>EdgePair</a>&gt;[64]</code>
            </td>
            <td><p>Vector of processing elements edge pairs in this order.
The ordering of processing elements with edge pairs form pipelines.
To define multiple possible pipelines, return more <code>Topology</code> entries in <code>GetTopologies</code>.
Required.</p>
</td>
        </tr>
</table>

### VendorSpecificState  {#VendorSpecificState data-text="VendorSpecificState"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=240)*
<p>State for a <code>ProcessingElement</code> with <code>type</code> equal to <code>VENDOR_SPECIFIC</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### VendorSpecificTypeSpecific  {#VendorSpecificTypeSpecific data-text="VendorSpecificTypeSpecific"}


*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=57)*
<p>Type specific parameters for a <code>ProcessingElement</code> with <code>type</code> equal to <code>VENDOR_SPECIFIC</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

## **UNIONS**

### Codec_GetDaiFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Codec_GetDaiFormats_Result data-text="Codec_GetDaiFormats_Result"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=127)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Codec_GetDaiFormats_Result.response">
<td><h3 id="Codec_GetDaiFormats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Codec_GetDaiFormats_Response'>Codec_GetDaiFormats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Codec_GetDaiFormats_Result.err">
<td><h3 id="Codec_GetDaiFormats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Codec_SetDaiFormat_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Codec_SetDaiFormat_Result data-text="Codec_SetDaiFormat_Result"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=136)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Codec_SetDaiFormat_Result.response">
<td><h3 id="Codec_SetDaiFormat_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Codec_SetDaiFormat_Response'>Codec_SetDaiFormat_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Codec_SetDaiFormat_Result.err">
<td><h3 id="Codec_SetDaiFormat_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DaiFrameFormat [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DaiFrameFormat data-text="DaiFrameFormat"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=28)*
<p>Either a standard or custom frame format.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DaiFrameFormat.frame_format_standard">
<td><h3 id="DaiFrameFormat.frame_format_standard" class="add-link hide-from-toc">1</h3></td>
            <td><code>frame_format_standard</code></td>
            <td>
                <code><a class='link' href='#DaiFrameFormatStandard'>DaiFrameFormatStandard</a></code>
            </td>
            <td><p>The format type of all samples in the DAI, listed in <code>DaiFrameFormatStandard</code>.</p>
</td>
        </tr>
        <tr id="DaiFrameFormat.frame_format_custom">
<td><h3 id="DaiFrameFormat.frame_format_custom" class="add-link hide-from-toc">2</h3></td>
            <td><code>frame_format_custom</code></td>
            <td>
                <code><a class='link' href='#DaiFrameFormatCustom'>DaiFrameFormatCustom</a></code>
            </td>
            <td><p>The format type of all samples in the DAI, specified in <code>DaiFrameFormatCustom</code>.</p>
</td>
        </tr>
</table>

### Dai_GetDaiFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Dai_GetDaiFormats_Result data-text="Dai_GetDaiFormats_Result"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=49)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dai_GetDaiFormats_Result.response">
<td><h3 id="Dai_GetDaiFormats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dai_GetDaiFormats_Response'>Dai_GetDaiFormats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dai_GetDaiFormats_Result.err">
<td><h3 id="Dai_GetDaiFormats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Dai_GetRingBufferFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Dai_GetRingBufferFormats_Result data-text="Dai_GetRingBufferFormats_Result"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dai_GetRingBufferFormats_Result.response">
<td><h3 id="Dai_GetRingBufferFormats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dai_GetRingBufferFormats_Response'>Dai_GetRingBufferFormats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dai_GetRingBufferFormats_Result.err">
<td><h3 id="Dai_GetRingBufferFormats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Latency [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Latency data-text="Latency"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=210)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Latency.latency_time">
<td><h3 id="Latency.latency_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>latency_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Latency added to the pipeline as a zx.duration.</p>
</td>
        </tr>
        <tr id="Latency.latency_frames">
<td><h3 id="Latency.latency_frames" class="add-link hide-from-toc">2</h3></td>
            <td><code>latency_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Latency added to the pipeline as a number of frames.</p>
</td>
        </tr>
</table>

### ProcessingElementTypeSpecific [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProcessingElementTypeSpecific data-text="ProcessingElementTypeSpecific"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=204)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessingElementTypeSpecific.vendor_specific">
<td><h3 id="ProcessingElementTypeSpecific.vendor_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_specific</code></td>
            <td>
                <code><a class='link' href='#VendorSpecificTypeSpecific'>VendorSpecificTypeSpecific</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProcessingElementTypeSpecific.gain">
<td><h3 id="ProcessingElementTypeSpecific.gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain</code></td>
            <td>
                <code><a class='link' href='#GainTypeSpecific'>GainTypeSpecific</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProcessingElementTypeSpecific.equalizer">
<td><h3 id="ProcessingElementTypeSpecific.equalizer" class="add-link hide-from-toc">3</h3></td>
            <td><code>equalizer</code></td>
            <td>
                <code><a class='link' href='#EqualizerTypeSpecific'>EqualizerTypeSpecific</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ProcessingElementTypeSpecificState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProcessingElementTypeSpecificState data-text="ProcessingElementTypeSpecificState"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=290)*
<p>Type specific processing element state.
The type of processing element control is defined by the type of parameters provided in this
union. Must match the type returned in the corresponding <code>ProcessingElementType</code> entry in the
corresponding <code>ProcessingElement</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessingElementTypeSpecificState.vendor_specific">
<td><h3 id="ProcessingElementTypeSpecificState.vendor_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_specific</code></td>
            <td>
                <code><a class='link' href='#VendorSpecificState'>VendorSpecificState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProcessingElementTypeSpecificState.gain">
<td><h3 id="ProcessingElementTypeSpecificState.gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain</code></td>
            <td>
                <code><a class='link' href='#GainProcessingElementState'>GainProcessingElementState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProcessingElementTypeSpecificState.equalizer">
<td><h3 id="ProcessingElementTypeSpecificState.equalizer" class="add-link hide-from-toc">3</h3></td>
            <td><code>equalizer</code></td>
            <td>
                <code><a class='link' href='#EqualizerProcessingElementState'>EqualizerProcessingElementState</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_GetVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RingBuffer_GetVmo_Result data-text="RingBuffer_GetVmo_Result"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=123)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_GetVmo_Result.response">
<td><h3 id="RingBuffer_GetVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_GetVmo_Response'>RingBuffer_GetVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_GetVmo_Result.err">
<td><h3 id="RingBuffer_GetVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetVmoError'>GetVmoError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_SetActiveChannels_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RingBuffer_SetActiveChannels_Result data-text="RingBuffer_SetActiveChannels_Result"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=168)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_SetActiveChannels_Result.response">
<td><h3 id="RingBuffer_SetActiveChannels_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_SetActiveChannels_Response'>RingBuffer_SetActiveChannels_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_SetActiveChannels_Result.err">
<td><h3 id="RingBuffer_SetActiveChannels_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalProcessing_GetProcessingElements_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SignalProcessing_GetProcessingElements_Result data-text="SignalProcessing_GetProcessingElements_Result"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=346)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalProcessing_GetProcessingElements_Result.response">
<td><h3 id="SignalProcessing_GetProcessingElements_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_GetProcessingElements_Response'>SignalProcessing_GetProcessingElements_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SignalProcessing_GetProcessingElements_Result.err">
<td><h3 id="SignalProcessing_GetProcessingElements_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalProcessing_GetTopologies_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SignalProcessing_GetTopologies_Result data-text="SignalProcessing_GetTopologies_Result"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=400)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalProcessing_GetTopologies_Result.response">
<td><h3 id="SignalProcessing_GetTopologies_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_GetTopologies_Response'>SignalProcessing_GetTopologies_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SignalProcessing_GetTopologies_Result.err">
<td><h3 id="SignalProcessing_GetTopologies_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalProcessing_SetProcessingElementState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SignalProcessing_SetProcessingElementState_Result data-text="SignalProcessing_SetProcessingElementState_Result"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=379)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalProcessing_SetProcessingElementState_Result.response">
<td><h3 id="SignalProcessing_SetProcessingElementState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetProcessingElementState_Response'>SignalProcessing_SetProcessingElementState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SignalProcessing_SetProcessingElementState_Result.err">
<td><h3 id="SignalProcessing_SetProcessingElementState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalProcessing_SetTopology_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SignalProcessing_SetTopology_Result data-text="SignalProcessing_SetTopology_Result"}
*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=415)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalProcessing_SetTopology_Result.response">
<td><h3 id="SignalProcessing_SetTopology_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetTopology_Response'>SignalProcessing_SetTopology_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SignalProcessing_SetTopology_Result.err">
<td><h3 id="SignalProcessing_SetTopology_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

## **BITS**

### EqualizerSupportedControls [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EqualizerSupportedControls}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.audio/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=132)*
<p>Equalizer supported controls specified in <code>EqualizerTypeSpecific</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EqualizerSupportedControls.CAN_CONTROL_FREQUENCY">
<td><h3 id="EqualizerSupportedControls.CAN_CONTROL_FREQUENCY" class="add-link hide-from-toc">CAN_CONTROL_FREQUENCY</h3></td>
            <td>1</td>
            <td><p>If included, the <code>frequency</code> of the equalizer bands can be changed with
<code>SetProcessingElement</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.CAN_CONTROL_Q">
<td><h3 id="EqualizerSupportedControls.CAN_CONTROL_Q" class="add-link hide-from-toc">CAN_CONTROL_Q</h3></td>
            <td>2</td>
            <td><p>If included, the <code>q</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_PEAK">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_PEAK" class="add-link hide-from-toc">SUPPORTS_TYPE_PEAK</h3></td>
            <td>4</td>
            <td><p>If included, the <code>type</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>
to <code>EqualizerBandType</code> <code>PEAK</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_NOTCH">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_NOTCH" class="add-link hide-from-toc">SUPPORTS_TYPE_NOTCH</h3></td>
            <td>8</td>
            <td><p>If included, the <code>type</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>
to <code>EqualizerBandType</code> <code>NOTCH</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_CUT">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_CUT" class="add-link hide-from-toc">SUPPORTS_TYPE_LOW_CUT</h3></td>
            <td>16</td>
            <td><p>If included, the <code>type</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>
to <code>EqualizerBandType</code> <code>LOW_CUT</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_CUT">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_CUT" class="add-link hide-from-toc">SUPPORTS_TYPE_HIGH_CUT</h3></td>
            <td>32</td>
            <td><p>If included, the <code>type</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>
to <code>EqualizerBandType</code> <code>HIGH_CUT</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_SHELF">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_SHELF" class="add-link hide-from-toc">SUPPORTS_TYPE_LOW_SHELF</h3></td>
            <td>64</td>
            <td><p>If included, the <code>type</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>
to <code>EqualizerBandType</code> <code>LOW_SHELF</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_SHELF">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_SHELF" class="add-link hide-from-toc">SUPPORTS_TYPE_HIGH_SHELF</h3></td>
            <td>128</td>
            <td><p>If included, the <code>type</code> of the equalizer bands can be changed with <code>SetProcessingElement</code>
to <code>EqualizerBandType</code> <code>HIGH_SHELF</code>.</p>
</td>
        </tr>
</table>

## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CLOCK_DOMAIN_EXTERNAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=21">CLOCK_DOMAIN_EXTERNAL</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="CLOCK_DOMAIN_MONOTONIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=20">CLOCK_DOMAIN_MONOTONIC</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_CHANNELS_IN_RING_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=10">MAX_COUNT_CHANNELS_IN_RING_BUFFER</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_CHANNEL_SETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=12">MAX_COUNT_CHANNEL_SETS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=9">MAX_COUNT_DAI_FORMATS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_SUPPORTED_BITS_PER_SAMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=11">MAX_COUNT_DAI_SUPPORTED_BITS_PER_SAMPLE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_SUPPORTED_BITS_PER_SLOT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=10">MAX_COUNT_DAI_SUPPORTED_BITS_PER_SLOT</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_SUPPORTED_FRAME_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=8">MAX_COUNT_DAI_SUPPORTED_FRAME_FORMATS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_SUPPORTED_NUMBER_OF_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=6">MAX_COUNT_DAI_SUPPORTED_NUMBER_OF_CHANNELS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_SUPPORTED_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=9">MAX_COUNT_DAI_SUPPORTED_RATES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_SUPPORTED_SAMPLE_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=7">MAX_COUNT_DAI_SUPPORTED_SAMPLE_FORMATS</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_EQUALIZER_BANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=13">MAX_COUNT_EQUALIZER_BANDS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=17">MAX_COUNT_FORMATS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_PROCESSING_ELEMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=10">MAX_COUNT_PROCESSING_ELEMENTS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_PROCESSING_ELEMENTS_EDGE_PAIRS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=12">MAX_COUNT_PROCESSING_ELEMENTS_EDGE_PAIRS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=15">MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=11">MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=14">MAX_COUNT_SUPPORTED_RATES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_SAMPLE_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=13">MAX_COUNT_SUPPORTED_SAMPLE_FORMATS</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=16">MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_TOPOLOGIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=11">MAX_COUNT_TOPOLOGIES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DAI_UI_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=8">MAX_DAI_UI_STRING_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/signal_processing.fidl;l=14">MAX_STRING_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_UI_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=9">MAX_UI_STRING_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="UNIQUE_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=8">UNIQUE_ID_SIZE</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="clock_domain">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream.fidl;l=19">clock_domain</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>