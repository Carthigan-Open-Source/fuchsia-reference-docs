<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.audio.controller

<p>This library contains protocols used by the <code>ffx audio</code> tool.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## DeviceControl {#DeviceControl}
*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=43)*
<p>Enumerate, query, and control audio devices from clients.</p>


### DeviceSetGainState {#DeviceControl.DeviceSetGainState}

<p>Sets the gain of the stream in decibels.</p>



#### Request {#DeviceControl.DeviceSetGainState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DeviceControlDeviceSetGainStateRequest'>DeviceControlDeviceSetGainStateRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DeviceControl.DeviceSetGainState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DeviceControl_DeviceSetGainState_Result'>DeviceControl_DeviceSetGainState_Result</a></code>
            </td>
        </tr>
</table>

## Player {#Player}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=11)*


### Play {#Player.Play}

<p>Read audio data from a socket in WAV format and play it to a destination.</p>
<p>Returns when all bytes have been read from the socket.</p>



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
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=11)*
<p>Cancels a <code>Recorder.Record</code> request.</p>


### Cancel {#RecordCanceler.Cancel}

<p>Stop recording and writing data on the output socket.</p>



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
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=17)*


### Record {#Recorder.Record}

<p>Record audio data and write it to a socket in WAV format.</p>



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

### Devfs  {#Devfs data-text="Devfs"}
*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=16)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Devfs.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Name'>Name</a></code>
            </td>
            <td><p>Name of this device's devfs node, e.g. <code>3d99d780</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Devfs.device_type">
            <td><code>device_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.audio.device/'>fuchsia.audio.device</a>/<a class='link' href='../fuchsia.audio.device/#DeviceType'>DeviceType</a></code>
            </td>
            <td><p>Device type.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceControl_DeviceSetGainState_Response  {#DeviceControl_DeviceSetGainState_Response data-text="DeviceControl_DeviceSetGainState_Response"}
*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=55)*

&lt;EMPTY&gt;

### DeviceRingBuffer  {#DeviceRingBuffer data-text="DeviceRingBuffer"}
*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=29)*
<p>Identifies a device ring buffer for playing/recording.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceRingBuffer.selector">
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#DeviceSelector'>DeviceSelector</a></code>
            </td>
            <td><p>The device that has a ring buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DeviceRingBuffer.ring_buffer_element_id">
            <td><code>ring_buffer_element_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#ElementId'>ElementId</a></code>
            </td>
            <td><p>The ID of an ENDPOINT (with type RING_BUFFER) signal processing element
of the desired ring buffer.</p>
<p>For Dai and StreamConfig devices, this should be
<code>fuchsia.audio.device.DEFAULT_RING_BUFFER_ELEMENT_ID</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Flexible  {#Flexible data-text="Flexible"}
*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=23)*

&lt;EMPTY&gt;

### Loopback  {#Loopback data-text="Loopback"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=45)*

&lt;EMPTY&gt;

### RecordCanceler_Cancel_Response  {#RecordCanceler_Cancel_Response data-text="RecordCanceler_Cancel_Response"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=13)*

&lt;EMPTY&gt;

### SystemMonotonic  {#SystemMonotonic data-text="SystemMonotonic"}
*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=26)*

&lt;EMPTY&gt;

### UltrasoundCapturer  {#UltrasoundCapturer data-text="UltrasoundCapturer"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=41)*

&lt;EMPTY&gt;


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.controller/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/types.fidl;l=8)*
<p>Error Codes for fuchsia.audio.controller methods.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.NOT_SUPPORTED">
<td><h3 id="Error.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>1</code></td>
            <td><p>The operation is not implemented, supported, or enabled.</p>
</td>
        </tr>
        <tr id="Error.UNKNOWN_FATAL">
<td><h3 id="Error.UNKNOWN_FATAL" class="add-link hide-from-toc">UNKNOWN_FATAL</h3></td>
            <td><code>2</code></td>
            <td><p>Some other problem occurred that cannot be classified using one of the
more specific statuses. Future requests to this method will also fail.</p>
</td>
        </tr>
        <tr id="Error.UNKNOWN_CAN_RETRY">
<td><h3 id="Error.UNKNOWN_CAN_RETRY" class="add-link hide-from-toc">UNKNOWN_CAN_RETRY</h3></td>
            <td><code>3</code></td>
            <td><p>Some other problem occurred, but there is reason to
believe this operation may succeed in the future.
Client can retry this request.</p>
</td>
        </tr>
        <tr id="Error.ARGUMENTS_MISSING">
<td><h3 id="Error.ARGUMENTS_MISSING" class="add-link hide-from-toc">ARGUMENTS_MISSING</h3></td>
            <td><code>4</code></td>
            <td><p>Necessary arguments missing on request.</p>
</td>
        </tr>
        <tr id="Error.INVALID_ARGUMENTS">
<td><h3 id="Error.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>5</code></td>
            <td><p>Unsupported arguments on request.</p>
</td>
        </tr>
        <tr id="Error.DEVICE_NOT_FOUND">
<td><h3 id="Error.DEVICE_NOT_FOUND" class="add-link hide-from-toc">DEVICE_NOT_FOUND</h3></td>
            <td><code>6</code></td>
            <td><p>Could not find a device matching client request parameters.</p>
</td>
        </tr>
        <tr id="Error.DEVICE_NOT_REACHABLE">
<td><h3 id="Error.DEVICE_NOT_REACHABLE" class="add-link hide-from-toc">DEVICE_NOT_REACHABLE</h3></td>
            <td><code>7</code></td>
            <td><p>Could not connect to device at specified location.</p>
</td>
        </tr>
</table>


## **TABLES**

### CustomClockConfig  {#CustomClockConfig data-text="CustomClockConfig"}


*Defined in [fuchsia.audio.controller/settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/settings.fidl;l=30)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CustomClockConfig.rate_adjust">
<td><h3 id="CustomClockConfig.rate_adjust" class="add-link hide-from-toc">1</h3></td>
            <td><code>rate_adjust</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Frequency rate adjustment to a clone of the system monotonic clock,
in parts per million relative to the system monotonic rate.</p>
<p>Must fall within [ZX_CLOCK_UPDATE_MIN_RATE_ADJUST, ZX_CLOCK_UPDATE_MAX_RATE_ADJUST].
For more info, see <code>zx_clock_update</code>.</p>
<p>Optional. If not specified, the reference clock's default rate is used.</p>
</td>
        </tr>
        <tr id="CustomClockConfig.offset">
<td><h3 id="CustomClockConfig.offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>offset</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Starting delta between the reference clock passed to AudioRenderer or Capturer
and the system monotonic clock.</p>
<p>Optional. If not specified, the reference clock offset is unchanged.</p>
</td>
        </tr>
</table>

### DeviceControlDeviceSetGainStateRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DeviceControlDeviceSetGainStateRequest data-text="DeviceControlDeviceSetGainStateRequest"}


*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=45)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceControlDeviceSetGainStateRequest.device">
<td><h3 id="DeviceControlDeviceSetGainStateRequest.device" class="add-link hide-from-toc">1</h3></td>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceSelector'>DeviceSelector</a></code>
            </td>
            <td><p>Id of the device to set the gain state.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DeviceControlDeviceSetGainStateRequest.gain_state">
<td><h3 id="DeviceControlDeviceSetGainStateRequest.gain_state" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#GainState'>GainState</a></code>
            </td>
            <td><p>Desired gain state.</p>
<p>Required.</p>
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


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=15)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PlayerPlayRequest.wav_source">
<td><h3 id="PlayerPlayRequest.wav_source" class="add-link hide-from-toc">1</h3></td>
            <td><code>wav_source</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Socket for the client to send audio data in WAV format.</p>
<p>The client should transmit an entire file, then close the socket.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PlayerPlayRequest.destination">
<td><h3 id="PlayerPlayRequest.destination" class="add-link hide-from-toc">2</h3></td>
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='#PlayDestination'>PlayDestination</a></code>
            </td>
            <td><p>The destination to which to play the audio.</p>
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
<p>Optional. If not specified, use unity gain unmuted, and no other gain
processing enabled.</p>
</td>
        </tr>
        <tr id="PlayerPlayRequest.active_channels_bitmask">
<td><h3 id="PlayerPlayRequest.active_channels_bitmask" class="add-link hide-from-toc">4</h3></td>
            <td><code>active_channels_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Channels to enable during playback.</p>
<p>Optional. If not specified, the active-channels configuration is not changed.</p>
</td>
        </tr>
</table>

### Player_Play_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Player_Play_Response data-text="Player_Play_Response"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=77)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Player_Play_Response.bytes_processed">
<td><h3 id="Player_Play_Response.bytes_processed" class="add-link hide-from-toc">1</h3></td>
            <td><code>bytes_processed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of bytes sent to destination.</p>
</td>
        </tr>
</table>

### RecorderRecordRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RecorderRecordRequest data-text="RecorderRecordRequest"}


*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=19)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RecorderRecordRequest.source">
<td><h3 id="RecorderRecordRequest.source" class="add-link hide-from-toc">1</h3></td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#RecordSource'>RecordSource</a></code>
            </td>
            <td><p>The source from which to record the audio.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.stream_type">
<td><h3 id="RecorderRecordRequest.stream_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>stream_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioStreamType'>AudioStreamType</a></code>
            </td>
            <td><p>The stream format in which to record the audio.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.duration">
<td><h3 id="RecorderRecordRequest.duration" class="add-link hide-from-toc">3</h3></td>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Duration in nanoseconds to record audio data.</p>
<p>If not specified, <code>Recorder</code> will record and write data to the
socket until it receives a stop signal on <code>canceler</code>.</p>
<p>If present, the record request is still cancelable via <code>canceler</code>.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.canceler">
<td><h3 id="RecorderRecordRequest.canceler" class="add-link hide-from-toc">4</h3></td>
            <td><code>canceler</code></td>
            <td>
                <code>server_end:<a class='link' href='#RecordCanceler'>RecordCanceler</a></code>
            </td>
            <td><p>Handle to signal when to stop sending data back to the client.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.gain_settings">
<td><h3 id="RecorderRecordRequest.gain_settings" class="add-link hide-from-toc">5</h3></td>
            <td><code>gain_settings</code></td>
            <td>
                <code><a class='link' href='#GainSettings'>GainSettings</a></code>
            </td>
            <td><p>Record gain settings.</p>
<p>Only used for the <code>capturer</code> and <code>loopback</code> sources.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.buffer_size">
<td><h3 id="RecorderRecordRequest.buffer_size" class="add-link hide-from-toc">6</h3></td>
            <td><code>buffer_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Buffer size.</p>
<p>Optional. If not specified, defaults to a size that is enough to
hold one second of audio data.</p>
</td>
        </tr>
        <tr id="RecorderRecordRequest.wav_data">
<td><h3 id="RecorderRecordRequest.wav_data" class="add-link hide-from-toc">7</h3></td>
            <td><code>wav_data</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Sink for audio data.</p>
<p>The captured data here will be written here as a complete WAV file.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### Recorder_Record_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Recorder_Record_Response data-text="Recorder_Record_Response"}


*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=90)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Recorder_Record_Response.bytes_processed">
<td><h3 id="Recorder_Record_Response.bytes_processed" class="add-link hide-from-toc">1</h3></td>
            <td><code>bytes_processed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of bytes read from the source.</p>
</td>
        </tr>
        <tr id="Recorder_Record_Response.packets_processed">
<td><h3 id="Recorder_Record_Response.packets_processed" class="add-link hide-from-toc">2</h3></td>
            <td><code>packets_processed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If applicable, number of packets read from an <code>AudioCapturer</code>.</p>
</td>
        </tr>
        <tr id="Recorder_Record_Response.late_wakeups">
<td><h3 id="Recorder_Record_Response.late_wakeups" class="add-link hide-from-toc">3</h3></td>
            <td><code>late_wakeups</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If applicable, number of times the capturer woke up too late to
read valid data from the device.</p>
<p>If this is non-zero, some data was lost and replaced with silence.</p>
</td>
        </tr>
</table>

### StandardCapturerConfig  {#StandardCapturerConfig data-text="StandardCapturerConfig"}


*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=27)*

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
            <td><p>The reference clock type used by the stream.</p>
<p>Optional. If not specified, the default reference clock
provided by the capturer is used.</p>
</td>
        </tr>
</table>

### StandardRendererConfig  {#StandardRendererConfig data-text="StandardRendererConfig"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=30)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StandardRendererConfig.usage">
<td><h3 id="StandardRendererConfig.usage" class="add-link hide-from-toc">1</h3></td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage'>AudioRenderUsage</a></code>
            </td>
            <td><p>The usage of the audio stream.</p>
<p>One of 'usage' or 'usage2' is required.</p>
</td>
        </tr>
        <tr id="StandardRendererConfig.clock">
<td><h3 id="StandardRendererConfig.clock" class="add-link hide-from-toc">2</h3></td>
            <td><code>clock</code></td>
            <td>
                <code><a class='link' href='#ClockType'>ClockType</a></code>
            </td>
            <td><p>The reference clock type used by the stream.</p>
<p>Optional. If not specified, the default reference clock
provided by the renderer is used.</p>
</td>
        </tr>
        <tr id="StandardRendererConfig.packet_count">
<td><h3 id="StandardRendererConfig.packet_count" class="add-link hide-from-toc">3</h3></td>
            <td><code>packet_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>How many packets to use when sending data to the <code>AudioRenderer</code>.</p>
<p>Optional. If not specified, defaults to four packets.</p>
</td>
        </tr>
        <tr id="StandardRendererConfig.usage2">
<td><h3 id="StandardRendererConfig.usage2" class="add-link hide-from-toc">4</h3></td>
            <td><code>usage2</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage2'>AudioRenderUsage2</a></code>
            </td>
            <td><p>The usage of the audio stream.</p>
<p>One of 'usage' or 'usage2' is required.</p>
</td>
        </tr>
</table>

### UltrasoundRendererConfig  {#UltrasoundRendererConfig data-text="UltrasoundRendererConfig"}


*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=55)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UltrasoundRendererConfig.packet_count">
<td><h3 id="UltrasoundRendererConfig.packet_count" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>How many packets to use when sending data to the <code>AudioRenderer</code>.</p>
<p>Optional. If not specified, defaults to four packets.</p>
</td>
        </tr>
</table>


## **UNIONS**

### CapturerConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapturerConfig data-text="CapturerConfig"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapturerConfig.standard_capturer">
<td><h3 id="CapturerConfig.standard_capturer" class="add-link hide-from-toc">1</h3></td>
            <td><code>standard_capturer</code></td>
            <td>
                <code><a class='link' href='#StandardCapturerConfig'>StandardCapturerConfig</a></code>
            </td>
            <td><p><code>AudioCapturer</code> for standard frequencies.</p>
</td>
        </tr>
        <tr id="CapturerConfig.ultrasound_capturer">
<td><h3 id="CapturerConfig.ultrasound_capturer" class="add-link hide-from-toc">2</h3></td>
            <td><code>ultrasound_capturer</code></td>
            <td>
                <code><a class='link' href='#UltrasoundCapturer'>UltrasoundCapturer</a></code>
            </td>
            <td><p><code>AudioCapturer</code> for ultrasonic frequencies.</p>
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
        <tr id="ClockType.system_monotonic">
<td><h3 id="ClockType.system_monotonic" class="add-link hide-from-toc">2</h3></td>
            <td><code>system_monotonic</code></td>
            <td>
                <code><a class='link' href='#SystemMonotonic'>SystemMonotonic</a></code>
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

### DeviceControl_DeviceSetGainState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DeviceControl_DeviceSetGainState_Result data-text="DeviceControl_DeviceSetGainState_Result"}
*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceControl_DeviceSetGainState_Result.response">
<td><h3 id="DeviceControl_DeviceSetGainState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceControl_DeviceSetGainState_Response'>DeviceControl_DeviceSetGainState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceControl_DeviceSetGainState_Result.err">
<td><h3 id="DeviceControl_DeviceSetGainState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceControl_DeviceSetGainState_Result.framework_err">
<td><h3 id="DeviceControl_DeviceSetGainState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DeviceSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DeviceSelector data-text="DeviceSelector"}
*Defined in [fuchsia.audio.controller/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/device.fidl;l=14)*
<p>Identifies an audio device.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceSelector.devfs">
<td><h3 id="DeviceSelector.devfs" class="add-link hide-from-toc">1</h3></td>
            <td><code>devfs</code></td>
            <td>
                <code><a class='link' href='#Devfs'>Devfs</a></code>
            </td>
            <td><p>Driver node in devfs, e.g. <code>/dev/class/audio-input/3d99d780</code>.</p>
</td>
        </tr>
        <tr id="DeviceSelector.registry">
<td><h3 id="DeviceSelector.registry" class="add-link hide-from-toc">2</h3></td>
            <td><code>registry</code></td>
            <td>
                <code><a class='link' href='../fuchsia.audio.device/'>fuchsia.audio.device</a>/<a class='link' href='../fuchsia.audio.device/#TokenId'>TokenId</a></code>
            </td>
            <td><p>A device available through the <code>fuchsia.audio.device/Registry</code> protocol.</p>
</td>
        </tr>
</table>

### PlayDestination [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlayDestination data-text="PlayDestination"}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlayDestination.renderer">
<td><h3 id="PlayDestination.renderer" class="add-link hide-from-toc">1</h3></td>
            <td><code>renderer</code></td>
            <td>
                <code><a class='link' href='#RendererConfig'>RendererConfig</a></code>
            </td>
            <td><p>Create an <code>AudioRenderer</code> using the audio_core API and play audio through it.</p>
</td>
        </tr>
        <tr id="PlayDestination.device_ring_buffer">
<td><h3 id="PlayDestination.device_ring_buffer" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_ring_buffer</code></td>
            <td>
                <code><a class='link' href='#DeviceRingBuffer'>DeviceRingBuffer</a></code>
            </td>
            <td><p>A device ring buffer.</p>
</td>
        </tr>
</table>

### Player_Play_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Player_Play_Result data-text="Player_Play_Result"}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=77)*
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
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Player_Play_Result.framework_err">
<td><h3 id="Player_Play_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RecordCanceler_Cancel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RecordCanceler_Cancel_Result data-text="RecordCanceler_Cancel_Result"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=13)*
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

### RecordSource [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RecordSource data-text="RecordSource"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RecordSource.capturer">
<td><h3 id="RecordSource.capturer" class="add-link hide-from-toc">1</h3></td>
            <td><code>capturer</code></td>
            <td>
                <code><a class='link' href='#CapturerConfig'>CapturerConfig</a></code>
            </td>
            <td><p>An audio_core <code>AudioCapturer</code> protocol connection.</p>
</td>
        </tr>
        <tr id="RecordSource.loopback">
<td><h3 id="RecordSource.loopback" class="add-link hide-from-toc">2</h3></td>
            <td><code>loopback</code></td>
            <td>
                <code><a class='link' href='#Loopback'>Loopback</a></code>
            </td>
            <td><p>An audio_core <code>AudioCapturer</code> protocol connection with loopback enabled.</p>
</td>
        </tr>
        <tr id="RecordSource.device_ring_buffer">
<td><h3 id="RecordSource.device_ring_buffer" class="add-link hide-from-toc">3</h3></td>
            <td><code>device_ring_buffer</code></td>
            <td>
                <code><a class='link' href='#DeviceRingBuffer'>DeviceRingBuffer</a></code>
            </td>
            <td><p>A device ring buffer.</p>
</td>
        </tr>
</table>

### Recorder_Record_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Recorder_Record_Result data-text="Recorder_Record_Result"}
*Defined in [fuchsia.audio.controller/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/record.fidl;l=90)*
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
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recorder_Record_Result.framework_err">
<td><h3 id="Recorder_Record_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RendererConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RendererConfig data-text="RendererConfig"}
*Defined in [fuchsia.audio.controller/play.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.controller/play.fidl;l=28)*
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



