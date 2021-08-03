<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.virtualaudio



## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.virtualaudio/virtual_audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=256)*

<p>This protocol is conceptually a base protocol to Device. It exposes the
methods used to specify the properties of a virtual audio device (its
configuration), before the virtual device is instantiated by the call to
<code>Add()</code>. Although the non-Add methods on this protocol can be called after
calling <code>Add()</code> (i.e., after Configuration has been converted into active
Device), this only changes how future Devices will be created; it has no
effect on already-created Devices.</p>


### AddFormatRange {#Configuration.AddFormatRange}

<p>Add a supported format range for this audio device. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, format ranges are returned by the driver in response to an
<code>AUDIO_STREAM_CMD_GET_FORMATS</code> command. sample_format_flags is of type
audio_sample_format_t, and rate_family_flags is a bit field of possible
constants beginning with <code>ASF_RANGE_FLAG_FPS_</code>. See audio.h for details.</p>


#### Request {#Configuration.AddFormatRange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sample_format_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>max_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>rate_family_flags</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### ClearFormatRanges {#Configuration.ClearFormatRanges}

<p>Remove the minimal format range that is added by default to all
configurations. As with <code>AddFormatRange()</code>, this method must be called
before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Configuration.ClearFormatRanges_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ResetConfiguration {#Configuration.ResetConfiguration}

<p>Return a configuration to its default settings. This call has no effect
on active devices. In other words, it must be called before calling
<code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Configuration.ResetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetClockDomain {#Configuration.SetClockDomain}



#### Request {#Configuration.SetClockDomain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetClockProperties {#Configuration.SetClockProperties}

<p>Set properties for this virtual device's clock. These include the clock
domain and the initial rate difference (in ppm) between its clock and
the local monotonic clock. The clock domain is an int32 provided by the
clock tree to an audio driver; special values for CLOCK_DOMAIN_MONOTONIC
[0], and CLOCK_DOMAIN_EXTERNAL [-1] (not locally controllable) are
defined in fuchsia.hardware.audio/stream.fidl. Other than -1, any
negative value for clock_domain is invalid and will be ignored. A
non-zero value for 'initial_rate_adjustment_ppm' is only valid (and will
only be accepted) if the clock_domain is NOT equal to 0. This method
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, the clock_domain value is returned by the driver in
response to an <code>AUDIO_STREAM_CMD_GET_CLOCK_DOMAIN</code> command, and the
clock rate is expressed in the timing, and values, of position
notifications. Neither clock domain nor position notifications are
directly exposed to clients by public APIs, but these are both used in
AudioCore's device (or more accurately, domain) clock recovery.</p>


#### Request {#Configuration.SetClockProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>initial_rate_adjustment_ppm</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetDeviceName {#Configuration.SetDeviceName}

<p>Set the virtual audio device's name. This corresponds to the value
associated with the device node for this virtual device. This must be
called before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Configuration.SetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetExternalDelay {#Configuration.SetExternalDelay}

<p>Set the virtual audio device's external delay, in nanoseconds. This must
be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device
is activated, this value is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command.</p>


#### Request {#Configuration.SetExternalDelay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>



### SetFifoDepth {#Configuration.SetFifoDepth}

<p>Set the virtual audio device's fifo depth, in bytes. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, the depth of its FIFO is returned by the driver in response
to an <code>AUDIO_RB_CMD_GET_FIFO_DEPTH</code> command on the ring buffer channel.</p>


#### Request {#Configuration.SetFifoDepth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fifo_depth_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetGainProperties {#Configuration.SetGainProperties}

<p>Set gain properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, gain
information is returned by the driver in an
<code>audio_stream_cmd_get_gain_resp</code> struct, in response to an
<code>AUDIO_STREAM_CMD_GET_GAIN</code> command. This information is exposed to
clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: returned
in an <code>AudioGainInfo</code> struct by <code>GetDeviceGain()</code> and the
<code>-&gt;OnDeviceGainChanged()</code> event.</p>


#### Request {#Configuration.SetGainProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetManufacturer {#Configuration.SetManufacturer}

<p>Set the virtual audio device's manufacturer name. Must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_MANUFACTURER</code>. This is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Configuration.SetManufacturer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetPlugProperties {#Configuration.SetPlugProperties}

<p>Set plug properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, plug
information is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This information is used by the
system when determining which device is default. This in turn is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in
<code>GetDevices()</code>, <code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and
the <code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Configuration.SetPlugProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>hardwired</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_notify</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetProduct {#Configuration.SetProduct}

<p>Set the virtual audio device's product name. This must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_PRODUCT</code>. This name is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Configuration.SetProduct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetRingBufferRestrictions {#Configuration.SetRingBufferRestrictions}

<p>Set restrictions for the device ring buffer. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, the
ring buffer and its size are returned by the driver in response to an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command on the ring buffer channel.
Note: both min_frames and max_frames must be multiples of modulo_frames.</p>


#### Request {#Configuration.SetRingBufferRestrictions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>modulo_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetUniqueId {#Configuration.SetUniqueId}

<p>Set the virtual audio device's unique ID, a 16-character string. This
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, this value is returned by the driver in response
to an <code>AUDIO_STREAM_CMD_GET_UNIQUE_ID</code> command. This value is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol:
returned in an <code>AudioDeviceInfo</code> struct by <code>GetDevices()</code> or
<code>-&gt;OnDeviceAdded()</code>.</p>


#### Request {#Configuration.SetUniqueId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>unique_id</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
        </tr></table>



## Control {#Control}
*Defined in [fuchsia.virtualaudio/virtual_audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=39)*

<p>This protocol provides the caller a high-level ON/OFF switch for overall
virtual audio functionality at the system level. When virtualaudio is
disabled, device configurations can be created and changed, but no devices
can be added. When virtualaudio is enabled, device configurations can again
be converted into devices by calling <code>Add()</code>.</p>


### Disable {#Control.Disable}

<p>Deactivate all active inputs/outputs; disallow subsequent activations.
This method's callback can be used as a mechanism to synchronize with
other asynchronous in-flight virtualaudio FIDL operations.</p>


#### Request {#Control.Disable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Control.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Enable {#Control.Enable}

<p>Allow inputs and outputs to be activated, but do not automatically
reactivate those previously deactivated by <code>Disable()</code>. Does not affect
existing Configs. By default, virtualaudio is enabled on system startup.
This method's callback can be used as a mechanism to synchronize with
other asynchronous in-flight virtualaudio FIDL operations.</p>


#### Request {#Control.Enable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Control.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetNumDevices {#Control.GetNumDevices}

<p>Return the number of active input and output virtual devices.
This method's callback can be used as a mechanism to synchronize with
other asynchronous in-flight virtualaudio FIDL operations.</p>


#### Request {#Control.GetNumDevices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Control.GetNumDevices_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_input_devices</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_output_devices</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## Device {#Device}
*Defined in [fuchsia.virtualaudio/virtual_audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=105)*

<p>This protocol represents the base functionality of active Input and Output
audio devices -- methods that are common to both protocols. This protocol,
as well as the contents of Output and Input, represent actions that can be
taken by an active device -- actions that should be immediately detected and
reacted upon by the audio subsystem.</p>


### Add {#Device.Add}

<p>Activate (<code>DdkAdd</code>) the virtual audio device as currently configured. A
device node will be published and detected by the AudioDeviceManager,
and a driver for the virtual device will be loaded and queried. Device
arrivals are exposed to clients by the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in <code>GetDevices()</code> and
the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Device.Add_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### AddFormatRange {#Device.AddFormatRange}

<p>Add a supported format range for this audio device. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, format ranges are returned by the driver in response to an
<code>AUDIO_STREAM_CMD_GET_FORMATS</code> command. sample_format_flags is of type
audio_sample_format_t, and rate_family_flags is a bit field of possible
constants beginning with <code>ASF_RANGE_FLAG_FPS_</code>. See audio.h for details.</p>


#### Request {#Device.AddFormatRange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sample_format_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>max_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>rate_family_flags</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### AdjustClockRate {#Device.AdjustClockRate}

<p>Immediately change the virtual device's clock rate, as expressed in the
timing and content of position notifications the driver emits.
'ppm_monotonic' cannot exceed [-1000,+1000]. Each rate change in rate is
standalone; i.e. successive rate changes are not cumulative.</p>


#### Request {#Device.AdjustClockRate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ppm_from_monotonic</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### ChangePlugState {#Device.ChangePlugState}

<p>Hot-plug or hot-unplug an active virtual device, at the specified time.
For devices marked as capable of asynchronously notifying the system of
plug changes, the driver will now send the values using
<code>AUDIO_STREAM_PLUG_DETECT_NOTIFY</code>. Else, values will be reflected when
the driver is next sent an <code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This
information is used by the system when determining which device is
default. This, in turn, is exposed to clients by the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in <code>GetDevices()</code>,
<code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and the
<code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Device.ChangePlugState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### ClearFormatRanges {#Device.ClearFormatRanges}

<p>Remove the minimal format range that is added by default to all
configurations. As with <code>AddFormatRange()</code>, this method must be called
before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Device.ClearFormatRanges_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBuffer {#Device.GetBuffer}

<p>Return details about the ring buffer that was established in response
to a client <code>AUDIO_RB_CMD_GET_BUFFER</code> command. This will only occur
after the client sets the format and retrieves other driver information.</p>


#### Request {#Device.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>num_ring_buffer_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetFormat {#Device.GetFormat}

<p>Return the format selected by the client, when that client issued an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command. This can only occur after a
device has been added, and is only allowed to occur before the device's
ring buffer has been returned (i.e., before an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command).</p>


#### Request {#Device.GetFormat_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>

### GetGain {#Device.GetGain}

<p>Return the current gain state for this device. After a device has been
added, a client can call this at any time -- even before the ring buffer
has been established, or before the format has been set.</p>


#### Request {#Device.GetGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### GetPosition {#Device.GetPosition}

<p>Return the current position (in bytes) within the ring buffer, along
with the time (per MONOTONIC clock) that corresponds with that position.
This can only be called after the ring buffer is established. If the
device has not yet Started streaming, then zero will always be returned.</p>


#### Request {#Device.GetPosition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetPosition_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnBufferCreated {#Device.OnBufferCreated}

<p>Notify all subscribed listeners when the above buffer has been created.</p>




#### Response {#Device.OnBufferCreated_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>num_ring_buffer_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnPositionNotify {#Device.OnPositionNotify}

<p>Notify all subscribed listeners, when any <code>AUDIO_RB_POSITION_NOTIFY</code>
position notification is issued by the driver. The frequency of these
per-stream notifications is set by AudioCore, reported to VAD clients
via <code>GetBuffer</code> or the <code>-&gt;OnBufferCreated</code> event. VirtualAudioDevice
clients can enable an alternate notification frequency for a given
stream by calling <code>SetNotificationFrequency</code>. As with a direct call to
<code>GetPosition</code>, the returned parameters are the current position (in
bytes) in the ring buffer, as well as the time (per MONOTONIC clock)
that corresponds with that ring buffer position.</p>




#### Response {#Device.OnPositionNotify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnSetFormat {#Device.OnSetFormat}

<p>Notify all subscribed listeners when the above format is set or changed.</p>




#### Response {#Device.OnSetFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>

### OnSetGain {#Device.OnSetGain}

<p>Notify all subscribed listeners when the above gain is set or changed.</p>




#### Response {#Device.OnSetGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### OnStart {#Device.OnStart}

<p>Notify all subscribed listeners when the device is commanded to Start
streaming. This can only occur after a device is fully configured
(format is set; ring buffer is established and fetched).</p>




#### Response {#Device.OnStart_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### OnStop {#Device.OnStop}

<p>Notify all subscribed listeners when the device is commanded to Stop
streaming. This can only occur when the device is already Started. Stop
returns the device to a fully-configured state. Upon this command, the
already-set format and ring buffer are retained without change, but
position will re-begin at 0, if the device is again Started.</p>




#### Response {#Device.OnStop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>stop_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Remove {#Device.Remove}

<p>Deactivate (<code>DdkRemove</code>) the active virtual audio device, but retain its
configuration for future activation. The driver for the virtual device
will be unloaded, and the device node closed. Device removals are
exposed to clients by <code>fuchsia.media.AudioDeviceEnumerator</code>, in
<code>GetDevices()</code> and <code>-&gt;OnDeviceRemoved()</code>.</p>


#### Request {#Device.Remove_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ResetConfiguration {#Device.ResetConfiguration}

<p>Return a configuration to its default settings. This call has no effect
on active devices. In other words, it must be called before calling
<code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Device.ResetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetClockDomain {#Device.SetClockDomain}



#### Request {#Device.SetClockDomain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetClockProperties {#Device.SetClockProperties}

<p>Set properties for this virtual device's clock. These include the clock
domain and the initial rate difference (in ppm) between its clock and
the local monotonic clock. The clock domain is an int32 provided by the
clock tree to an audio driver; special values for CLOCK_DOMAIN_MONOTONIC
[0], and CLOCK_DOMAIN_EXTERNAL [-1] (not locally controllable) are
defined in fuchsia.hardware.audio/stream.fidl. Other than -1, any
negative value for clock_domain is invalid and will be ignored. A
non-zero value for 'initial_rate_adjustment_ppm' is only valid (and will
only be accepted) if the clock_domain is NOT equal to 0. This method
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, the clock_domain value is returned by the driver in
response to an <code>AUDIO_STREAM_CMD_GET_CLOCK_DOMAIN</code> command, and the
clock rate is expressed in the timing, and values, of position
notifications. Neither clock domain nor position notifications are
directly exposed to clients by public APIs, but these are both used in
AudioCore's device (or more accurately, domain) clock recovery.</p>


#### Request {#Device.SetClockProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>initial_rate_adjustment_ppm</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetDeviceName {#Device.SetDeviceName}

<p>Set the virtual audio device's name. This corresponds to the value
associated with the device node for this virtual device. This must be
called before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Device.SetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetExternalDelay {#Device.SetExternalDelay}

<p>Set the virtual audio device's external delay, in nanoseconds. This must
be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device
is activated, this value is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command.</p>


#### Request {#Device.SetExternalDelay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>



### SetFifoDepth {#Device.SetFifoDepth}

<p>Set the virtual audio device's fifo depth, in bytes. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, the depth of its FIFO is returned by the driver in response
to an <code>AUDIO_RB_CMD_GET_FIFO_DEPTH</code> command on the ring buffer channel.</p>


#### Request {#Device.SetFifoDepth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fifo_depth_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetGainProperties {#Device.SetGainProperties}

<p>Set gain properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, gain
information is returned by the driver in an
<code>audio_stream_cmd_get_gain_resp</code> struct, in response to an
<code>AUDIO_STREAM_CMD_GET_GAIN</code> command. This information is exposed to
clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: returned
in an <code>AudioGainInfo</code> struct by <code>GetDeviceGain()</code> and the
<code>-&gt;OnDeviceGainChanged()</code> event.</p>


#### Request {#Device.SetGainProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetManufacturer {#Device.SetManufacturer}

<p>Set the virtual audio device's manufacturer name. Must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_MANUFACTURER</code>. This is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Device.SetManufacturer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetNotificationFrequency {#Device.SetNotificationFrequency}

<p>Override the position notification frequency set by AudioCore for this
stream, with the given value. Although this method can be called at any
time (including before this Input|Output is added, or after it is
started), logically it makes most sense to call this immediately after
receiving details about the just-created ring buffer, via <code>GetBuffer</code> or
the <code>-&gt;OnBufferCreated</code> event.</p>


#### Request {#Device.SetNotificationFrequency_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetPlugProperties {#Device.SetPlugProperties}

<p>Set plug properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, plug
information is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This information is used by the
system when determining which device is default. This in turn is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in
<code>GetDevices()</code>, <code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and
the <code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Device.SetPlugProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>hardwired</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_notify</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetProduct {#Device.SetProduct}

<p>Set the virtual audio device's product name. This must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_PRODUCT</code>. This name is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Device.SetProduct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetRingBufferRestrictions {#Device.SetRingBufferRestrictions}

<p>Set restrictions for the device ring buffer. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, the
ring buffer and its size are returned by the driver in response to an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command on the ring buffer channel.
Note: both min_frames and max_frames must be multiples of modulo_frames.</p>


#### Request {#Device.SetRingBufferRestrictions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>modulo_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetUniqueId {#Device.SetUniqueId}

<p>Set the virtual audio device's unique ID, a 16-character string. This
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, this value is returned by the driver in response
to an <code>AUDIO_STREAM_CMD_GET_UNIQUE_ID</code> command. This value is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol:
returned in an <code>AudioDeviceInfo</code> struct by <code>GetDevices()</code> or
<code>-&gt;OnDeviceAdded()</code>.</p>


#### Request {#Device.SetUniqueId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>unique_id</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
        </tr></table>



## Forwarder {#Forwarder}
*Defined in [fuchsia.virtualaudio/virtual_audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=18)*

<p>Using this Simple Layout (C-bound) protocol, an intermediary (such as the
virtual audio service) forwards FIDL protocol requests to the virtual audio
driver, which enables clients to use more full-featured (C++ based) bindings
with this driver -- specifically the Control, Input and Output protocols.</p>


### SendControl {#Forwarder.SendControl}



#### Request {#Forwarder.SendControl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>control</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Control'>Control</a>&gt;</code>
            </td>
        </tr></table>



### SendInput {#Forwarder.SendInput}



#### Request {#Forwarder.SendInput_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Input'>Input</a>&gt;</code>
            </td>
        </tr></table>



### SendOutput {#Forwarder.SendOutput}



#### Request {#Forwarder.SendOutput_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>output</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Output'>Output</a>&gt;</code>
            </td>
        </tr></table>



## Input {#Input}
*Defined in [fuchsia.virtualaudio/virtual_audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=75)*

<p>This protocol represents an active virtual audio input device. It inherits
the parent protocols Device and Configuration. This protocol, as well as the
contents of Device, represent actions that can be taken by an active input
device -- actions that should be immediately detected and reacted upon by
the audio subsystem.</p>


### Add {#Input.Add}

<p>Activate (<code>DdkAdd</code>) the virtual audio device as currently configured. A
device node will be published and detected by the AudioDeviceManager,
and a driver for the virtual device will be loaded and queried. Device
arrivals are exposed to clients by the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in <code>GetDevices()</code> and
the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Input.Add_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### AddFormatRange {#Input.AddFormatRange}

<p>Add a supported format range for this audio device. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, format ranges are returned by the driver in response to an
<code>AUDIO_STREAM_CMD_GET_FORMATS</code> command. sample_format_flags is of type
audio_sample_format_t, and rate_family_flags is a bit field of possible
constants beginning with <code>ASF_RANGE_FLAG_FPS_</code>. See audio.h for details.</p>


#### Request {#Input.AddFormatRange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sample_format_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>max_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>rate_family_flags</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### AdjustClockRate {#Input.AdjustClockRate}

<p>Immediately change the virtual device's clock rate, as expressed in the
timing and content of position notifications the driver emits.
'ppm_monotonic' cannot exceed [-1000,+1000]. Each rate change in rate is
standalone; i.e. successive rate changes are not cumulative.</p>


#### Request {#Input.AdjustClockRate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ppm_from_monotonic</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### ChangePlugState {#Input.ChangePlugState}

<p>Hot-plug or hot-unplug an active virtual device, at the specified time.
For devices marked as capable of asynchronously notifying the system of
plug changes, the driver will now send the values using
<code>AUDIO_STREAM_PLUG_DETECT_NOTIFY</code>. Else, values will be reflected when
the driver is next sent an <code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This
information is used by the system when determining which device is
default. This, in turn, is exposed to clients by the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in <code>GetDevices()</code>,
<code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and the
<code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Input.ChangePlugState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### ClearFormatRanges {#Input.ClearFormatRanges}

<p>Remove the minimal format range that is added by default to all
configurations. As with <code>AddFormatRange()</code>, this method must be called
before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Input.ClearFormatRanges_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBuffer {#Input.GetBuffer}

<p>Return details about the ring buffer that was established in response
to a client <code>AUDIO_RB_CMD_GET_BUFFER</code> command. This will only occur
after the client sets the format and retrieves other driver information.</p>


#### Request {#Input.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Input.GetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>num_ring_buffer_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetFormat {#Input.GetFormat}

<p>Return the format selected by the client, when that client issued an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command. This can only occur after a
device has been added, and is only allowed to occur before the device's
ring buffer has been returned (i.e., before an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command).</p>


#### Request {#Input.GetFormat_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Input.GetFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>

### GetGain {#Input.GetGain}

<p>Return the current gain state for this device. After a device has been
added, a client can call this at any time -- even before the ring buffer
has been established, or before the format has been set.</p>


#### Request {#Input.GetGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Input.GetGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### GetPosition {#Input.GetPosition}

<p>Return the current position (in bytes) within the ring buffer, along
with the time (per MONOTONIC clock) that corresponds with that position.
This can only be called after the ring buffer is established. If the
device has not yet Started streaming, then zero will always be returned.</p>


#### Request {#Input.GetPosition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Input.GetPosition_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnBufferCreated {#Input.OnBufferCreated}

<p>Notify all subscribed listeners when the above buffer has been created.</p>




#### Response {#Input.OnBufferCreated_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>num_ring_buffer_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnPositionNotify {#Input.OnPositionNotify}

<p>Notify all subscribed listeners, when any <code>AUDIO_RB_POSITION_NOTIFY</code>
position notification is issued by the driver. The frequency of these
per-stream notifications is set by AudioCore, reported to VAD clients
via <code>GetBuffer</code> or the <code>-&gt;OnBufferCreated</code> event. VirtualAudioDevice
clients can enable an alternate notification frequency for a given
stream by calling <code>SetNotificationFrequency</code>. As with a direct call to
<code>GetPosition</code>, the returned parameters are the current position (in
bytes) in the ring buffer, as well as the time (per MONOTONIC clock)
that corresponds with that ring buffer position.</p>




#### Response {#Input.OnPositionNotify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnSetFormat {#Input.OnSetFormat}

<p>Notify all subscribed listeners when the above format is set or changed.</p>




#### Response {#Input.OnSetFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>

### OnSetGain {#Input.OnSetGain}

<p>Notify all subscribed listeners when the above gain is set or changed.</p>




#### Response {#Input.OnSetGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### OnStart {#Input.OnStart}

<p>Notify all subscribed listeners when the device is commanded to Start
streaming. This can only occur after a device is fully configured
(format is set; ring buffer is established and fetched).</p>




#### Response {#Input.OnStart_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### OnStop {#Input.OnStop}

<p>Notify all subscribed listeners when the device is commanded to Stop
streaming. This can only occur when the device is already Started. Stop
returns the device to a fully-configured state. Upon this command, the
already-set format and ring buffer are retained without change, but
position will re-begin at 0, if the device is again Started.</p>




#### Response {#Input.OnStop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>stop_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Remove {#Input.Remove}

<p>Deactivate (<code>DdkRemove</code>) the active virtual audio device, but retain its
configuration for future activation. The driver for the virtual device
will be unloaded, and the device node closed. Device removals are
exposed to clients by <code>fuchsia.media.AudioDeviceEnumerator</code>, in
<code>GetDevices()</code> and <code>-&gt;OnDeviceRemoved()</code>.</p>


#### Request {#Input.Remove_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ResetConfiguration {#Input.ResetConfiguration}

<p>Return a configuration to its default settings. This call has no effect
on active devices. In other words, it must be called before calling
<code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Input.ResetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetClockDomain {#Input.SetClockDomain}



#### Request {#Input.SetClockDomain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetClockProperties {#Input.SetClockProperties}

<p>Set properties for this virtual device's clock. These include the clock
domain and the initial rate difference (in ppm) between its clock and
the local monotonic clock. The clock domain is an int32 provided by the
clock tree to an audio driver; special values for CLOCK_DOMAIN_MONOTONIC
[0], and CLOCK_DOMAIN_EXTERNAL [-1] (not locally controllable) are
defined in fuchsia.hardware.audio/stream.fidl. Other than -1, any
negative value for clock_domain is invalid and will be ignored. A
non-zero value for 'initial_rate_adjustment_ppm' is only valid (and will
only be accepted) if the clock_domain is NOT equal to 0. This method
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, the clock_domain value is returned by the driver in
response to an <code>AUDIO_STREAM_CMD_GET_CLOCK_DOMAIN</code> command, and the
clock rate is expressed in the timing, and values, of position
notifications. Neither clock domain nor position notifications are
directly exposed to clients by public APIs, but these are both used in
AudioCore's device (or more accurately, domain) clock recovery.</p>


#### Request {#Input.SetClockProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>initial_rate_adjustment_ppm</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetDeviceName {#Input.SetDeviceName}

<p>Set the virtual audio device's name. This corresponds to the value
associated with the device node for this virtual device. This must be
called before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Input.SetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetExternalDelay {#Input.SetExternalDelay}

<p>Set the virtual audio device's external delay, in nanoseconds. This must
be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device
is activated, this value is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command.</p>


#### Request {#Input.SetExternalDelay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>



### SetFifoDepth {#Input.SetFifoDepth}

<p>Set the virtual audio device's fifo depth, in bytes. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, the depth of its FIFO is returned by the driver in response
to an <code>AUDIO_RB_CMD_GET_FIFO_DEPTH</code> command on the ring buffer channel.</p>


#### Request {#Input.SetFifoDepth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fifo_depth_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetGainProperties {#Input.SetGainProperties}

<p>Set gain properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, gain
information is returned by the driver in an
<code>audio_stream_cmd_get_gain_resp</code> struct, in response to an
<code>AUDIO_STREAM_CMD_GET_GAIN</code> command. This information is exposed to
clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: returned
in an <code>AudioGainInfo</code> struct by <code>GetDeviceGain()</code> and the
<code>-&gt;OnDeviceGainChanged()</code> event.</p>


#### Request {#Input.SetGainProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetManufacturer {#Input.SetManufacturer}

<p>Set the virtual audio device's manufacturer name. Must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_MANUFACTURER</code>. This is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Input.SetManufacturer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetNotificationFrequency {#Input.SetNotificationFrequency}

<p>Override the position notification frequency set by AudioCore for this
stream, with the given value. Although this method can be called at any
time (including before this Input|Output is added, or after it is
started), logically it makes most sense to call this immediately after
receiving details about the just-created ring buffer, via <code>GetBuffer</code> or
the <code>-&gt;OnBufferCreated</code> event.</p>


#### Request {#Input.SetNotificationFrequency_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetPlugProperties {#Input.SetPlugProperties}

<p>Set plug properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, plug
information is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This information is used by the
system when determining which device is default. This in turn is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in
<code>GetDevices()</code>, <code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and
the <code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Input.SetPlugProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>hardwired</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_notify</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetProduct {#Input.SetProduct}

<p>Set the virtual audio device's product name. This must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_PRODUCT</code>. This name is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Input.SetProduct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetRingBufferRestrictions {#Input.SetRingBufferRestrictions}

<p>Set restrictions for the device ring buffer. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, the
ring buffer and its size are returned by the driver in response to an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command on the ring buffer channel.
Note: both min_frames and max_frames must be multiples of modulo_frames.</p>


#### Request {#Input.SetRingBufferRestrictions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>modulo_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetUniqueId {#Input.SetUniqueId}

<p>Set the virtual audio device's unique ID, a 16-character string. This
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, this value is returned by the driver in response
to an <code>AUDIO_STREAM_CMD_GET_UNIQUE_ID</code> command. This value is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol:
returned in an <code>AudioDeviceInfo</code> struct by <code>GetDevices()</code> or
<code>-&gt;OnDeviceAdded()</code>.</p>


#### Request {#Input.SetUniqueId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>unique_id</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
        </tr></table>



## Output {#Output}
*Defined in [fuchsia.virtualaudio/virtual_audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=94)*

<p>This protocol represents an active virtual audio output device. It inherits
the parent protocols Device and Configuration. This protocol, as well as the
contents of Device, represent actions that can be taken by an active output
device -- actions that should be immediately detected and reacted upon by
the audio subsystem.</p>


### Add {#Output.Add}

<p>Activate (<code>DdkAdd</code>) the virtual audio device as currently configured. A
device node will be published and detected by the AudioDeviceManager,
and a driver for the virtual device will be loaded and queried. Device
arrivals are exposed to clients by the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in <code>GetDevices()</code> and
the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Output.Add_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### AddFormatRange {#Output.AddFormatRange}

<p>Add a supported format range for this audio device. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, format ranges are returned by the driver in response to an
<code>AUDIO_STREAM_CMD_GET_FORMATS</code> command. sample_format_flags is of type
audio_sample_format_t, and rate_family_flags is a bit field of possible
constants beginning with <code>ASF_RANGE_FLAG_FPS_</code>. See audio.h for details.</p>


#### Request {#Output.AddFormatRange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sample_format_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>min_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>max_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>rate_family_flags</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### AdjustClockRate {#Output.AdjustClockRate}

<p>Immediately change the virtual device's clock rate, as expressed in the
timing and content of position notifications the driver emits.
'ppm_monotonic' cannot exceed [-1000,+1000]. Each rate change in rate is
standalone; i.e. successive rate changes are not cumulative.</p>


#### Request {#Output.AdjustClockRate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ppm_from_monotonic</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### ChangePlugState {#Output.ChangePlugState}

<p>Hot-plug or hot-unplug an active virtual device, at the specified time.
For devices marked as capable of asynchronously notifying the system of
plug changes, the driver will now send the values using
<code>AUDIO_STREAM_PLUG_DETECT_NOTIFY</code>. Else, values will be reflected when
the driver is next sent an <code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This
information is used by the system when determining which device is
default. This, in turn, is exposed to clients by the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in <code>GetDevices()</code>,
<code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and the
<code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Output.ChangePlugState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### ClearFormatRanges {#Output.ClearFormatRanges}

<p>Remove the minimal format range that is added by default to all
configurations. As with <code>AddFormatRange()</code>, this method must be called
before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Output.ClearFormatRanges_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBuffer {#Output.GetBuffer}

<p>Return details about the ring buffer that was established in response
to a client <code>AUDIO_RB_CMD_GET_BUFFER</code> command. This will only occur
after the client sets the format and retrieves other driver information.</p>


#### Request {#Output.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Output.GetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>num_ring_buffer_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetFormat {#Output.GetFormat}

<p>Return the format selected by the client, when that client issued an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command. This can only occur after a
device has been added, and is only allowed to occur before the device's
ring buffer has been returned (i.e., before an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command).</p>


#### Request {#Output.GetFormat_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Output.GetFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>

### GetGain {#Output.GetGain}

<p>Return the current gain state for this device. After a device has been
added, a client can call this at any time -- even before the ring buffer
has been established, or before the format has been set.</p>


#### Request {#Output.GetGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Output.GetGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### GetPosition {#Output.GetPosition}

<p>Return the current position (in bytes) within the ring buffer, along
with the time (per MONOTONIC clock) that corresponds with that position.
This can only be called after the ring buffer is established. If the
device has not yet Started streaming, then zero will always be returned.</p>


#### Request {#Output.GetPosition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Output.GetPosition_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnBufferCreated {#Output.OnBufferCreated}

<p>Notify all subscribed listeners when the above buffer has been created.</p>




#### Response {#Output.OnBufferCreated_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>num_ring_buffer_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnPositionNotify {#Output.OnPositionNotify}

<p>Notify all subscribed listeners, when any <code>AUDIO_RB_POSITION_NOTIFY</code>
position notification is issued by the driver. The frequency of these
per-stream notifications is set by AudioCore, reported to VAD clients
via <code>GetBuffer</code> or the <code>-&gt;OnBufferCreated</code> event. VirtualAudioDevice
clients can enable an alternate notification frequency for a given
stream by calling <code>SetNotificationFrequency</code>. As with a direct call to
<code>GetPosition</code>, the returned parameters are the current position (in
bytes) in the ring buffer, as well as the time (per MONOTONIC clock)
that corresponds with that ring buffer position.</p>




#### Response {#Output.OnPositionNotify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnSetFormat {#Output.OnSetFormat}

<p>Notify all subscribed listeners when the above format is set or changed.</p>




#### Response {#Output.OnSetFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>

### OnSetGain {#Output.OnSetGain}

<p>Notify all subscribed listeners when the above gain is set or changed.</p>




#### Response {#Output.OnSetGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### OnStart {#Output.OnStart}

<p>Notify all subscribed listeners when the device is commanded to Start
streaming. This can only occur after a device is fully configured
(format is set; ring buffer is established and fetched).</p>




#### Response {#Output.OnStart_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### OnStop {#Output.OnStop}

<p>Notify all subscribed listeners when the device is commanded to Stop
streaming. This can only occur when the device is already Started. Stop
returns the device to a fully-configured state. Upon this command, the
already-set format and ring buffer are retained without change, but
position will re-begin at 0, if the device is again Started.</p>




#### Response {#Output.OnStop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>stop_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>ring_position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Remove {#Output.Remove}

<p>Deactivate (<code>DdkRemove</code>) the active virtual audio device, but retain its
configuration for future activation. The driver for the virtual device
will be unloaded, and the device node closed. Device removals are
exposed to clients by <code>fuchsia.media.AudioDeviceEnumerator</code>, in
<code>GetDevices()</code> and <code>-&gt;OnDeviceRemoved()</code>.</p>


#### Request {#Output.Remove_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ResetConfiguration {#Output.ResetConfiguration}

<p>Return a configuration to its default settings. This call has no effect
on active devices. In other words, it must be called before calling
<code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Output.ResetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetClockDomain {#Output.SetClockDomain}



#### Request {#Output.SetClockDomain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetClockProperties {#Output.SetClockProperties}

<p>Set properties for this virtual device's clock. These include the clock
domain and the initial rate difference (in ppm) between its clock and
the local monotonic clock. The clock domain is an int32 provided by the
clock tree to an audio driver; special values for CLOCK_DOMAIN_MONOTONIC
[0], and CLOCK_DOMAIN_EXTERNAL [-1] (not locally controllable) are
defined in fuchsia.hardware.audio/stream.fidl. Other than -1, any
negative value for clock_domain is invalid and will be ignored. A
non-zero value for 'initial_rate_adjustment_ppm' is only valid (and will
only be accepted) if the clock_domain is NOT equal to 0. This method
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, the clock_domain value is returned by the driver in
response to an <code>AUDIO_STREAM_CMD_GET_CLOCK_DOMAIN</code> command, and the
clock rate is expressed in the timing, and values, of position
notifications. Neither clock domain nor position notifications are
directly exposed to clients by public APIs, but these are both used in
AudioCore's device (or more accurately, domain) clock recovery.</p>


#### Request {#Output.SetClockProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock_domain</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>initial_rate_adjustment_ppm</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetDeviceName {#Output.SetDeviceName}

<p>Set the virtual audio device's name. This corresponds to the value
associated with the device node for this virtual device. This must be
called before calling <code>Add()</code>, or after <code>Remove()</code>.</p>


#### Request {#Output.SetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetExternalDelay {#Output.SetExternalDelay}

<p>Set the virtual audio device's external delay, in nanoseconds. This must
be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device
is activated, this value is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_SET_FORMAT</code> command.</p>


#### Request {#Output.SetExternalDelay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>



### SetFifoDepth {#Output.SetFifoDepth}

<p>Set the virtual audio device's fifo depth, in bytes. This must be called
before calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is
activated, the depth of its FIFO is returned by the driver in response
to an <code>AUDIO_RB_CMD_GET_FIFO_DEPTH</code> command on the ring buffer channel.</p>


#### Request {#Output.SetFifoDepth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fifo_depth_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetGainProperties {#Output.SetGainProperties}

<p>Set gain properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, gain
information is returned by the driver in an
<code>audio_stream_cmd_get_gain_resp</code> struct, in response to an
<code>AUDIO_STREAM_CMD_GET_GAIN</code> command. This information is exposed to
clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: returned
in an <code>AudioGainInfo</code> struct by <code>GetDeviceGain()</code> and the
<code>-&gt;OnDeviceGainChanged()</code> event.</p>


#### Request {#Output.SetGainProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>current_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_mute</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>current_agc</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetManufacturer {#Output.SetManufacturer}

<p>Set the virtual audio device's manufacturer name. Must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_MANUFACTURER</code>. This is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Output.SetManufacturer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetNotificationFrequency {#Output.SetNotificationFrequency}

<p>Override the position notification frequency set by AudioCore for this
stream, with the given value. Although this method can be called at any
time (including before this Input|Output is added, or after it is
started), logically it makes most sense to call this immediately after
receiving details about the just-created ring buffer, via <code>GetBuffer</code> or
the <code>-&gt;OnBufferCreated</code> event.</p>


#### Request {#Output.SetNotificationFrequency_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetPlugProperties {#Output.SetPlugProperties}

<p>Set plug properties for this virtual device. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, plug
information is returned by the driver in response to an
<code>AUDIO_STREAM_CMD_PLUG_DETECT</code> command. This information is used by the
system when determining which device is default. This in turn is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol: in
<code>GetDevices()</code>, <code>GetDefaultInputDevice()</code>/<code>GetDefaultOutputDevice()</code> and
the <code>-&gt;OnDefaultDeviceChanged()</code> event.</p>


#### Request {#Output.SetPlugProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_change_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>hardwired</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>can_notify</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetProduct {#Output.SetProduct}

<p>Set the virtual audio device's product name. This must be called before
<code>Add()</code> or after <code>Remove()</code>. After device activation, the driver returns
this value in response to an <code>AUDIO_STREAM_CMD_GET_STRING</code> command of ID
<code>AUDIO_STREAM_STR_ID_PRODUCT</code>. This name is exposed to clients via the
<code>fuchsia.media.AudioDeviceEnumerator</code> protocol, in an <code>AudioDeviceInfo</code>
struct returned from <code>GetDevices()</code> and the <code>-&gt;OnDeviceAdded()</code> event.</p>


#### Request {#Output.SetProduct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>product_name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### SetRingBufferRestrictions {#Output.SetRingBufferRestrictions}

<p>Set restrictions for the device ring buffer. This must be called before
calling <code>Add()</code>, or after <code>Remove()</code>. Once the device is activated, the
ring buffer and its size are returned by the driver in response to an
<code>AUDIO_RB_CMD_GET_BUFFER</code> command on the ring buffer channel.
Note: both min_frames and max_frames must be multiples of modulo_frames.</p>


#### Request {#Output.SetRingBufferRestrictions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>modulo_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetUniqueId {#Output.SetUniqueId}

<p>Set the virtual audio device's unique ID, a 16-character string. This
must be called before calling <code>Add()</code>, or after <code>Remove()</code>. Once the
device is activated, this value is returned by the driver in response
to an <code>AUDIO_STREAM_CMD_GET_UNIQUE_ID</code> command. This value is exposed
to clients by the <code>fuchsia.media.AudioDeviceEnumerator</code> protocol:
returned in an <code>AudioDeviceInfo</code> struct by <code>GetDevices()</code> or
<code>-&gt;OnDeviceAdded()</code>.</p>


#### Request {#Output.SetUniqueId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>unique_id</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
        </tr></table>





## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_UI_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualaudio/virtual_audio.fidl;l=8">MAX_UI_STRING_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



