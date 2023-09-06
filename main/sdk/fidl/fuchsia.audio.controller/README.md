<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.audio.controller

<p>This library contains protocols used by the <code>ffx audio</code> tool only.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## AudioDaemon {#AudioDaemon}
*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=65)*
<p>The main entry point for ffx audio.</p>


### DeviceInfo {#AudioDaemon.DeviceInfo}

<p>Returns details about a specific audio device.</p>



#### Request {#AudioDaemon.DeviceInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioDaemonDeviceInfoRequest'>AudioDaemonDeviceInfoRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#AudioDaemon.DeviceInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioDaemon_DeviceInfo_Result'>AudioDaemon_DeviceInfo_Result</a></code>
            </td>
        </tr>
</table>

### DeviceSetGainState {#AudioDaemon.DeviceSetGainState}

<p>Sets the gain of the stream in decibels.</p>



#### Request {#AudioDaemon.DeviceSetGainState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioDaemonDeviceSetGainStateRequest'>AudioDaemonDeviceSetGainStateRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#AudioDaemon.DeviceSetGainState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioDaemon_DeviceSetGainState_Result'>AudioDaemon_DeviceSetGainState_Result</a></code>
            </td>
        </tr>
</table>

### ListDevices {#AudioDaemon.ListDevices}

<p>Lists all available audio devices on target.</p>



#### Request {#AudioDaemon.ListDevices_Request}

&lt;EMPTY&gt;


#### Response {#AudioDaemon.ListDevices_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioDaemon_ListDevices_Result'>AudioDaemon_ListDevices_Result</a></code>
            </td>
        </tr>
</table>

## Player {#Player}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=54)*


### Play {#Player.Play}

<p>Plays audio data from socket on either an <code>AudioRenderer</code> or on device ring buffer.
Returns sockets for transmitting info back to stdout and stderr on host.</p>



#### Request {#Player.Play_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlayerPlayRequest'>PlayerPlayRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Player.Play_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Player_Play_Result'>Player_Play_Result</a></code>
            </td>
        </tr>
</table>

## RecordCanceler {#RecordCanceler}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=46)*
<p>Cancels an RecordRequest.</p>


### Cancel {#RecordCanceler.Cancel}

<p>Finish sending audio data back to the client.</p>



#### Request {#RecordCanceler.Cancel_Request}

&lt;EMPTY&gt;


#### Response {#RecordCanceler.Cancel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RecordCanceler_Cancel_Result'>RecordCanceler_Cancel_Result</a></code>
            </td>
        </tr>
</table>

## Recorder {#Recorder}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=52)*


### Record {#Recorder.Record}

<p>Records audio data from either an <code>AudioCapturer</code> or device ring buffer.
Returns sockets containing audio data and errors back to host.</p>



#### Request {#Recorder.Record_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RecorderRecordRequest'>RecorderRecordRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Recorder.Record_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Recorder_Record_Result'>Recorder_Record_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### AudioDaemon_DeviceSetGainState_Response  {#AudioDaemon_DeviceSetGainState_Response data-text="AudioDaemon_DeviceSetGainState_Response"}
*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=100)*

&lt;EMPTY&gt;

### Flexible  {#Flexible data-text="Flexible"}
*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=23)*

&lt;EMPTY&gt;

### Loopback  {#Loopback data-text="Loopback"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=16)*

&lt;EMPTY&gt;

### Monotonic  {#Monotonic data-text="Monotonic"}
*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=26)*

&lt;EMPTY&gt;

### RecordCanceler_Cancel_Response  {#RecordCanceler_Cancel_Response data-text="RecordCanceler_Cancel_Response"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=48)*

&lt;EMPTY&gt;

### UltrasoundCapturer  {#UltrasoundCapturer data-text="UltrasoundCapturer"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=28)*

&lt;EMPTY&gt;



## **TABLES**

### AudioDaemonDeviceInfoRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AudioDaemonDeviceInfoRequest data-text="AudioDaemonDeviceInfoRequest"}


*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=76)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemonDeviceInfoRequest.device">
<td><h3 id="AudioDaemonDeviceInfoRequest.device" class="add-link hide-from-toc">1</h3></td>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceSelector'>DeviceSelector</a></code>
            </td>
            <td><p>Id of device to retrieve information about, and
whether it is an input or output device.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### AudioDaemonDeviceSetGainStateRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AudioDaemonDeviceSetGainStateRequest data-text="AudioDaemonDeviceSetGainStateRequest"}


*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=90)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemonDeviceSetGainStateRequest.device">
<td><h3 id="AudioDaemonDeviceSetGainStateRequest.device" class="add-link hide-from-toc">1</h3></td>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceSelector'>DeviceSelector</a></code>
            </td>
            <td><p>Id of the device to set the gain state.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="AudioDaemonDeviceSetGainStateRequest.gain_state">
<td><h3 id="AudioDaemonDeviceSetGainStateRequest.gain_state" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#GainState'>GainState</a></code>
            </td>
            <td><p>Desired gain state.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### AudioDaemon_DeviceInfo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AudioDaemon_DeviceInfo_Response data-text="AudioDaemon_DeviceInfo_Response"}


*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=82)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemon_DeviceInfo_Response.device_info">
<td><h3 id="AudioDaemon_DeviceInfo_Response.device_info" class="add-link hide-from-toc">1</h3></td>
            <td><code>device_info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
            <td><p>Information about the device.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### AudioDaemon_ListDevices_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AudioDaemon_ListDevices_Response data-text="AudioDaemon_ListDevices_Response"}


*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=68)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemon_ListDevices_Response.devices">
<td><h3 id="AudioDaemon_ListDevices_Response.devices" class="add-link hide-from-toc">1</h3></td>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceSelector'>DeviceSelector</a>&gt;[256]</code>
            </td>
            <td><p>List of available devices, sorted by name.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### CustomClockConfig  {#CustomClockConfig data-text="CustomClockConfig"}


*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=34)*
<p>Configuration for the custom reference clock passed to an <code>AudioRenderer</code> or <code>AudioCapturer</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CustomClockConfig.rate_adjust">
<td><h3 id="CustomClockConfig.rate_adjust" class="add-link hide-from-toc">1</h3></td>
            <td><code>rate_adjust</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Frequency rate adjustment to a clone of the system monotonic clock.
Given in parts per million relative to the system monotonic rate.
Must fall within [ZX_CLOCK_UPDATE_MIN_RATE_ADJUST, ZX_CLOCK_UPDATE_MAX_RATE_ADJUST].
For more info, see <code>zx_clock_update</code>. If not specified, use the reference clock's
default rate.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CustomClockConfig.offset">
<td><h3 id="CustomClockConfig.offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>offset</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Starting delta between the reference clock passed to AudioRenderer or Capturer
and the system monotonic clock. If not specified, do not adjust reference clock offset.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### DeviceSelector  {#DeviceSelector data-text="DeviceSelector"}


*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=47)*
<p>Identifies which device to retrieve information about.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceSelector.is_input">
<td><h3 id="DeviceSelector.is_input" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether device is input or output.</p>
<p>Required. Future device types may not require this field.</p>
</td>
        </tr>
        <tr id="DeviceSelector.id">
<td><h3 id="DeviceSelector.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Path'>Path</a></code>
            </td>
            <td><p>ID of device.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DeviceSelector.device_type">
<td><h3 id="DeviceSelector.device_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>device_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#DeviceType'>DeviceType</a></code>
            </td>
            <td><p>Device type. If not specified, defaults to StreamConfig.</p>
</td>
        </tr>
</table>

### GainSettings  {#GainSettings data-text="GainSettings"}


*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=8)*
<p>Gain settings.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainSettings.mute">
<td><h3 id="GainSettings.mute" class="add-link hide-from-toc">1</h3></td>
            <td><code>mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to mute the audio stream. If unspecified, do not adjust the existing mute value.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="GainSettings.gain">
<td><h3 id="GainSettings.gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain level in dB. If unspecified, do not adjust stream or device gain.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### PlayerPlayRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PlayerPlayRequest data-text="PlayerPlayRequest"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=57)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PlayerPlayRequest.socket">
<td><h3 id="PlayerPlayRequest.socket" class="add-link hide-from-toc">1</h3></td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Socket for audio data. Should transmit entire file in WAV format.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PlayerPlayRequest.location">
<td><h3 id="PlayerPlayRequest.location" class="add-link hide-from-toc">2</h3></td>
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='#PlayLocation'>PlayLocation</a></code>
            </td>
            <td><p>Play on device ring buffer or AudioRenderer.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PlayerPlayRequest.gain_settings">
<td><h3 id="PlayerPlayRequest.gain_settings" class="add-link hide-from-toc">3</h3></td>
            <td><code>gain_settings</code></td>
            <td>
                <code><a class='link' href='#GainSettings'>GainSettings</a></code>
            </td>
            <td><p>Play settings.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### Player_Play_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Player_Play_Response data-text="Player_Play_Response"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=72)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Player_Play_Response.stdout">
<td><h3 id="Player_Play_Response.stdout" class="add-link hide-from-toc">1</h3></td>
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Information from daemon component for ffx plugin to display.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Player_Play_Response.stderr">
<td><h3 id="Player_Play_Response.stderr" class="add-link hide-from-toc">2</h3></td>
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Errors from daemon component for ffx plugin to display.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RecorderRecordRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RecorderRecordRequest data-text="RecorderRecordRequest"}


*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=55)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RecorderRecordRequest.location">
<td><h3 id="RecorderRecordRequest.location" class="add-link hide-from-toc">1</h3></td>
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='#RecordLocation'>RecordLocation</a></code>
            </td>
            <td><p>Record from <code>AudioCapturer</code> or ring buffer.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.stream_type">
<td><h3 id="RecorderRecordRequest.stream_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>stream_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioStreamType'>AudioStreamType</a></code>
            </td>
            <td><p>Streamtype.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.duration">
<td><h3 id="RecorderRecordRequest.duration" class="add-link hide-from-toc">3</h3></td>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Duration in nanoseconds to record audio data. If not specified, daemon will send
data back to ffx client until it receives a stop signal following a keypress.
If present, the record request is still cancelable via handle below.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.canceler">
<td><h3 id="RecorderRecordRequest.canceler" class="add-link hide-from-toc">4</h3></td>
            <td><code>canceler</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#RecordCanceler'>RecordCanceler</a>&gt;</code>
            </td>
            <td><p>Handle to signal when to stop sending data back to ffx client.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.gain_settings">
<td><h3 id="RecorderRecordRequest.gain_settings" class="add-link hide-from-toc">5</h3></td>
            <td><code>gain_settings</code></td>
            <td>
                <code><a class='link' href='#GainSettings'>GainSettings</a></code>
            </td>
            <td><p>Record gain settings. If not specified, AudioCapturer's defaults will apply.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.buffer_size">
<td><h3 id="RecorderRecordRequest.buffer_size" class="add-link hide-from-toc">6</h3></td>
            <td><code>buffer_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Buffer size. If not specified, allocate enough to hold one second of audio data.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### Recorder_Record_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Recorder_Record_Response data-text="Recorder_Record_Response"}


*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=87)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Recorder_Record_Response.stdout">
<td><h3 id="Recorder_Record_Response.stdout" class="add-link hide-from-toc">1</h3></td>
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Contains audio data in the form of a complete WAV file.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Recorder_Record_Response.stderr">
<td><h3 id="Recorder_Record_Response.stderr" class="add-link hide-from-toc">2</h3></td>
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Errors from daemon component for ffx plugin to display.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### StandardCapturerConfig  {#StandardCapturerConfig data-text="StandardCapturerConfig"}


*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=32)*
<p>Configuration parameters for creating an <code>AudioCapturer</code> for the standard frequency range.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StandardCapturerConfig.usage">
<td><h3 id="StandardCapturerConfig.usage" class="add-link hide-from-toc">1</h3></td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioCaptureUsage'>AudioCaptureUsage</a></code>
            </td>
            <td><p>The usage of the audio stream.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StandardCapturerConfig.clock">
<td><h3 id="StandardCapturerConfig.clock" class="add-link hide-from-toc">2</h3></td>
            <td><code>clock</code></td>
            <td>
                <code><a class='link' href='#ClockType'>ClockType</a></code>
            </td>
            <td><p>The reference clock type used by the stream. If unspecified, use the default
reference clock provided by the capturer.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### StandardRendererConfig  {#StandardRendererConfig data-text="StandardRendererConfig"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=29)*
<p>Configuration parameters for creating an <code>AudioRenderer</code> for the standard frequency range.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StandardRendererConfig.usage">
<td><h3 id="StandardRendererConfig.usage" class="add-link hide-from-toc">1</h3></td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage'>AudioRenderUsage</a></code>
            </td>
            <td><p>The usage of the audio stream.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StandardRendererConfig.clock">
<td><h3 id="StandardRendererConfig.clock" class="add-link hide-from-toc">2</h3></td>
            <td><code>clock</code></td>
            <td>
                <code><a class='link' href='#ClockType'>ClockType</a></code>
            </td>
            <td><p>The reference clock type used by the stream. If unspecified, use the default
reference clock provided by the renderer.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="StandardRendererConfig.packet_count">
<td><h3 id="StandardRendererConfig.packet_count" class="add-link hide-from-toc">3</h3></td>
            <td><code>packet_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>How many packets to use when sending data to an <code>AudioRenderer</code>.
Optional. If not specified, AudioDaemon will use four packets.</p>
</td>
        </tr>
</table>

### StreamConfigDeviceInfo  {#StreamConfigDeviceInfo data-text="StreamConfigDeviceInfo"}


*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=23)*
<p>Information about a device that supports the fuchsia.hardware.audio/StreamConfig protocol.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamConfigDeviceInfo.stream_properties">
<td><h3 id="StreamConfigDeviceInfo.stream_properties" class="add-link hide-from-toc">1</h3></td>
            <td><code>stream_properties</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#StreamProperties'>StreamProperties</a></code>
            </td>
            <td><p>Top level static properties of the stream.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamConfigDeviceInfo.supported_formats">
<td><h3 id="StreamConfigDeviceInfo.supported_formats" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#SupportedFormats'>SupportedFormats</a>&gt;[64]</code>
            </td>
            <td><p>Supported formats.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamConfigDeviceInfo.gain_state">
<td><h3 id="StreamConfigDeviceInfo.gain_state" class="add-link hide-from-toc">3</h3></td>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#GainState'>GainState</a></code>
            </td>
            <td><p>Gain state.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamConfigDeviceInfo.plug_state">
<td><h3 id="StreamConfigDeviceInfo.plug_state" class="add-link hide-from-toc">4</h3></td>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#PlugState'>PlugState</a></code>
            </td>
            <td><p>Plug state.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### UltrasoundRendererConfig  {#UltrasoundRendererConfig data-text="UltrasoundRendererConfig"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=47)*
<p>Configuration parameters for creating an <code>AudioRenderer</code> for the standard frequency range.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UltrasoundRendererConfig.packet_count">
<td><h3 id="UltrasoundRendererConfig.packet_count" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>How many packets to use when sending data to an <code>AudioRenderer</code>.
Optional. If not specified, AudioDaemon will use four packets.</p>
</td>
        </tr>
</table>


## **UNIONS**

### AudioDaemon_DeviceInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AudioDaemon_DeviceInfo_Result data-text="AudioDaemon_DeviceInfo_Result"}
*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemon_DeviceInfo_Result.response">
<td><h3 id="AudioDaemon_DeviceInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioDaemon_DeviceInfo_Response'>AudioDaemon_DeviceInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioDaemon_DeviceInfo_Result.err">
<td><h3 id="AudioDaemon_DeviceInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### AudioDaemon_DeviceSetGainState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AudioDaemon_DeviceSetGainState_Result data-text="AudioDaemon_DeviceSetGainState_Result"}
*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemon_DeviceSetGainState_Result.response">
<td><h3 id="AudioDaemon_DeviceSetGainState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioDaemon_DeviceSetGainState_Response'>AudioDaemon_DeviceSetGainState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioDaemon_DeviceSetGainState_Result.err">
<td><h3 id="AudioDaemon_DeviceSetGainState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### AudioDaemon_ListDevices_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AudioDaemon_ListDevices_Result data-text="AudioDaemon_ListDevices_Result"}
*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=68)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDaemon_ListDevices_Result.response">
<td><h3 id="AudioDaemon_ListDevices_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioDaemon_ListDevices_Response'>AudioDaemon_ListDevices_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioDaemon_ListDevices_Result.err">
<td><h3 id="AudioDaemon_ListDevices_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### CapturerConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapturerConfig data-text="CapturerConfig"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=23)*
<p>Selection of the frequency range than an <code>AudioCapturer</code> can read.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapturerConfig.standard_capturer">
<td><h3 id="CapturerConfig.standard_capturer" class="add-link hide-from-toc">1</h3></td>
            <td><code>standard_capturer</code></td>
            <td>
                <code><a class='link' href='#StandardCapturerConfig'>StandardCapturerConfig</a></code>
            </td>
            <td><p>AudioCapturer for standard frequencies.</p>
</td>
        </tr>
        <tr id="CapturerConfig.ultrasound_capturer">
<td><h3 id="CapturerConfig.ultrasound_capturer" class="add-link hide-from-toc">2</h3></td>
            <td><code>ultrasound_capturer</code></td>
            <td>
                <code><a class='link' href='#UltrasoundCapturer'>UltrasoundCapturer</a></code>
            </td>
            <td><p>AudioCapturer for ultrasonic frequencies.</p>
</td>
        </tr>
</table>

### ClockType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockType data-text="ClockType"}
*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=21)*
<p>Reference clock options for an <code>AudioRenderer</code> or <code>AudioCapturer</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockType.flexible">
<td><h3 id="ClockType.flexible" class="add-link hide-from-toc">1</h3></td>
            <td><code>flexible</code></td>
            <td>
                <code><a class='link' href='#Flexible'>Flexible</a></code>
            </td>
            <td><p>Use a flexible clock.</p>
</td>
        </tr>
        <tr id="ClockType.monotonic">
<td><h3 id="ClockType.monotonic" class="add-link hide-from-toc">2</h3></td>
            <td><code>monotonic</code></td>
            <td>
                <code><a class='link' href='#Monotonic'>Monotonic</a></code>
            </td>
            <td><p>Use the system monotonic clock.</p>
</td>
        </tr>
        <tr id="ClockType.custom">
<td><h3 id="ClockType.custom" class="add-link hide-from-toc">3</h3></td>
            <td><code>custom</code></td>
            <td>
                <code><a class='link' href='#CustomClockConfig'>CustomClockConfig</a></code>
            </td>
            <td><p>Use a monotonic clock with possible rate adjustment and offset relative to the system
monotonic clock.</p>
</td>
        </tr>
</table>

### DeviceInfo [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DeviceInfo data-text="DeviceInfo"}
*Defined in [fuchsia.audio.controller/audio_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=17)*
<p>Information about a device.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceInfo.stream_config">
<td><h3 id="DeviceInfo.stream_config" class="add-link hide-from-toc">1</h3></td>
            <td><code>stream_config</code></td>
            <td>
                <code><a class='link' href='#StreamConfigDeviceInfo'>StreamConfigDeviceInfo</a></code>
            </td>
            <td><p>Device supports the fuchsia.hardware.audio/StreamConfig protocol.</p>
</td>
        </tr>
</table>

### PlayLocation [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlayLocation data-text="PlayLocation"}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=11)*
<p>Where to output audio data supplied by an ffx client.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlayLocation.renderer">
<td><h3 id="PlayLocation.renderer" class="add-link hide-from-toc">1</h3></td>
            <td><code>renderer</code></td>
            <td>
                <code><a class='link' href='#RendererConfig'>RendererConfig</a></code>
            </td>
            <td><p>Create an <code>AudioRenderer</code> using the audio_core API and play audio through it.</p>
</td>
        </tr>
        <tr id="PlayLocation.device_ring_buffer">
<td><h3 id="PlayLocation.device_ring_buffer" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_ring_buffer</code></td>
            <td>
                <code><a class='link' href='#DeviceSelector'>DeviceSelector</a></code>
            </td>
            <td><p>Write audio data directly to a device ring buffer.</p>
</td>
        </tr>
</table>

### Player_Play_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Player_Play_Result data-text="Player_Play_Result"}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=72)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Player_Play_Result.response">
<td><h3 id="Player_Play_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Player_Play_Response'>Player_Play_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Player_Play_Result.err">
<td><h3 id="Player_Play_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Player_Play_Result.transport_err">
<td><h3 id="Player_Play_Result.transport_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>transport_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RecordCanceler_Cancel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RecordCanceler_Cancel_Result data-text="RecordCanceler_Cancel_Result"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=48)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RecordCanceler_Cancel_Result.response">
<td><h3 id="RecordCanceler_Cancel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RecordCanceler_Cancel_Response'>RecordCanceler_Cancel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RecordCanceler_Cancel_Result.err">
<td><h3 id="RecordCanceler_Cancel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RecordLocation [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RecordLocation data-text="RecordLocation"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=11)*
<p>Where to read audio data from to send back to an ffx client.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RecordLocation.capturer">
<td><h3 id="RecordLocation.capturer" class="add-link hide-from-toc">1</h3></td>
            <td><code>capturer</code></td>
            <td>
                <code><a class='link' href='#CapturerConfig'>CapturerConfig</a></code>
            </td>
            <td><p>Create an audio_core <code>AudioCapturer</code> and record audio data from it.</p>
</td>
        </tr>
        <tr id="RecordLocation.loopback">
<td><h3 id="RecordLocation.loopback" class="add-link hide-from-toc">2</h3></td>
            <td><code>loopback</code></td>
            <td>
                <code><a class='link' href='#Loopback'>Loopback</a></code>
            </td>
            <td><p>Create an audio_core <code>AudioCapturer</code> with loopback and record audio data from it.</p>
</td>
        </tr>
        <tr id="RecordLocation.device_ring_buffer">
<td><h3 id="RecordLocation.device_ring_buffer" class="add-link hide-from-toc">3</h3></td>
            <td><code>device_ring_buffer</code></td>
            <td>
                <code><a class='link' href='#DeviceSelector'>DeviceSelector</a></code>
            </td>
            <td><p>Raad audio data directly from a device ring buffer.</p>
</td>
        </tr>
</table>

### Recorder_Record_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Recorder_Record_Result data-text="Recorder_Record_Result"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=87)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Recorder_Record_Result.response">
<td><h3 id="Recorder_Record_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Recorder_Record_Response'>Recorder_Record_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recorder_Record_Result.err">
<td><h3 id="Recorder_Record_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recorder_Record_Result.transport_err">
<td><h3 id="Recorder_Record_Result.transport_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>transport_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RendererConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RendererConfig data-text="RendererConfig"}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=20)*
<p>Selection of the frequency range than an <code>AudioRenderer</code> can write.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RendererConfig.standard_renderer">
<td><h3 id="RendererConfig.standard_renderer" class="add-link hide-from-toc">1</h3></td>
            <td><code>standard_renderer</code></td>
            <td>
                <code><a class='link' href='#StandardRendererConfig'>StandardRendererConfig</a></code>
            </td>
            <td><p>Renderer for standard frequencies.</p>
</td>
        </tr>
        <tr id="RendererConfig.ultrasound_renderer">
<td><h3 id="RendererConfig.ultrasound_renderer" class="add-link hide-from-toc">2</h3></td>
            <td><code>ultrasound_renderer</code></td>
            <td>
                <code><a class='link' href='#UltrasoundRendererConfig'>UltrasoundRendererConfig</a></code>
            </td>
            <td><p>Renderer for ultrasonic frequencies.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_COUNT_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/audio_proxy.fidl;l=14">MAX_COUNT_DEVICES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of audio devices in the system at any time.</p>
</td>
        </tr>
</table>
