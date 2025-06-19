<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.audio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Codec {#Codec}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=81)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/codec">[Audio Codec Interface]</a>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and no Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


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
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Codec_GetDaiFormats_Result'>Codec_GetDaiFormats_Result</a></code>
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

### GetProperties {#Codec.GetProperties}

<p>Retrieves top level static properties.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>



#### Request {#Codec.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Codec.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#CodecProperties'>CodecProperties</a></code>
            </td>
        </tr>
</table>

### IsBridgeable {#Codec.IsBridgeable}

<p>Returns whether a codec is bridgeable.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, bridged configurations are no longer changeable at runtime.
A driver can still be configured to operate in bridged mode or not at boot time.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span> <span class="fidl-attribute fidl-version">Deprecated: 17</span></div>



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

<p>Sets a codec's bridged mode. This method is required, but it only needs to take action if
the codec supports bridged mode as specified by its reply to <code>IsBridgeable</code>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, bridged configurations are no longer changeable at runtime.
A driver can still be configured to operate in bridged mode or not at boot time.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span> <span class="fidl-attribute fidl-version">Deprecated: 17</span></div>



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

<p>Sets the DAI format to be used in the interface between the controller and codec.
Returns an error if not supported at the time of the request (e.g. for removable hardware).</p>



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
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Codec_SetDaiFormat_Result'>Codec_SetDaiFormat_Result</a></code>
            </td>
        </tr>
</table>

### SignalProcessingConnect {#Codec.SignalProcessingConnect}

<p>Connect to a <code>SignalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
<code>protocol</code> channel (not the channel upon which <code>SignalProcessingConnect</code> is being called)
will be closed with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph.
If signal processing is not supported at all, then the <code>protocol</code> channel (again, not the
channel upon which <code>SignalProcessingConnect</code> is being called) will be closed with a
<code>ZX_ERR_NOT_SUPPORTED</code> epitaph.
This method is named <code>SignalProcessingConnect</code> instead of <code>Connect</code> because this protocol
is intended to be composed, and hence the more verbose name allows differentiation and
improved clarity.</p>



#### Request {#Codec.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SignalProcessing'>SignalProcessing</a></code>
            </td>
        </tr>
</table>


### Start {#Codec.Start}

<p>Start/Re-start the codec operation.
<code>Start</code> returns when configuring the codec to start is completed. This method does not wait
for the hardware to actually start playback/capture (i.e. <code>turn_on_delay</code> impact is not taken
into account), nor is any such delay reflected in the returned <code>start_time</code>.
<code>start_time</code> indicates when the driver finished configuring the codec to start, as measured
in the CLOCK_MONOTONIC timeline.
If the driver can't successfully start the codec, it will close the codec protocol channel,
in which case the client may obtain a new codec protocol channel and retry.</p>



#### Request {#Codec.Start_Request}

&lt;EMPTY&gt;


#### Response {#Codec.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
        </tr>
</table>

### Stop {#Codec.Stop}

<p>Stops the codec operation.
<code>Stop</code> returns when configuring the codec to stop is completed. This method does not wait
for the hardware to actually stop playback/capture (i.e. <code>turn_off_delay</code> impact is not
taken into account), nor is any such delay reflected in the returned <code>stop_time</code>.
<code>stop_time</code> indicates when the driver finished configuring the codec to stop, as measured
in the CLOCK_MONOTONIC timeline.
If the driver cannot successfully configure the codec to stop, it will close the codec
protocol channel, in which case the client may obtain a new codec protocol channel and retry.</p>



#### Request {#Codec.Stop_Request}

&lt;EMPTY&gt;


#### Response {#Codec.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stop_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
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

## CodecConnector {#CodecConnector}
*Defined in [fuchsia.hardware.audio/codec_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec_connector.fidl;l=15)*
<p>For an overview of the Codec protocols see
<a href="//docs/concepts/drivers/driver_architectures/audio_drivers/audio_codec.md">Codec Interface</a></p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and no Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### Connect {#CodecConnector.Connect}

<p>Connect to a Codec protocol server.
This indirection into the Codec protocol allows us to support independent codec client
connections.</p>



#### Request {#CodecConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>codec_protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='#Codec'>Codec</a></code>
            </td>
        </tr>
</table>


## Composite {#Composite}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=66)*
<p>The <code>Composite</code> interface is a FIDL protocol exposed by audio drivers. The <code>Composite</code> interface
is generic and allows the configuration of various audio hardware types including those supported
by the <code>StreamConfig</code>, <code>Dai</code> and <code>Codec</code> FIDL interfaces. The <code>Composite</code> interface is more
generic and provides more flexible routing within audio subsystems. Also see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite.md">Audio Driver Composite</a>
The hardware abstracted by the Composite protocol will be turned off (placed in its lowest
supported power state) until a call to any APIs that requires the hardware to be turned on
(placed in a higher power state).</p>


### CreateRingBuffer {#Composite.CreateRingBuffer}

<p><code>CreateRingBuffer</code> is sent by clients to select a ring buffer format for the <code>RING_BUFFER</code>
processing element specified by <code>processing_element_id</code>. The format is based on information
that the driver provides in <code>GetRingBufferFormats</code>, what is supported by the client, and
any other requirement. The returned <code>ring_buffer</code> channel is used to access and control the
audio buffer provided by the driver.
Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>RING_BUFFER</code>.</p>



#### Request {#Composite.CreateRingBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>server_end:<a class='link' href='#RingBuffer'>RingBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#Composite.CreateRingBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_CreateRingBuffer_Result'>Composite_CreateRingBuffer_Result</a></code>
            </td>
        </tr>
</table>

### GetDaiFormats {#Composite.GetDaiFormats}

<p>Retrieves the DAI formats supported by a <code>DAI_INTERCONNECT</code> processing element
in the topology supported by this driver as returned by <code>GetElements</code> from
fuchsia.hardware.audio.signalprocessing.
Returns <code>SHOULD_WAIT</code> if the DAI formats are not available at the time, the client
may retry at a later time.
Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>DAI_INTERCONNECT</code>.
Retrieving multiple <code>DaiSupportedFormats</code> allows for cases where exclusive combinations of
the parameters in SupportedFormats may be supported.</p>



#### Request {#Composite.GetDaiFormats_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#Composite.GetDaiFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_GetDaiFormats_Result'>Composite_GetDaiFormats_Result</a></code>
            </td>
        </tr>
</table>

### GetHealthState {#Composite.GetHealthState}

<p>Retrieves top level health state.
A driver not responding promptly can be used as an indication of an unhealthy driver.</p>



#### Request {#Composite.GetHealthState_Request}

&lt;EMPTY&gt;


#### Response {#Composite.GetHealthState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#HealthState'>HealthState</a></code>
            </td>
        </tr>
</table>

### GetProperties {#Composite.GetProperties}

<p>Retrieves top level static properties.</p>



#### Request {#Composite.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Composite.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#CompositeProperties'>CompositeProperties</a></code>
            </td>
        </tr>
</table>

### GetRingBufferFormats {#Composite.GetRingBufferFormats}

<p>Retrieves the ring buffer formats supported by a <code>RING_BUFFER</code> processing element
in the topology supported by this driver as returned by <code>GetElements</code> from
fuchsia.hardware.audio.signalprocessing.
Returns <code>SHOULD_WAIT</code> if the ring buffer formats are not available at the time, the
client may retry at a later time.
Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>RING_BUFFER</code>.
Retrieving multiple <code>SupportedFormats</code> allows for cases where exclusive combinations of
the parameters in <code>SupportedFormats</code> may be supported.</p>



#### Request {#Composite.GetRingBufferFormats_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#Composite.GetRingBufferFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_GetRingBufferFormats_Result'>Composite_GetRingBufferFormats_Result</a></code>
            </td>
        </tr>
</table>

### Reset {#Composite.Reset}

<p>Resets the hardware including all DAI interconnects and signal processing.
As a result, all channels obtained by <code>CreateRingBuffer</code> will be closed.</p>
<p><code>Reset</code> returns when the hardware is fully reset. At this point, a client would need to
reconfigure any DAI interconnects, select a signal processing topology and reconfigure
any processing elements, and reconstruct any ring buffers.</p>
<p>If the driver can't successfully reset the hardware, it will return an error and then close
the protocol channel, in this case the client may obtain a new protocol channel and retry.</p>



#### Request {#Composite.Reset_Request}

&lt;EMPTY&gt;


#### Response {#Composite.Reset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_Reset_Result'>Composite_Reset_Result</a></code>
            </td>
        </tr>
</table>

### SetDaiFormat {#Composite.SetDaiFormat}

<p><code>SetDaiFormat</code> is sent by clients to select a DAI format for the <code>DAI_INTERCONNECT</code>
processing element specified by <code>processing_element_id</code>. The format is based on information
that the driver provides in <code>GetDaiFormats</code>, what is supported by the client, and any other
requirement.
Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>DAI_INTERCONNECT</code>.</p>



#### Request {#Composite.SetDaiFormat_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#DaiFormat'>DaiFormat</a></code>
            </td>
        </tr>
</table>


#### Response {#Composite.SetDaiFormat_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_SetDaiFormat_Result'>Composite_SetDaiFormat_Result</a></code>
            </td>
        </tr>
</table>

### SignalProcessingConnect {#Composite.SignalProcessingConnect}

<p>Connect to a <code>SignalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
<code>protocol</code> channel (not the channel upon which <code>SignalProcessingConnect</code> is being called)
will be closed with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph.
If signal processing is not supported at all, then the <code>protocol</code> channel (again, not the
channel upon which <code>SignalProcessingConnect</code> is being called) will be closed with a
<code>ZX_ERR_NOT_SUPPORTED</code> epitaph.
This method is named <code>SignalProcessingConnect</code> instead of <code>Connect</code> because this protocol
is intended to be composed, and hence the more verbose name allows differentiation and
improved clarity.</p>



#### Request {#Composite.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SignalProcessing'>SignalProcessing</a></code>
            </td>
        </tr>
</table>


## CompositeConnector {#CompositeConnector}
*Defined in [fuchsia.hardware.audio/composite_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite_connector.fidl;l=8)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite.md">Audio Composite Devices</a>.</p>


### Connect {#CompositeConnector.Connect}

<p>Connect to a <code>Device</code> protocol.
This method allows a component to serve FIDL outside the devhost's control.</p>



#### Request {#CompositeConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>composite_protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='#Composite'>Composite</a></code>
            </td>
        </tr>
</table>


## Dai {#Dai}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=70)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_dai">Digital Audio Interface</a>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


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
                <code>server_end:<a class='link' href='#RingBuffer'>RingBuffer</a></code>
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
            <td><code>payload</code></td>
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
            <td><code>payload</code></td>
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

<p>Connect to a <code>SignalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
<code>protocol</code> channel (not the channel upon which <code>SignalProcessingConnect</code> is being called)
will be closed with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph.
If signal processing is not supported at all, then the <code>protocol</code> channel (again, not the
channel upon which <code>SignalProcessingConnect</code> is being called) will be closed with a
<code>ZX_ERR_NOT_SUPPORTED</code> epitaph.
This method is named <code>SignalProcessingConnect</code> instead of <code>Connect</code> because this protocol
is intended to be composed, and hence the more verbose name allows differentiation and
improved clarity.</p>



#### Request {#Dai.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SignalProcessing'>SignalProcessing</a></code>
            </td>
        </tr>
</table>


## DaiConnector {#DaiConnector}
*Defined in [fuchsia.hardware.audio/dai_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_connector.fidl;l=15)*
<p>For an overview of the DAI protocols see
<a href="//docs/concepts/drivers/driver_architectures/audio_drivers/audio_dai.md">Digital Audio Interface</a></p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### Connect {#DaiConnector.Connect}

<p>This connects to a DAI protocol server.</p>



#### Request {#DaiConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dai_protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='#Dai'>Dai</a></code>
            </td>
        </tr>
</table>


## Health {#Health}
*Defined in [fuchsia.hardware.audio/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/health.fidl;l=17)*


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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=346)*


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

<p>Requests a shared buffer to be used for moving bulk audio data between client and driver.
The client requests <code>min_frames</code> as the size for part of the ring buffer it needs.
The driver returns the actual size of allocated ring buffer space in <code>num_frames</code>.</p>
<p><code>num_frames</code> must be at least <code>min_frames</code> plus <code>driver_transfer_bytes</code> (in frames) such
that ring buffer contents can be transfered in and out, or else the call must be failed
with GetVmoError.INVALID_ARGS.</p>
<p>The driver may increase the ring buffer size beyond <code>min_frames</code> plus
<code>driver_transfer_bytes</code> (in frames) due to any internal requirements, for instance
alignment.</p>
<p>Clients can treat the entire returned ring buffer as safe to access, except for the
<code>driver_transfer_bytes</code> immediately adjacent to the current position, see the
<code>driver_transfer_bytes</code> parameter specification in <code>RingBufferProperties</code> for more details.</p>
<p>The returned VMO handle must include ZX_RIGHT_TRANSFER, ZX_RIGHT_READ and ZX_RIGHT_MAP.
If the ring buffer is &quot;outgoing&quot; (conveys audio data from client to device), then the
handle must also include ZX_RIGHT_WRITE.</p>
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
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_GetVmo_Result'>RingBuffer_GetVmo_Result</a></code>
            </td>
        </tr>
</table>

### SetActiveChannels {#RingBuffer.SetActiveChannels}

<p>Sets which channels are active via a bitmask.
The least significant bit corresponds to channel index 0.
Channels not set (bits are 0) in the bitmask are inactive.
By default all channels are active. Hence creating a RingBuffer turns on the
hardware associated for all channels.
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
If the driver does not support deactivating channels it must return <code>ZX_ERR_NOT_SUPPORTED</code>.
If the mask is incorrect, i.e. enables channels outside the number of bits
to use for a given <code>number_of_channels</code>, then the driver must return <code>ZX_ERR_INVALID_ARGS</code>.
The <code>set_time</code> value (in the CLOCK_MONOTONIC timeline) indicates when configuring
the hardware to activate or deactivate channels is completed. <code>set_time</code> does not include
the potential <code>turn_on_delay</code>, the driver does not delay the reply waiting for the
hardware to actually turn on, the driver replies with a <code>set_time</code> indicating when the
hardware configuration was completed. If the requested channel configuration is already
active, the returned <code>set_time</code> can be before <code>SetActiveChannels</code> was called but must be
before the reply is sent. If called again with the same configuration, the reply must
include the same <code>set_time</code> value as was previously returned.
For input channels, it is not required that the driver zero-out inactive channels.
If <code>SetActiveChannels</code> is called for a second time before the first call has completed,
the channel must be closed with an error <code>ZX_ERR_BAD_STATE</code> returned.</p>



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
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_SetActiveChannels_Result'>RingBuffer_SetActiveChannels_Result</a></code>
            </td>
        </tr>
</table>

### Start {#RingBuffer.Start}

<p>Start the ring buffer. The <code>start_time</code> value (in the CLOCK_MONOTONIC timeline) indicates
when position began moving, starting at the beginning of the ring buffer,
i.e. the driver/HW has started to read or write from or to the ring buffer position 0,
subject to the buffering described in <code>driver_transfer_bytes</code>.</p>
<p>If <code>Start</code> is called before <code>SetActiveChannels</code>, then by default all channels are active.
If <code>Start</code> is called before <code>GetVmo</code>, the channel must be closed with <code>ZX_ERR_BAD_STATE</code>.
If <code>Start</code> is called while this RingBuffer is already started, or if <code>Start</code> is called for
a second time before the first call has completed, then the channel must be closed with an
error <code>ZX_ERR_BAD_STATE</code> returned.</p>



#### Request {#RingBuffer.Start_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
        </tr>
</table>

### Stop {#RingBuffer.Stop}

<p>Stop the ring buffer. Once this call's response is received, no further position
notifications will be sent until <code>Start</code> is called again.
If <code>Stop</code> is called before <code>GetVmo</code>, the channel must be closed with <code>ZX_ERR_BAD_STATE</code>.</p>



#### Request {#RingBuffer.Stop_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.Stop_Response}

&lt;EMPTY&gt;

### WatchClockRecoveryPositionInfo {#RingBuffer.WatchClockRecoveryPositionInfo}

<p>Gets the ring buffer current position via a hanging get. The driver must respond to a
client's first <code>WatchClockRecoveryPositionInfo</code> call, but will not respond to subsequent
client calls until the position information has changed from what was most recently
provided to that client. The driver must not respond to a
<code>WatchClockRecoveryPositionInfo</code> until after it has replied to the <code>Start</code> command.
At the <code>start_time</code> returned by <code>Start</code>, position is always 0. From there, it
progresses at the rate specified by the rate, sample format (and clock domain,
if the device is not in the same clock domain as<code>CLOCK_MONOTONIC</code>).
If <code>clock_recovery_notifications_per_ring</code> is not zero, the driver will reply with its
estimated position to be used for clock recovery at most at
<code>clock_recovery_notifications_per_ring</code> frequency.
<code>WatchClockRecoveryPositionInfo</code> may only be called after <code>GetVmo</code> was called, hence a
<code>clock_recovery_notifications_per_ring</code> was specified.
Must be delivered with timestamps that are monotonically increasing.
The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if there is
already a pending <code>WatchClockRecoveryPositionInfo</code> for this client.</p>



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

### WatchDelayInfo {#RingBuffer.WatchDelayInfo}

<p>Get information about delays via a hanging get. The driver will immediately reply to the
first <code>WatchDelayInfo</code> sent by the client. The driver will not respond to subsequent client
<code>WatchDelayInfo</code> calls until the delay info changes from what was most recently reported.
If <code>WatchDelayInfo</code> is called for a second time before the first call has completed, the
channel must be closed with an error <code>ZX_ERR_BAD_STATE</code> returned.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#RingBuffer.WatchDelayInfo_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.WatchDelayInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_WatchDelayInfo_Result'>RingBuffer_WatchDelayInfo_Result</a></code>
            </td>
        </tr>
</table>

## StreamConfig {#StreamConfig}
*Defined in [fuchsia.hardware.audio/stream_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=118)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a></p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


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
                <code>server_end:<a class='link' href='#RingBuffer'>RingBuffer</a></code>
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
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;:64</code>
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

<p>Connect to a <code>SignalProcessing</code> protocol.
Multiple connections may be supported, if a new connection request is not supported, i.e.
the maximum number of connections have already been created, for instance one, then the
<code>protocol</code> channel (not the channel upon which <code>SignalProcessingConnect</code> is being called)
will be closed with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph.
If signal processing is not supported at all, then the <code>protocol</code> channel (again, not the
channel upon which <code>SignalProcessingConnect</code> is being called) will be closed with a
<code>ZX_ERR_NOT_SUPPORTED</code> epitaph.
This method is named <code>SignalProcessingConnect</code> instead of <code>Connect</code> because this protocol
is intended to be composed, and hence the more verbose name allows differentiation and
improved clarity.</p>



#### Request {#StreamConfig.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SignalProcessing'>SignalProcessing</a></code>
            </td>
        </tr>
</table>


### WatchGainState {#StreamConfig.WatchGainState}

<p>Get the gain state via a hanging get. The driver will reply to the first <code>WatchGainState</code>
sent by the client and this reply must include a <code>gain_db</code> set to 0dB or lower. The driver
will not respond to subsequent client <code>WatchGainState</code> calls until the gain state changes
from what was most recently reported.
If <code>WatchGainState</code> is called for a second time before the first call has completed, then
the protocol channel must be closed with the error <code>ZX_ERR_BAD_STATE</code>.</p>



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
<code>WatchPlugState</code> calls until the plug state changes from what was most recently reported.
If <code>WatchPlugState</code> is called for a second time before the first call has completed, then
the protocol channel must be closed with the error <code>ZX_ERR_BAD_STATE</code>.</p>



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

## StreamConfigConnector {#StreamConfigConnector}
*Defined in [fuchsia.hardware.audio/stream_config_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=15)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### Connect {#StreamConfigConnector.Connect}

<p>Connect to a <code>StreamConfig</code> protocol.
This method allows a component to serve FIDL outside the devhost's control.</p>



#### Request {#StreamConfigConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='#StreamConfig'>StreamConfig</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### Codec_GetDaiFormats_Response  {#Codec_GetDaiFormats_Response data-text="Codec_GetDaiFormats_Response"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=155)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Codec_GetDaiFormats_Response.formats">
            <td><code>formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Codec_SetDaiFormat_Response  {#Codec_SetDaiFormat_Response data-text="Codec_SetDaiFormat_Response"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=163)*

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

### Composite_CreateRingBuffer_Response  {#Composite_CreateRingBuffer_Response data-text="Composite_CreateRingBuffer_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=122)*

&lt;EMPTY&gt;

### Composite_GetDaiFormats_Response  {#Composite_GetDaiFormats_Response data-text="Composite_GetDaiFormats_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=137)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Composite_GetDaiFormats_Response.dai_formats">
            <td><code>dai_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Composite_GetRingBufferFormats_Response  {#Composite_GetRingBufferFormats_Response data-text="Composite_GetRingBufferFormats_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=105)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Composite_GetRingBufferFormats_Response.ring_buffer_formats">
            <td><code>ring_buffer_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Composite_Reset_Response  {#Composite_Reset_Response data-text="Composite_Reset_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=85)*

&lt;EMPTY&gt;

### Composite_SetDaiFormat_Response  {#Composite_SetDaiFormat_Response data-text="Composite_SetDaiFormat_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=152)*

&lt;EMPTY&gt;

### DaiFormat  {#DaiFormat data-text="DaiFormat"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=85)*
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
            <td><p>Number of channels.
Must be 2, if <code>frame_format</code> is DaiFrameFormatStandard::I2S, STEREO_LEFT or STEREO_RIGHT.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiFormat.channels_to_use_bitmask">
            <td><code>channels_to_use_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Sets which channels are active via a bitmask.
The least significant bit corresponds to channel index 0.
Must not set bits beyond the least-significant <code>number_of_channels</code> bits.</p>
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
            <td><p>The bits per sample for each channel.
Must be smaller than <code>bits_per_slot</code> for all samples to fit.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DaiFrameFormatCustom  {#DaiFrameFormatCustom data-text="DaiFrameFormatCustom"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=66)*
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
            <td><p>Clocking of data samples and frame sync output on either raising or falling sclk.
If true then the sclk raises on the raising edge of the data and frame sync, i.e.
the data will be sampled on the falling edge of sclk (the middle of the sclk cycle).
Hence, if false then data will be sampled on the raising edge of sclk.</p>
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
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=113)*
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
                <code>vector&lt;uint32&gt;:64</code>
            </td>
            <td><p>Possible number of channels supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.sample_formats">
            <td><code>sample_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSampleFormat'>DaiSampleFormat</a>&gt;:4</code>
            </td>
            <td><p>Sample formats supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.frame_formats">
            <td><code>frame_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiFrameFormat'>DaiFrameFormat</a>&gt;:64</code>
            </td>
            <td><p>Frame formats supported.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.frame_rates">
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;:64</code>
            </td>
            <td><p>Rates supported. Values must be listed in ascending order.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.bits_per_slot">
            <td><code>bits_per_slot</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8</code>
            </td>
            <td><p>The bits per slot supported. Values must be listed in ascending order.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DaiSupportedFormats.bits_per_sample">
            <td><code>bits_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8</code>
            </td>
            <td><p>Bits per sample supported. Values must be listed in ascending order.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Dai_GetDaiFormats_Response  {#Dai_GetDaiFormats_Response data-text="Dai_GetDaiFormats_Response"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=93)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dai_GetDaiFormats_Response.dai_formats">
            <td><code>dai_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dai_GetRingBufferFormats_Response  {#Dai_GetRingBufferFormats_Response data-text="Dai_GetRingBufferFormats_Response"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=101)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dai_GetRingBufferFormats_Response.ring_buffer_formats">
            <td><code>ring_buffer_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PcmFormat  {#PcmFormat data-text="PcmFormat"}
*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=119)*
<p>Format supporting non-compressed PCM audio. Frames are made up of <code>number_of_channels</code> samples
which have <code>valid_bits_per_sample</code> bits of most-significant (left-justified) data within
<code>bytes_per_sample</code>. bytes. For more detailed information see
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=326)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBufferPositionInfo.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The driver's best estimate of the time (in the CLOCK_MONOTONIC timeline) at which the
playback/capture pointer reached the position indicated by <code>position</code>.
<code>turn_on_delay</code> impact should not be incorporated into 'timestamp'.
No delays indicated in <code>DelayInfo</code> should be incorporated.</p>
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=402)*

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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=459)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBuffer_SetActiveChannels_Response.set_time">
            <td><code>set_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RingBuffer_WatchDelayInfo_Response  {#RingBuffer_WatchDelayInfo_Response data-text="RingBuffer_WatchDelayInfo_Response"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=469)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBuffer_WatchDelayInfo_Response.delay_info">
            <td><code>delay_info</code></td>
            <td>
                <code><a class='link' href='#DelayInfo'>DelayInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DaiFrameFormatStandard [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DaiFrameFormatStandard data-text="DaiFrameFormatStandard"}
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
sample, frame sync stays low for the left channel and high for the right channel, data
starts one clock cycle after frame sync changes clocked out at the falling edge of sclk).</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.STEREO_LEFT">
<td><h3 id="DaiFrameFormatStandard.STEREO_LEFT" class="add-link hide-from-toc">STEREO_LEFT</h3></td>
            <td><code>3</code></td>
            <td><p>Left justified, 2 channels. Data starts at frame sync changes from low to high clocked out
at the falling edge of sclk. The frame sync must stay high for <code>bits_per_sample</code> bits for
the first channel and low for <code>bits_per_sample</code> bits for the second channel.</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.STEREO_RIGHT">
<td><h3 id="DaiFrameFormatStandard.STEREO_RIGHT" class="add-link hide-from-toc">STEREO_RIGHT</h3></td>
            <td><code>4</code></td>
            <td><p>Right justified, 2 channels. The frame sync must stay high for <code>bits_per_sample</code> bits for
the first channel and low for <code>bits_per_sample</code> bits for the second channel.</p>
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
        <tr id="DaiFrameFormatStandard.TDM2">
<td><h3 id="DaiFrameFormatStandard.TDM2" class="add-link hide-from-toc">TDM2</h3></td>
            <td><code>6</code></td>
            <td><p>Left justified, variable number of channels, data starts one clock cycle after the frame
sync changes from low to high clocked out at the rising edge of sclk. The frame sync must
stay high for exactly 1 clock cycle.</p>
</td>
        </tr>
        <tr id="DaiFrameFormatStandard.TDM3">
<td><h3 id="DaiFrameFormatStandard.TDM3" class="add-link hide-from-toc">TDM3</h3></td>
            <td><code>7</code></td>
            <td><p>Left justified, variable number of channels, data starts two clock cycles after the frame
sync changes from low to high clocked out at the rising edge of sclk. The frame sync must
stay high for exactly 1 clock cycle.</p>
</td>
        </tr>
</table>

### DaiSampleFormat [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DaiSampleFormat data-text="DaiSampleFormat"}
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
            <td><p>Signed integer Linear Pulse Code Modulation samples, at the host endianness.</p>
</td>
        </tr>
        <tr id="DaiSampleFormat.PCM_UNSIGNED">
<td><h3 id="DaiSampleFormat.PCM_UNSIGNED" class="add-link hide-from-toc">PCM_UNSIGNED</h3></td>
            <td><code>3</code></td>
            <td><p>Unsigned integer Linear Pulse Code Modulation samples, at the host endianness.</p>
</td>
        </tr>
        <tr id="DaiSampleFormat.PCM_FLOAT">
<td><h3 id="DaiSampleFormat.PCM_FLOAT" class="add-link hide-from-toc">PCM_FLOAT</h3></td>
            <td><code>4</code></td>
            <td><p>Floating point samples, encoded per the IEEE-754 standard.</p>
</td>
        </tr>
</table>

### DeviceType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceType data-text="DeviceType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/device_type.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/device_type.fidl;l=6)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceType.STREAM_CONFIG">
<td><h3 id="DeviceType.STREAM_CONFIG" class="add-link hide-from-toc">STREAM_CONFIG</h3></td>
            <td><code>1</code></td>
            <td><p>Device supports the fuchsia.hardware.audio/StreamConfig protocol.</p>
</td>
        </tr>
        <tr id="DeviceType.DAI">
<td><h3 id="DeviceType.DAI" class="add-link hide-from-toc">DAI</h3></td>
            <td><code>2</code></td>
            <td><p>Device supports the fuchsia.hardware.audio/Dai protocol.</p>
</td>
        </tr>
        <tr id="DeviceType.CODEC">
<td><h3 id="DeviceType.CODEC" class="add-link hide-from-toc">CODEC</h3></td>
            <td><code>3</code></td>
            <td><p>Device supports the fuchsia.hardware.audio/Codec protocol.</p>
</td>
        </tr>
        <tr id="DeviceType.COMPOSITE">
<td><h3 id="DeviceType.COMPOSITE" class="add-link hide-from-toc">COMPOSITE</h3></td>
            <td><code>4</code></td>
            <td><p>Device supports the fuchsia.hardware.audio/Composite protocol.</p>
</td>
        </tr>
</table>

### DriverError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriverError data-text="DriverError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/common.fidl;l=11)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DriverError.INTERNAL_ERROR">
<td><h3 id="DriverError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>The driver encountered an otherwise unspecified error while performing the operation.</p>
</td>
        </tr>
        <tr id="DriverError.NOT_SUPPORTED">
<td><h3 id="DriverError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The operation is not implemented, supported, or enabled.</p>
</td>
        </tr>
        <tr id="DriverError.INVALID_ARGS">
<td><h3 id="DriverError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>An argument is invalid.</p>
</td>
        </tr>
        <tr id="DriverError.WRONG_TYPE">
<td><h3 id="DriverError.WRONG_TYPE" class="add-link hide-from-toc">WRONG_TYPE</h3></td>
            <td><code>4</code></td>
            <td><p>The subject of the operation is the wrong type to perform the operation.</p>
</td>
        </tr>
        <tr id="DriverError.SHOULD_WAIT">
<td><h3 id="DriverError.SHOULD_WAIT" class="add-link hide-from-toc">SHOULD_WAIT</h3></td>
            <td><code>5</code></td>
            <td><p>The operation cannot be performed currently but potentially could succeed if
the caller waits for a prerequisite to be satisfied.</p>
</td>
        </tr>
</table>

### GetVmoError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetVmoError data-text="GetVmoError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=338)*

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

### PlugDetectCapabilities [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PlugDetectCapabilities data-text="PlugDetectCapabilities"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/plug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/plug.fidl;l=20)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PlugDetectCapabilities.HARDWIRED">
<td><h3 id="PlugDetectCapabilities.HARDWIRED" class="add-link hide-from-toc">HARDWIRED</h3></td>
            <td><code>0</code></td>
            <td><p>Driver is hardwired (will always be plugged in).</p>
</td>
        </tr>
        <tr id="PlugDetectCapabilities.CAN_ASYNC_NOTIFY">
<td><h3 id="PlugDetectCapabilities.CAN_ASYNC_NOTIFY" class="add-link hide-from-toc">CAN_ASYNC_NOTIFY</h3></td>
            <td><code>1</code></td>
            <td><p>Driver is able to asynchronously notify of plug state changes.</p>
</td>
        </tr>
</table>

### SampleFormat [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SampleFormat data-text="SampleFormat"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=14)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SampleFormat.PCM_SIGNED">
<td><h3 id="SampleFormat.PCM_SIGNED" class="add-link hide-from-toc">PCM_SIGNED</h3></td>
            <td><code>1</code></td>
            <td><p>Signed integer Linear Pulse Code Modulation samples, at the host endianness.</p>
</td>
        </tr>
        <tr id="SampleFormat.PCM_UNSIGNED">
<td><h3 id="SampleFormat.PCM_UNSIGNED" class="add-link hide-from-toc">PCM_UNSIGNED</h3></td>
            <td><code>2</code></td>
            <td><p>Unsigned integer Linear Pulse Code Modulation samples, at the host endianness.</p>
</td>
        </tr>
        <tr id="SampleFormat.PCM_FLOAT">
<td><h3 id="SampleFormat.PCM_FLOAT" class="add-link hide-from-toc">PCM_FLOAT</h3></td>
            <td><code>3</code></td>
            <td><p>Floating point samples, encoded per the IEEE-754 standard.</p>
</td>
        </tr>
</table>


## **TABLES**

### ChannelAttributes  {#ChannelAttributes data-text="ChannelAttributes"}


*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=26)*
<p>The specification of a single channel, within the overall channel configuration.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelAttributes.min_frequency">
<td><h3 id="ChannelAttributes.min_frequency" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum frequency guaranteed to be emitted by (or captured in) this channel, in Hz.
If <code>min_frequency</code> is not included, then this channel is assumed to cover the entire
low-frequency range of this device.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="ChannelAttributes.max_frequency">
<td><h3 id="ChannelAttributes.max_frequency" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frequency guaranteed to be emitted by (or captured in) this channel, in Hz.
If <code>max_frequency</code> is not included, then this channel is assumed to cover the entire
high-frequency range of this device.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### ChannelSet  {#ChannelSet data-text="ChannelSet"}


*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=47)*
<p>The specification of a channel configuration.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelSet.attributes">
<td><h3 id="ChannelSet.attributes" class="add-link hide-from-toc">1</h3></td>
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelAttributes'>ChannelAttributes</a>&gt;:64</code>
            </td>
            <td><p>Describes attributes for this channel set.
The size of this vector defines the number of channels supported by this <code>ChannelSet</code>.
Each element of the <code>attributes</code> vector defines attributes of a single channel.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### CodecFormatInfo  {#CodecFormatInfo data-text="CodecFormatInfo"}


*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=42)*
<p>Codec format information.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecFormatInfo.external_delay">
<td><h3 id="CodecFormatInfo.external_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate of the external delay (in nanoseconds) present in the pipeline
for the chosen format. When precisely synchronizing presentation across multiple entities
(e.g. devices), the external delay should be taken into account.
If not included <code>external_delay</code> is unknown.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CodecFormatInfo.turn_on_delay">
<td><h3 id="CodecFormatInfo.turn_on_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>turn_on_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate of the amount of time (in nanoseconds) it takes the hardware to
actually start playback/capture after a <code>Start</code> command is issued.
It may take some time for the hardware to get into fully operational mode, for example due
a power state change. This delay must be taken into account if not getting the initial audio
samples played or captured is not acceptable.
If not included <code>turn_on_delay</code> is unknown.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CodecFormatInfo.turn_off_delay">
<td><h3 id="CodecFormatInfo.turn_off_delay" class="add-link hide-from-toc">3</h3></td>
            <td><code>turn_off_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate of the amount of time (in nanoseconds) it takes the hardware to
actually stop playback/capture after a <code>Stop</code> command is issued.
It may take some time for the hardware to get into fully stopped mode, for example due
a power state change. This delay must be taken into account if playback/capture of samples
after a 'Stop' command is not acceptable.
If not included, the turn off delay is unknown.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### CodecProperties  {#CodecProperties data-text="CodecProperties"}


*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=10)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecProperties.is_input">
<td><h3 id="CodecProperties.is_input" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Driver type is input (true) or output (false)
If not included, then the driver may be used for both input and output.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CodecProperties.manufacturer">
<td><h3 id="CodecProperties.manufacturer" class="add-link hide-from-toc">2</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the manufacturer name. If not included, the manufacturer is unspecified.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CodecProperties.product">
<td><h3 id="CodecProperties.product" class="add-link hide-from-toc">3</h3></td>
            <td><code>product</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the product name. If not included, the product name is unspecified.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CodecProperties.unique_id">
<td><h3 id="CodecProperties.unique_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>unique_id</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td><p>Unique identifier for the codec.
If not included, there is no unique id for the Codec.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CodecProperties.plug_detect_capabilities">
<td><h3 id="CodecProperties.plug_detect_capabilities" class="add-link hide-from-toc">5</h3></td>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>Plug Detect Capabilities.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### CompositeProperties  {#CompositeProperties data-text="CompositeProperties"}


*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=11)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeProperties.manufacturer">
<td><h3 id="CompositeProperties.manufacturer" class="add-link hide-from-toc">2</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the manufacturer name. If not set, the manufacturer is unknown.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CompositeProperties.product">
<td><h3 id="CompositeProperties.product" class="add-link hide-from-toc">3</h3></td>
            <td><code>product</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the product name. If not set, the product name is unknown.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CompositeProperties.unique_id">
<td><h3 id="CompositeProperties.unique_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>unique_id</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td><p>A unique identifier. If not included, there is no unique id for the Device.
<code>unique_id</code> arrays starting with 0x42, 0x54, ... (or <code>BT</code> in ASCII) are
reserved for drivers implementing Bluetooth technologies.
<code>unique_id</code> arrays starting with 0x55, 0x53, 0x42, ... (or <code>USB</code> in ASCII) are
reserved for drivers implementing USB technologies.
Note that even though the above values map to readable ASCII characters, array
values can span the entire uint8 range (0-255).</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="CompositeProperties.clock_domain">
<td><h3 id="CompositeProperties.clock_domain" class="add-link hide-from-toc">5</h3></td>
            <td><code>clock_domain</code></td>
            <td>
                <code><a class='link' href='#ClockDomain'>ClockDomain</a></code>
            </td>
            <td><p>An identifier for the clock domain in which this hardware operates. If
two hardware devices have the same clock domain, their clock rates are
identical and perfectly synchronized. Although these two clocks have the
same rate, the clock positions may be offset from each other by an
arbitrary (but fixed) amount. The clock_domain typically comes from a
system wide entity, such as a platform bus or global clock tree.</p>
<p>There are two special values:</p>
<ul>
<li>
<p><code>CLOCK_DOMAIN_MONOTONIC</code> means the hardware is operating at the same
rate as the system montonic clock.</p>
</li>
<li>
<p><code>CLOCK_DOMAIN_EXTERNAL</code> means the hardware is operating at an unknown
rate and is not synchronized with any known clock, not even with
other clocks in domain <code>CLOCK_DOMAIN_EXTERNAL</code>.</p>
</li>
</ul>
<p>If the domain is not <code>CLOCK_DOMAIN_MONOTONIC</code>, client must use position
notification updates to recover the hardware's clock.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### DaiProperties  {#DaiProperties data-text="DaiProperties"}


*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=12)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DaiProperties.is_input">
<td><h3 id="DaiProperties.is_input" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Driver type is input (true) or output (false)</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DaiProperties.manufacturer">
<td><h3 id="DaiProperties.manufacturer" class="add-link hide-from-toc">2</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the manufacturer name. If not included, the manufacturer is unspecified.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="DaiProperties.product_name">
<td><h3 id="DaiProperties.product_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>product_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the product name. If not included, the product name is unspecified.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="DaiProperties.unique_id">
<td><h3 id="DaiProperties.unique_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>unique_id</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td><p>A unique identifier for the driver.
If not included, there is no unique id for the driver.</p>
<p>Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="DaiProperties.clock_domain">
<td><h3 id="DaiProperties.clock_domain" class="add-link hide-from-toc">5</h3></td>
            <td><code>clock_domain</code></td>
            <td>
                <code><a class='link' href='#ClockDomain'>ClockDomain</a></code>
            </td>
            <td><p>An identifier for the clock domain in which this hardware operates. If
two hardware devices have the same clock domain, their clock rates are
identical and perfectly synchronized. Although these two clocks have the
same rate, the clock positions may be offset from each other by an
arbitrary (but fixed) amount. The clock_domain typically comes from a
system wide entity, such as a platform bus or global clock tree.</p>
<p>There are two special values:</p>
<ul>
<li>
<p><code>CLOCK_DOMAIN_MONOTONIC</code> means the hardware is operating at the same
rate as the system montonic clock.</p>
</li>
<li>
<p><code>CLOCK_DOMAIN_EXTERNAL</code> means the hardware is operating at an unknown
rate and is not synchronized with any known clock, not even with
other clocks in domain <code>CLOCK_DOMAIN_EXTERNAL</code>.</p>
</li>
</ul>
<p>If the domain is not <code>CLOCK_DOMAIN_MONOTONIC</code>, client must use position
notification updates to recover the hardware's clock.</p>
<p>Required.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### DelayInfo  {#DelayInfo data-text="DelayInfo"}


*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=10)*
<p>Delay information as returned by the driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DelayInfo.internal_delay">
<td><h3 id="DelayInfo.internal_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>internal_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate (for the chosen format) of the delay internal to the hardware it
abstracts.</p>
<p>&quot;Internal&quot; refers to the hardware between the hardware interconnect (DAI) and the ring
buffer (e.g. an SoC audio subsystem), whereas &quot;external&quot; refers to hardware on the far side
of any hardware interconnect (DAI) (e.g. hardware codecs).</p>
<p>For a given frame during playback, this is any delay after the driver/HW copies it
out of the ring-buffer, before it exits any hardware interconnect.
For a given frame during recording, this is any delay after it enters the hardware
interconnect, before the driver/HW copies it into the ring-buffer.</p>
<p><code>internal_delay</code> must be taken into account by the client when determining the requirements
for minimum lead time (during playback) and minimum capture delay (during capture).</p>
<p>This delay must not include the inherent delay added by the temporary buffering needed
to copy data in and out of the ring buffer, which is contained in <code>RingBufferProperties</code>
field <code>driver_transfer_bytes</code>.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DelayInfo.external_delay">
<td><h3 id="DelayInfo.external_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate (for the chosen format) of the delay external to the hardware it
abstracts.</p>
<p>&quot;External&quot; refers to hardware on the far side of any hardware interconnect (DAI) (e.g.
hardware codecs), whereas &quot;internal&quot; refers to hardware between the hardware interconnect
(DAI) and the ring buffer (e.g. an SoC audio subsystem).</p>
<p><code>external_delay</code> must be taken into account by the client when determining the requirements
for minimum lead time (during playback) and minimum capture delay (during capture).</p>
<p>If not included, <code>external_delay</code> is unknown. If unknown, a client may treat it however it
chooses (consider it zero or some large number, autodetect it, etc).</p>
<p>Like <code>internal_delay</code>, this delay must not include the inherent delay added by the temporary
buffering needed to copy data in and out of the ring buffer, which is contained in
<code>RingBufferProperties</code> field <code>driver_transfer_bytes</code>.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### Format  {#Format data-text="Format"}


*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=108)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Format.pcm_format">
<td><h3 id="Format.pcm_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_format</code></td>
            <td>
                <code><a class='link' href='#PcmFormat'>PcmFormat</a></code>
            </td>
            <td><p>Format supporting non-compressed PCM samples.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### GainState  {#GainState data-text="GainState"}


*Defined in [fuchsia.hardware.audio/stream_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=9)*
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
<p>Optional.</p>
</td>
        </tr>
        <tr id="GainState.agc_enabled">
<td><h3 id="GainState.agc_enabled" class="add-link hide-from-toc">2</h3></td>
            <td><code>agc_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Current Automatic Gain Control (AGC) state. If not included, AGC is disabled.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="GainState.gain_db">
<td><h3 id="GainState.gain_db" class="add-link hide-from-toc">3</h3></td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Current gain in decibels.</p>
<p>Required.</p>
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
            <td><p>Driver is currently healthy.
No health information is provided if this field is not included.
This allows drivers to signal their health state in scenarios where they have not enough
capabilities or resources to recover on their own, for instance not able to power down the
hardware via a GPIO or control over the power subsystem.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### PcmSupportedFormats  {#PcmSupportedFormats data-text="PcmSupportedFormats"}


*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=72)*
<p>Format supporting non-compressed PCM audio. Each frame consists of one or more
(number_of_channels) samples, stored contiguously. Within the <code>bytes_per_sample</code> allocated for
each sample, <code>valid_bits_per_sample</code> bits of data are stored in the most-significant
(left-justified) portion.
All values listed in each vector are supported. When not all combinations supported by
the driver can be described with one <code>SupportedFormats</code> or <code>PcmSupportedFormats</code>,
<code>GetSupportedFormats</code> returns more than one <code>SupportedFormats</code> in the returned vector.
For more detailed information see <a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_streaming">Audio Driver Streaming Interface</a>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PcmSupportedFormats.channel_sets">
<td><h3 id="PcmSupportedFormats.channel_sets" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelSet'>ChannelSet</a>&gt;:64</code>
            </td>
            <td><p>Vector of possible <code>ChannelSets</code> supported.
A <code>ChannelSet</code> specifies a channel configuration (including a channel-count), plus a number
of optional attributes.
Only one <code>ChannelSet</code> is allowed for each unique channel-count. As a result, no two entries
in <code>channel_sets</code> can contain <code>attributes</code> vectors with the same length.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.sample_formats">
<td><h3 id="PcmSupportedFormats.sample_formats" class="add-link hide-from-toc">2</h3></td>
            <td><code>sample_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleFormat'>SampleFormat</a>&gt;:3</code>
            </td>
            <td><p>Vector of possible <code>SampleFormat</code>s supported.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.bytes_per_sample">
<td><h3 id="PcmSupportedFormats.bytes_per_sample" class="add-link hide-from-toc">3</h3></td>
            <td><code>bytes_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8</code>
            </td>
            <td><p>Vector of possible bytes allocated for each sample. Values must be listed in ascending
order. All values listed in <code>valid_bits_per_sample</code> must fit into at least the largest
<code>bytes_per_sample</code> value.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.valid_bits_per_sample">
<td><h3 id="PcmSupportedFormats.valid_bits_per_sample" class="add-link hide-from-toc">4</h3></td>
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8</code>
            </td>
            <td><p>Vector of possible number of bits containing valid data, within the sample container defined
by <code>bytes_per_sample</code>. Values must be listed in ascending order. All values listed must fit
into the largest <code>bytes_per_sample</code> value. The valid data bits must be most-significant
(left-justified) within the sample container, and any additional bits will be ignored.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PcmSupportedFormats.frame_rates">
<td><h3 id="PcmSupportedFormats.frame_rates" class="add-link hide-from-toc">5</h3></td>
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;:64</code>
            </td>
            <td><p>Vector of possible frame rates supported. Values must be listed in ascending order.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### PlugState  {#PlugState data-text="PlugState"}


*Defined in [fuchsia.hardware.audio/plug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/plug.fidl;l=12)*
<p>Plug state as returned by the driver.
If the driver reports a <code>plug_detect_capabilities</code> equal to HARDWIRED, then the driver should
respond to <code>WatchPlugState</code> only the first time it is called, with <code>plugged</code> set to true and
<code>plug_state_time</code> set to time '0'.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PlugState.plugged">
<td><h3 id="PlugState.plugged" class="add-link hide-from-toc">1</h3></td>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Driver is currently plugged in. Required</p>
</td>
        </tr>
        <tr id="PlugState.plug_state_time">
<td><h3 id="PlugState.plug_state_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>plug_state_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Timestamps the information provided in the rest of the fields of this struct. Required.</p>
</td>
        </tr>
</table>

### RingBufferProperties  {#RingBufferProperties data-text="RingBufferProperties"}


*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=55)*
<p>Properties of the ring buffer. These values don't change once the ring buffer is created.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBufferProperties.external_delay">
<td><h3 id="RingBufferProperties.external_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate (for the chosen format) of the delay external to the hardware it
abstracts. External delay must be taken into account when precisely synchronizing
presentation across multiple entities (e.g. devices).
If not included <code>external_delay</code> is unknown.</p>
<h1>Deprecation</h1>
<p>Not needed anymore since the functionality is available via <code>WatchDelayInfo</code> below.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span> <span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="RingBufferProperties.fifo_depth">
<td><h3 id="RingBufferProperties.fifo_depth" class="add-link hide-from-toc">2</h3></td>
            <td><code>fifo_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size (in bytes) of the temporary buffer used by the driver when consuming or generating ring
buffer contents. Required.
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
<h1>Deprecation</h1>
<p>Not needed anymore since the functionality is available via <code>driver_transfer_bytes</code> below.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span> <span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="RingBufferProperties.needs_cache_flush_or_invalidate">
<td><h3 id="RingBufferProperties.needs_cache_flush_or_invalidate" class="add-link hide-from-toc">3</h3></td>
            <td><code>needs_cache_flush_or_invalidate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to true, indicates that the ring buffer runs in a different cache coherency domain,
and thus clients must ensure that their data writes are flushed all the way to main memory
(during playback), or that their view of the ring buffer must be invalidated before any
reads (during capture). This is because there may be hardware external to the CPUs that
reads/writes main memory, bypassing the CPUs.</p>
<p>When set to false, indicates that the ring buffer runs in the same cache coherency domain as
the CPUs, hence the driver is not required to flush/invalidate the ring buffer.
Note that in this case, the driver and client still must synchronize their data access, for
instance by inserting the appropriate acquire fences before reading and releasing fences
after writing.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBufferProperties.turn_on_delay">
<td><h3 id="RingBufferProperties.turn_on_delay" class="add-link hide-from-toc">4</h3></td>
            <td><code>turn_on_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate of the time needed for the hardware to emit (during playback) or
accept (during capture) frames, after a channel is activated by <code>SetActiveChannels</code>.
The driver estimates that after <code>SetActiveChannels(channel)-&gt;(set_time)</code> enables a channel,
its data will resume flowing at approximately <code>set_time</code> + <code>turn_on_delay</code>.
Hardware can take time to become fully operational (e.g. due to a power state change, or
communication delays between a Bluetooth driver's multiple hardware entities). The client
must take this delay into account, if it is unacceptable to drop the actual audio frames
and instead play/capture silence during this interval.
If not included, <code>turn_on_delay</code> is unknown.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="RingBufferProperties.driver_transfer_bytes">
<td><h3 id="RingBufferProperties.driver_transfer_bytes" class="add-link hide-from-toc">5</h3></td>
            <td><code>driver_transfer_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size (in bytes) of the temporary buffer used by the driver/HW when consuming or generating
the ring buffer contents.</p>
<p>The ring buffer contents must be produced and consumed at the rate specified with the
<code>CreateRingBuffer</code> command, using data transfers between a temporary buffer and the ring
buffer. For playback, audio frames are consumed by the driver in transfers as large as
<code>driver_transfer_bytes</code>. For capture, audio frames are produced by the driver in transfers
as large as <code>driver_transfer_bytes</code>. In both cases, this many frames must accumulate before
they are read from or committed to the ring buffer.</p>
<p>These data transfers mean that there is always a section of the ring buffer that is unsafe
for the client to be writing/reading. This unsafe buffer region is defined on one side by
the current position 'P', and on the other side by the 'safe pointer' location 'S'. Once the
ring buffer starts, these two pointers begin moving. 'P' begins moving from position 0 at
the <code>start_time</code> from <code>Start</code>. The region between these pointers must not be read or
written by the client at that time. The diagrams below note these pointers as 'P' and 'S'.</p>
<p>During playback, client must write data BEFORE hardware transfers occur. During capture,
client can read captured data only AFTER hardware transfers occur. For this reason, during
playback 'S' is always ahead of 'P', whereas during capture 'S' is always behind 'P'.</p>
<h2>Playback</h2>
<p>Before they start the ring buffer, clients may safely write any ring buffer location. It is
recommended that they write at least <code>driver_transfer_bytes</code> of initial audio, since they
must always stay at least that far ahead of where the driver/HW is reading, and upon <code>Start</code>
the hardware might immediately consume that much data from the ring buffer. Otherwise, the
client relies on the zeroed-out contents of the VMO to be the initial audio read by the
driver/HW.</p>
<pre><code>                                      Ring Buffer
 +-------------------------+-------------------------------------------------------------+
 |&lt;---                                 safe to write                                 ---&gt;|
 |             (to pre-populate the ring buffer before starting the hardware)            |
 +-------------------------+-------------------------------------------------------------+
 0=P                       S                                                             0
</code></pre>
<p>Once the ring buffer is started, it is not safe for the client to write data to the ring
buffer between 'P' and 'S', because this represents data already in use (potentially already
consumed). The client may safely write the rest of the ring buffer (between 'S' and '0/P').</p>
<pre><code>                                      Ring Buffer
 +-------------------------+-------------------------------------------------------------+
 |&lt;--- unsafe to write ---&gt;|&lt;---                    safe to write                    ---&gt;|
 |&lt; driver_transfer_bytes &gt;|           (empty unless prewritten by the client)           |
 +-------------------------+-------------------------------------------------------------+
 0=P                       S                                                             0
</code></pre>
<p>As time passes, the driver/HW reads the data in chunks of <code>driver_transfer_bytes</code> or less,
at the rate specified in <code>CreateRingBuffer</code>. The Position/Safe pointers move to the right at
the same rate, but do so smoothly. As a result, the &quot;unsafe for client writes&quot; area moves
gradually through the ring buffer, while maintaining a constant size equal to
<code>driver_transfer_bytes</code>. Thus, after some period we now have:</p>
<pre><code>                                      Ring Buffer
 +------------+-------------------------+------------------------------------------------+
 |&lt;-- safe --&gt;|&lt;--- unsafe to write ---&gt;|&lt;--               safe to write              --&gt;|
 |  to write  |&lt; driver_transfer_bytes &gt;|       (not yet consumed by the hardware)       |
 +------------+-------------------------+------------------------------------------------+
 0            P                         S                                                0
</code></pre>
<p>Later, 'S' wraps around the ring buffer before 'P' does. Note that the region from 0 to 'S',
plus the region from 'P' to the end of the ring buffer, adds up to <code>driver_transfer_bytes</code>:</p>
<pre><code>                                      Ring Buffer
 +---------------+------------------------------------------------------------+----------+
 |&lt;--- unsafe --&gt;|&lt;---                   safe to write                    ---&gt;|&lt;-unsafe-&gt;|
 |&lt; driver_transf|                                                            |er_bytes &gt;|
 +---------------+------------------------------------------------------------+----------+
 0               S                                                            P          0
</code></pre>
<p>In steady state, any area outside of the pointers 'P' and 'S' is safe to write:</p>
<pre><code>                                      Ring Buffer
 +--------------------------------+-------------------------+----------------------------+
 [&lt;--       safe to write      --&gt;|&lt;--- unsafe to write ---&gt;|&lt;--     safe to write    --&gt;|
 |  (prior data already consumed) |&lt; driver_transfer_bytes &gt;|                            |
 +--------------------------------+-------------------------+----------------------------+
 0                                P                         S                            0
</code></pre>
<h2>Recording</h2>
<p>While recording, it is only safe for the client to read that part of the ring buffer that is
not simultaneously being written by the driver/HW. Before capture begins, it may read the
entire ring buffer, but the driver has not yet written anything for the client to read. This
is the ring buffer at the moment that the client starts the ring buffer:</p>
<pre><code>                                      Ring Buffer
 +---------------------------------------------------------------------------------------+
 [&lt;---                     empty (not yet written by the hardware)                    --&gt;|
 +---------------------------------------------------------------------------------------+
0=S=P                                                                                    0
</code></pre>
<p>Once capture begins, the driver/HW acquires frames, eventually making its first data
transfer to the ring buffer starting at '0'. These transfers are of unknown size but may be
as large as <code>driver_transfer_bytes</code>; they occur at the rate specified in <code>CreateRingBuffer</code>.
Before the driver/HW has written at least <code>driver_transfer_bytes</code> into the ring buffer, the
client cannot yet safely read any of the newly captured frames:</p>
<pre><code>                                      Ring Buffer
 +--------------+------------------------------------------------------------------------+
 [&lt;-- unsafe --&gt;|&lt;--                           safe to read                           --&gt;|
 |&lt; driver_transfer_bytes &gt;|     (but empty, not yet written by the hardware)            |
 +--------------+------------------------------------------------------------------------+
0=S             P                                                                        0
</code></pre>
<p>Once the driver/HW has written at least <code>driver_transfer_bytes</code> of data into the ring
buffer, 'S' begins to smoothly move forward at the same rate as 'P' (as determined by the
ring buffer's rate and sample format). The client can safely read frames in the region
between '0' and 'S'. It is unsafe for the client to read data between 'S' and 'P', because
this is where the driver/HW is simultaneously writing. This region gradually  progresses
across the ring buffer, maintaining a constant size of <code>driver_transfer_bytes</code>.
After some time we have:</p>
<pre><code>                                      Ring Buffer
 +----------------+-------------------------+--------------------------------------------+
 [&lt; safe to read &gt;|&lt;---  unsafe to read ---&gt;|&lt;--             safe to read             --&gt;|
 | captured audio |&lt; driver_transfer_bytes &gt;|      (not yet written by the hardware)     |
 +----------------+-------------------------+--------------------------------------------+
 0                S                         P                                            0
</code></pre>
<p>Later, 'P' wraps around the ring buffer before 'S' does. Note that the region from 0 to 'P',
plus the region from 'S' to the end of the ring buffer, adds up to <code>driver_transfer_bytes</code>:</p>
<pre><code>                                      Ring Buffer
 +-----------+------------------------------------------------------------+--------------+
 |&lt;--unsafe-&gt;|&lt;---                    safe to read                    ---&gt;|&lt;---unsafe---&gt;|
 |&lt; driver_tr|                      (captured audio)                      |ansfer_bytes &gt;|
 +-----------+------------------------------------------------------------+--------------+
 0           P                                                            S              0
</code></pre>
<p>In steady state, i.e. once the process has wrapped around the ring buffer, any area outside
of pointers 'S' and 'P' is safe to read:</p>
<pre><code>                                      Ring Buffer
 +--------------------------------+-------------------------+----------------------------+
 [&lt;--       safe to read       --&gt;|&lt;---      unsafe     ---&gt;|&lt;--     safe to read     --&gt;|
 |                                |&lt; driver_transfer_bytes &gt;|                            |
 +--------------------------------+-------------------------+----------------------------+
 0                                S                         P                            0
</code></pre>
<h2>Hardware versus software</h2>
<p>The ring buffer data may be directly consumed/generated by hardware, i.e.
<code>driver_transfer_bytes</code> can be mapped directly to the size of a hardware FIFO block, since a
hardware FIFO block determines the upper limit amount of data read ahead or held back.
Note that if the FIFO buffer is not used in the traditional &quot;high water&quot; way (such as a
&quot;ping pong&quot; design where only half the FIFO size is used at any time -- even during the very
first transfers at <code>Start</code> time), then <code>driver_transfer_bytes</code> may be set to a smaller value
but must be at least equal to the largest amount of data ever stored in the FIFO buffer.
Even if the transfer size never exceeds half the size of the FIFO, if the full size of the
FIFO is used (for instance, upon <code>Start</code> when filling an initially empty hardware FIFO),
then <code>driver_transfer_bytes</code> must be set to the entire size of the FIFO buffer.</p>
<p>The ring buffer data may instead be consumed/generated by audio driver software that is
conceptually situated between the ring buffer and the audio hardware. In this case, for
playback, the <code>driver_transfer_bytes</code> read ahead amount must be large enough such that the
driver guarantees no undetected underruns, based on the client requirement to generate data
based on the <code>CreateRingBuffer</code> rate and the <code>start_time</code> from <code>Start</code>. For capture,
<code>driver_transfer_bytes</code> must be large enough for the driver to guarantee no underruns when
generating the data as determined by the <code>CreateRingBuffer</code> and <code>Start</code> commands.</p>
<p><code>driver_transfer_bytes</code> must not include the impact of delays caused by hardware or software
processing abstracted by the driver. Those delays are communicated by <code>internal_delay</code> and
<code>external_delay</code> fields in <code>DelayInfo</code>; they are orthogonal to this value.</p>
<p>Required.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>

### StreamProperties  {#StreamProperties data-text="StreamProperties"}


*Defined in [fuchsia.hardware.audio/stream_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=26)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamProperties.unique_id">
<td><h3 id="StreamProperties.unique_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>unique_id</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td><p>A unique identifier. If not included, there is no unique id for the StreamConfig.
<code>unique_id</code> arrays starting with 0x42, 0x54, ... (or <code>BT</code> in ASCII) are
reserved for drivers implementing Bluetooth technologies.
<code>unique_id</code> arrays starting with 0x55, 0x53, 0x42, ... (or <code>USB</code> in ASCII) are
reserved for drivers implementing USB technologies.
Note that even though the above values map to readable ASCII characters, array
values can span the entire uint8 range (0-255).</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="StreamProperties.is_input">
<td><h3 id="StreamProperties.is_input" class="add-link hide-from-toc">2</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Driver type is input (true) or output (false)</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.can_mute">
<td><h3 id="StreamProperties.can_mute" class="add-link hide-from-toc">3</h3></td>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Gain mute capability. If not included, the StreamConfig can't mute.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="StreamProperties.can_agc">
<td><h3 id="StreamProperties.can_agc" class="add-link hide-from-toc">4</h3></td>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Automatic Gain Control (AGC) capability. If not included, the StreamConfig can't AGC.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="StreamProperties.min_gain_db">
<td><h3 id="StreamProperties.min_gain_db" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in decibels.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.max_gain_db">
<td><h3 id="StreamProperties.max_gain_db" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in decibels.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.gain_step_db">
<td><h3 id="StreamProperties.gain_step_db" class="add-link hide-from-toc">7</h3></td>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain step in decibels, this value must not be negative, but may be zero to convey an
effectively continuous range of values. Must not exceed <code>max_gain_db</code> - <code>min_gain_db</code>.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.plug_detect_capabilities">
<td><h3 id="StreamProperties.plug_detect_capabilities" class="add-link hide-from-toc">8</h3></td>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>Plug Detect Capabilities.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="StreamProperties.manufacturer">
<td><h3 id="StreamProperties.manufacturer" class="add-link hide-from-toc">9</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the manufacturer name. If not included, the manufacturer is unspecified.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="StreamProperties.product">
<td><h3 id="StreamProperties.product" class="add-link hide-from-toc">10</h3></td>
            <td><code>product</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>UI string for the product name. If not included, the product name is unspecified.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="StreamProperties.clock_domain">
<td><h3 id="StreamProperties.clock_domain" class="add-link hide-from-toc">11</h3></td>
            <td><code>clock_domain</code></td>
            <td>
                <code><a class='link' href='#ClockDomain'>ClockDomain</a></code>
            </td>
            <td><p>An identifier for the clock domain in which this hardware operates. If
two hardware devices have the same clock domain, their clock rates are
identical and perfectly synchronized. Although these two clocks have the
same rate, the clock positions may be offset from each other by an
arbitrary (but fixed) amount. The clock_domain typically comes from a
system wide entity, such as a platform bus or global clock tree.</p>
<p>There are two special values:</p>
<ul>
<li>
<p><code>CLOCK_DOMAIN_MONOTONIC</code> means the hardware is operating at the same
rate as the system montonic clock.</p>
</li>
<li>
<p><code>CLOCK_DOMAIN_EXTERNAL</code> means the hardware is operating at an unknown
rate and is not synchronized with any known clock, not even with
other clocks in domain <code>CLOCK_DOMAIN_EXTERNAL</code>.</p>
</li>
</ul>
<p>If the domain is not <code>CLOCK_DOMAIN_MONOTONIC</code>, client must use position
notification updates to recover the hardware's clock.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### SupportedFormats  {#SupportedFormats data-text="SupportedFormats"}


*Defined in [fuchsia.hardware.audio/ring_buffer_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=57)*
<p>All the possible formats supported by this device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SupportedFormats.pcm_supported_formats">
<td><h3 id="SupportedFormats.pcm_supported_formats" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_supported_formats</code></td>
            <td>
                <code><a class='link' href='#PcmSupportedFormats'>PcmSupportedFormats</a></code>
            </td>
            <td><p>Supported formats for non-compressed PCM samples, with attributes.</p>
<p>Required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Codec_GetDaiFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Codec_GetDaiFormats_Result data-text="Codec_GetDaiFormats_Result"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=155)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Codec_SetDaiFormat_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Codec_SetDaiFormat_Result data-text="Codec_SetDaiFormat_Result"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=163)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_CreateRingBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_CreateRingBuffer_Result data-text="Composite_CreateRingBuffer_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=122)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_CreateRingBuffer_Result.response">
<td><h3 id="Composite_CreateRingBuffer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_CreateRingBuffer_Response'>Composite_CreateRingBuffer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_CreateRingBuffer_Result.err">
<td><h3 id="Composite_CreateRingBuffer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_GetDaiFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_GetDaiFormats_Result data-text="Composite_GetDaiFormats_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=137)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_GetDaiFormats_Result.response">
<td><h3 id="Composite_GetDaiFormats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_GetDaiFormats_Response'>Composite_GetDaiFormats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_GetDaiFormats_Result.err">
<td><h3 id="Composite_GetDaiFormats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_GetRingBufferFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_GetRingBufferFormats_Result data-text="Composite_GetRingBufferFormats_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=105)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_GetRingBufferFormats_Result.response">
<td><h3 id="Composite_GetRingBufferFormats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_GetRingBufferFormats_Response'>Composite_GetRingBufferFormats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_GetRingBufferFormats_Result.err">
<td><h3 id="Composite_GetRingBufferFormats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_Reset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_Reset_Result data-text="Composite_Reset_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_Reset_Result.response">
<td><h3 id="Composite_Reset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_Reset_Response'>Composite_Reset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_Reset_Result.err">
<td><h3 id="Composite_Reset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_SetDaiFormat_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_SetDaiFormat_Result data-text="Composite_SetDaiFormat_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=152)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_SetDaiFormat_Result.response">
<td><h3 id="Composite_SetDaiFormat_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_SetDaiFormat_Response'>Composite_SetDaiFormat_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_SetDaiFormat_Result.err">
<td><h3 id="Composite_SetDaiFormat_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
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
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=93)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Dai_GetRingBufferFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Dai_GetRingBufferFormats_Result data-text="Dai_GetRingBufferFormats_Result"}
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=101)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_GetVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RingBuffer_GetVmo_Result data-text="RingBuffer_GetVmo_Result"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=402)*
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=459)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_WatchDelayInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RingBuffer_WatchDelayInfo_Result data-text="RingBuffer_WatchDelayInfo_Result"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=469)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_WatchDelayInfo_Result.response">
<td><h3 id="RingBuffer_WatchDelayInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_WatchDelayInfo_Response'>RingBuffer_WatchDelayInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_WatchDelayInfo_Result.framework_err">
<td><h3 id="RingBuffer_WatchDelayInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CLOCK_DOMAIN_EXTERNAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/clock.fidl;l=8">CLOCK_DOMAIN_EXTERNAL</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="CLOCK_DOMAIN_MONOTONIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/clock.fidl;l=7">CLOCK_DOMAIN_MONOTONIC</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_CHANNELS_IN_RING_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=6">MAX_COUNT_CHANNELS_IN_RING_BUFFER</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_CHANNEL_SETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=8">MAX_COUNT_CHANNEL_SETS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DAI_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=10">MAX_COUNT_DAI_FORMATS</a></td>
                <td>
                    <code><a class='link' href='#MAX_COUNT_FORMATS'>MAX_COUNT_FORMATS</a></code>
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
        <tr id="MAX_COUNT_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/common.fidl;l=9">MAX_COUNT_FORMATS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=11">MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=7">MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=10">MAX_COUNT_SUPPORTED_RATES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_SAMPLE_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=9">MAX_COUNT_SUPPORTED_SAMPLE_FORMATS</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer_format.fidl;l=12">MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DAI_UI_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=9">MAX_DAI_UI_STRING_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_UI_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/common.fidl;l=7">MAX_UI_STRING_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="UNIQUE_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/common.fidl;l=6">UNIQUE_ID_SIZE</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ClockDomain">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/clock.fidl;l=6">ClockDomain</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="ElementId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=8">ElementId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="TopologyId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=9">TopologyId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### CodecConnectorService {#CodecConnectorService data-text="CodecConnectorService"}

*Defined in [fuchsia.hardware.audio/codec_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec_connector.fidl;l=31)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="codec_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec_connector.fidl;l=32">codec_connector</a></td>
            <td>
                <code>fuchsia.hardware.audio/CodecConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### CodecService {#CodecService data-text="CodecService"}

*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=182)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="codec">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=183">codec</a></td>
            <td>
                <code>fuchsia.hardware.audio/Codec</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### CompositeConnectorService {#CompositeConnectorService data-text="CompositeConnectorService"}

*Defined in [fuchsia.hardware.audio/composite_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite_connector.fidl;l=16)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="composite_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite_connector.fidl;l=17">composite_connector</a></td>
            <td>
                <code>fuchsia.hardware.audio/CompositeConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### DaiConnectorService {#DaiConnectorService data-text="DaiConnectorService"}

*Defined in [fuchsia.hardware.audio/dai_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_connector.fidl;l=29)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="dai_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_connector.fidl;l=30">dai_connector</a></td>
            <td>
                <code>fuchsia.hardware.audio/DaiConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### DaiService {#DaiService data-text="DaiService"}

*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=125)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="dai">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=126">dai</a></td>
            <td>
                <code>fuchsia.hardware.audio/Dai</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### DeviceService {#DeviceService data-text="DeviceService"}

*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=155)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=156">device</a></td>
            <td>
                <code>fuchsia.hardware.audio/Composite</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### StreamConfigConnectorInputService {#StreamConfigConnectorInputService data-text="StreamConfigConnectorInputService"}

*Defined in [fuchsia.hardware.audio/stream_config_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=37)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="stream_config_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=38">stream_config_connector</a></td>
            <td>
                <code>fuchsia.hardware.audio/StreamConfigConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### StreamConfigConnectorOutputService {#StreamConfigConnectorOutputService data-text="StreamConfigConnectorOutputService"}

*Defined in [fuchsia.hardware.audio/stream_config_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=44)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="stream_config_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=45">stream_config_connector</a></td>
            <td>
                <code>fuchsia.hardware.audio/StreamConfigConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### StreamConfigConnectorService {#StreamConfigConnectorService data-text="StreamConfigConnectorService"}

*Defined in [fuchsia.hardware.audio/stream_config_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=30)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="stream_config_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config_connector.fidl;l=31">stream_config_connector</a></td>
            <td>
                <code>fuchsia.hardware.audio/StreamConfigConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### StreamConfigService {#StreamConfigService data-text="StreamConfigService"}

*Defined in [fuchsia.hardware.audio/stream_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=186)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="stream_config">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=187">stream_config</a></td>
            <td>
                <code>fuchsia.hardware.audio/StreamConfig</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
