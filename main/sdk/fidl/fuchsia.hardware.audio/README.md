<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.audio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>
<p>This file defines the PacketStream protocols, which are used for streaming
packet-based (e.g. encoded) audio, for both playback and capture.</p>


## **PROTOCOLS**

## Codec {#Codec}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=80)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/codec">[Audio Codec Interface]</a>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and no Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<p><b>DEPRECATED </b></p>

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

### Reset {#Codec.Reset}

<p>Resets the codec.
<code>Reset</code> returns when the reset is completed. If the driver can't successfully reset the
codec it will close the codec protocol channel, in this case the client may obtain a new
codec protocol channel and retry.</p>



#### Request {#Codec.Reset_Request}

&lt;EMPTY&gt;


#### Response {#Codec.Reset_Response}

&lt;EMPTY&gt;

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
<a href="//docs/development/audio/drivers/codec.md">Codec Interface</a></p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and no Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<p><b>DEPRECATED </b></p>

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
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=154)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreatePacketStream {#Composite.CreatePacketStream}

<p><code>CreatePacketStream</code> is sent by clients to select a packet-stream format for the
<code>PACKET_STREAM</code> processing element specified by <code>processing_element_id</code>. The format is
based on information that the driver provides in <code>GetPacketStreamFormats</code>, what is
supported by the client, and any other requirement. The returned <code>packet_stream_control</code>
channel is used to access and control the packet stream protocol served by the driver.</p>
<p>Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned by
<code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>PACKET_STREAM</code>.
Returns <code>SHOULD_WAIT</code> if the server cannot create a packet stream for this element/format
at this time, but it should be able to at some future time. This request can be retried.
Returns <code>NOT_SUPPORTED</code> if the driver does not support packet streams, or if the specified
<code>format</code> is not supported.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Composite.CreatePacketStream_Request}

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
                <code><a class='link' href='#Format2'>Format2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>packet_stream_control</code></td>
            <td>
                <code>server_end:<a class='link' href='#PacketStreamControl'>PacketStreamControl</a></code>
            </td>
        </tr>
</table>


#### Response {#Composite.CreatePacketStream_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_CreatePacketStream_Result'>Composite_CreatePacketStream_Result</a></code>
            </td>
        </tr>
</table>

### CreateRingBuffer {#Composite.CreateRingBuffer}

<p><code>CreateRingBuffer</code> is sent by clients to select a ring buffer format for the <code>RING_BUFFER</code>
processing element specified by <code>processing_element_id</code>. The format is based on information
that the driver provides in <code>GetRingBufferFormats</code>, what is supported by the client, and
any other requirement. The returned <code>ring_buffer</code> channel is used to access and control the
audio buffer provided by the driver.
Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>RING_BUFFER</code>.
Returns <code>NOT_SUPPORTED</code> if the driver does not support ring buffers, or if the specified
<code>format</code> is not supported.</p>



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
                <code><a class='link' href='#Format2'>Format2</a></code>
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
the parameters in DaiSupportedFormats may be supported.
The vector returned to the caller must contain at least one entry.</p>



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

### GetPacketStreamFormats {#Composite.GetPacketStreamFormats}

<p>Retrieves the packet-stream formats supported by a <code>PACKET_STREAM</code> processing element
in the topologies supported by this driver, as returned by <code>GetElements</code> and <code>GetTopologies</code>
from fuchsia.hardware.audio.signalprocessing.</p>
<p>Returns <code>SHOULD_WAIT</code> if the packet-stream formats are not available at this time. The
client may retry this request at a later time.
Returns <code>INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned by
<code>GetElements</code>.
Returns <code>WRONG_TYPE</code> if the <code>ElementType</code> of the element represented by the id is not
<code>PACKET_STREAM</code>.
Returns <code>NOT_SUPPORTED</code> if the driver does not support packet streams.
Returning a vector with multiple <code>SupportedFormats2</code> enables cases where exclusive
combinations of the parameters in <code>SupportedFormats2</code> may be supported.
The vector returned to the caller must contain at least one entry.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Composite.GetPacketStreamFormats_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#Composite.GetPacketStreamFormats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_GetPacketStreamFormats_Result'>Composite_GetPacketStreamFormats_Result</a></code>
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
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Composite_GetProperties_Result'>Composite_GetProperties_Result</a></code>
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
Retrieving multiple <code>SupportedFormats2</code> allows for cases where exclusive combinations of
the parameters in <code>SupportedFormats2</code> may be supported.
The vector returned to the caller must contain at least one entry.</p>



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
As a result, all channels obtained by <code>CreateRingBuffer</code> or <code>CreatePacketStream</code> will be
closed.</p>
<p><code>Reset</code> returns when the hardware is fully reset. At this point, a client would need to
reconfigure any DAI interconnects, select a signal processing topology and reconfigure
any processing elements, and reconstruct any ring buffers and packet streams.</p>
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

<p>Connect to a <code>Composite</code> protocol.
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
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=68)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/dai">Digital Audio Interface</a>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<p><b>DEPRECATED </b></p>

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
<a href="//docs/development/audio/drivers/dai.md">Digital Audio Interface</a></p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one DAI and one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<p><b>DEPRECATED </b></p>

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

## PacketStreamControl {#PacketStreamControl}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=148)*
<p>Control protocol for establishing and managing the packet stream.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### AllocateVmos {#PacketStreamControl.AllocateVmos}

<p>Request the driver to allocate VMOs for data transfer.
Returns the allocated VMOs and their assigned IDs.</p>
<p>The returned VMO handle must include ZX_RIGHT_TRANSFER, ZX_RIGHT_READ and ZX_RIGHT_MAP.
If the packet stream is an output stream, then the handle must also include
ZX_RIGHT_WRITE.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>min_vmo_size</code> is zero or <code>vmo_count</code> is zero.
Returns <code>ZX_ERR_NO_MEMORY</code> if the driver cannot allocate the requested VMOs.
Returns <code>ZX_ERR_BAD_STATE</code> if VMOs are already allocated or registered, or if the
stream is already started. Call <code>DeallocateVmos</code> or <code>UnregisterVmos</code> first to
reconfigure.</p>



#### Request {#PacketStreamControl.AllocateVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocateVmosConfig'>AllocateVmosConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamControl.AllocateVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_AllocateVmos_Result'>PacketStreamControl_AllocateVmos_Result</a></code>
            </td>
        </tr>
</table>

### DeallocateVmos {#PacketStreamControl.DeallocateVmos}

<p>Releases all VMOs previously allocated via <code>AllocateVmos</code>.
This also occurs automatically when the <code>PacketStreamControl</code> channel is closed.</p>
<p>Returns <code>ZX_ERR_BAD_STATE</code> if VMOs are not currently allocated, or if the stream is
not stopped.</p>



#### Request {#PacketStreamControl.DeallocateVmos_Request}

&lt;EMPTY&gt;


#### Response {#PacketStreamControl.DeallocateVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_DeallocateVmos_Result'>PacketStreamControl_DeallocateVmos_Result</a></code>
            </td>
        </tr>
</table>

### GetPacketStreamSink {#PacketStreamControl.GetPacketStreamSink}

<p>Connects to the data sink implemented by the driver.
This is used for audio <strong>Output</strong> where the driver consumes data.</p>
<p>Flow:</p>
<ol>
<li>App writes audio data to a registered VMO.</li>
<li>App flushes the cache for the written region (if <code>needs_cache_flush_or_invalidate</code> is
true).</li>
<li>App calls <code>PacketStreamSink.PutPacket</code> with the location of the data.</li>
<li>Driver consumes the data.</li>
</ol>
<p>If this method is called multiple times, the previous <code>PacketStreamSink</code> channel is closed,
and any pending requests on that channel are discarded. The new channel replaces the old
one.</p>
<p>Returns <code>ZX_ERR_NOT_SUPPORTED</code> if the stream is an input stream, or if the driver does
not support this method.</p>



#### Request {#PacketStreamControl.GetPacketStreamSink_Request}

&lt;EMPTY&gt;


#### Response {#PacketStreamControl.GetPacketStreamSink_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_GetPacketStreamSink_Result'>PacketStreamControl_GetPacketStreamSink_Result</a></code>
            </td>
        </tr>
</table>

### GetProperties {#PacketStreamControl.GetProperties}

<p>Accessor for top level static properties.</p>



#### Request {#PacketStreamControl.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#PacketStreamControl.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_GetProperties_Result'>PacketStreamControl_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### RegisterVmos {#PacketStreamControl.RegisterVmos}

<p>Registers client-allocated VMOs with the driver.</p>
<p>The registered VMO handle must include ZX_RIGHT_TRANSFER, ZX_RIGHT_READ and ZX_RIGHT_MAP.
If the packet stream is an input stream, then the handle must also include
ZX_RIGHT_WRITE.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>vmo_infos</code> is empty, or if any VMO handle is invalid,
or if duplicate <code>vmo_id</code>s are found.
Returns <code>ZX_ERR_ACCESS_DENIED</code> if any VMO does not have the required rights.
Returns <code>ZX_ERR_BAD_STATE</code> if VMOs are already registered or allocated, or if the
stream is already started. Call <code>UnregisterVmos</code> or <code>DeallocateVmos</code> first to
reconfigure.</p>



#### Request {#PacketStreamControl.RegisterVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RegisterVmosConfig'>RegisterVmosConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamControl.RegisterVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_RegisterVmos_Result'>PacketStreamControl_RegisterVmos_Result</a></code>
            </td>
        </tr>
</table>

### SetPacketStreamSink {#PacketStreamControl.SetPacketStreamSink}

<p>Provides a data sink to the driver.
This is used for audio <strong>Input</strong> where the driver produces data.</p>
<p>Flow:</p>
<ol>
<li>Driver writes audio data to a registered VMO.</li>
<li>Driver calls <code>PacketStreamSink.PutPacket</code> with the location of the data.</li>
<li>App receives <code>PutPacket</code>.</li>
<li>App invalidates the cache for the region (if <code>needs_cache_flush_or_invalidate</code> is
true).</li>
<li>App reads the data.</li>
</ol>
<p>If this method is called multiple times, the driver closes the previous <code>PacketStreamSink</code>
channel. The new channel replaces the old one.</p>
<p>Returns <code>ZX_ERR_NOT_SUPPORTED</code> if the stream is an output stream, or if the driver does
not support this method.</p>



#### Request {#PacketStreamControl.SetPacketStreamSink_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControlSetPacketStreamSinkRequest'>PacketStreamControlSetPacketStreamSinkRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamControl.SetPacketStreamSink_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_SetPacketStreamSink_Result'>PacketStreamControl_SetPacketStreamSink_Result</a></code>
            </td>
        </tr>
</table>

### Start {#PacketStreamControl.Start}

<p>Start the packet-stream.</p>
<p>Returns <code>ZX_ERR_BAD_STATE</code> if:</p>
<ul>
<li>Buffers have not been allocated (if <code>DRIVER_OWNED</code> was specified)
and/or registered (if <code>CLIENT_OWNED</code> was specified). This is not applicable if
<code>INLINE</code> is supported.</li>
<li>The stream is already started.</li>
</ul>



#### Request {#PacketStreamControl.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControlStartRequest'>PacketStreamControlStartRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamControl.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_Start_Result'>PacketStreamControl_Start_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#PacketStreamControl.Stop}

<p>Stop the packet-stream.</p>
<p>Once the response is received, the stream is halted.</p>
<p>Behavior depends on the stream direction:</p>
<ul>
<li><strong>Output</strong>: The driver stops consuming packets. Any pending <code>PacketStreamSink.PutPacket</code>
requests will remain pending until <code>Start</code> is called again. Clients may call
<code>PacketStreamSink.FlushPackets</code> after <code>Stop</code> to discard these pending packets.</li>
<li><strong>Input</strong>: The driver stops producing packets. No further <code>PacketStreamSink.PutPacket</code>
calls will be made by the driver until <code>Start</code> is called again.</li>
</ul>
<p>Note that since <code>PacketStreamSink</code> uses a separate channel, there is no strict ordering
guarantee between <code>Stop</code> and <code>PacketStreamSink.PutPacket</code>:</p>
<ul>
<li>For <strong>Output</strong>, some in-flight <code>PacketStreamSink.PutPacket</code> calls may
complete successfully after <code>Stop</code> has returned.</li>
<li>For <strong>Input</strong>, some in-flight <code>PacketStreamSink.PutPacket</code> calls may
arrive at the client after <code>Stop</code> has returned.</li>
</ul>
<p>Returns <code>ZX_ERR_BAD_STATE</code> if the stream is not started.</p>



#### Request {#PacketStreamControl.Stop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControlStopRequest'>PacketStreamControlStopRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamControl.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_Stop_Result'>PacketStreamControl_Stop_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterVmos {#PacketStreamControl.UnregisterVmos}

<p>Unregisters all VMOs previously registered via <code>RegisterVmos</code>.
This also occurs automatically when the <code>PacketStreamControl</code> channel is closed.</p>
<p>Returns <code>ZX_ERR_BAD_STATE</code> if VMOs are not currently registered, or if the stream is
not stopped.</p>



#### Request {#PacketStreamControl.UnregisterVmos_Request}

&lt;EMPTY&gt;


#### Response {#PacketStreamControl.UnregisterVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_UnregisterVmos_Result'>PacketStreamControl_UnregisterVmos_Result</a></code>
            </td>
        </tr>
</table>

## PacketStreamSink {#PacketStreamSink}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=309)*
<p>The protocol for streaming packet-based audio data.
This protocol functions as a data sink. The "server" of this protocol consumes packets,
and the "client" produces packets.</p>
<p>This protocol can be used in two directions:</p>
<ol>
<li><strong>Output (Client -&gt; Driver)</strong>: The Driver implements <code>PacketStreamSink</code>. The Client (App)
calls <code>PutPacket</code>.</li>
<li><strong>Input (Driver -&gt; Client)</strong>: The Client (App) implements <code>PacketStreamSink</code>. The Driver
calls <code>PutPacket</code>.</li>
</ol>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Drain {#PacketStreamSink.Drain}

<p>Waits until all packets submitted via <code>PutPacket</code> before this call have been decoded
and exited this <code>PACKET_STREAM</code> element (end of stream).</p>
<p>Only used for output streams, where the driver serves <code>PacketStreamSink</code>. For input
streams the client serves it; the driver doesn't call this method, and the client
replies <code>ZX_ERR_NOT_SUPPORTED</code>.</p>
<p>The reply is sent once the last of those packets has been decoded and exited this
<code>PACKET_STREAM</code> element (this does not assert that audio has passed through downstream
signalprocessing elements or been acoustically emitted to a listener), or right away
if none are left. Packets submitted after <code>Drain</code> are processed normally and are not
waited on, and the stream stays started after the reply.</p>
<p><code>PacketStreamControl.Stop</code> doesn't cancel a pending <code>Drain</code>. Like pending <code>PutPacket</code>
requests, it waits for <code>Start</code> and completes once those packets have exited the element.
Behavior when called before <code>PacketStreamControl.Start</code>, while stopped, or concurrently
with another in-flight <code>Drain</code> is unspecified; clients should not rely on it.</p>
<p>Returns <code>ZX_ERR_CANCELED</code> if <code>FlushPackets</code> is called before all of those packets have
exited this element.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if the server does not support draining.</p>



#### Request {#PacketStreamSink.Drain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSinkDrainRequest'>PacketStreamSinkDrainRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamSink.Drain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_Drain_Result'>PacketStreamSink_Drain_Result</a></code>
            </td>
        </tr>
</table>

### FlushPackets {#PacketStreamSink.FlushPackets}

<p>Flushes all packets currently pending without processing them.
This call resets any internal state for decoders, waits until all pending
packets are completed or canceled, and cancels any in-flight <code>Drain</code>
call with <code>ZX_ERR_CANCELED</code>.</p>
<p>Note: A packet may be partially processed (e.g. if it contains multiple
audio frames, or if the data does not align with encoded frame boundaries)
before it is canceled.</p>



#### Request {#PacketStreamSink.FlushPackets_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSinkFlushPacketsRequest'>PacketStreamSinkFlushPacketsRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamSink.FlushPackets_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_FlushPackets_Result'>PacketStreamSink_FlushPackets_Result</a></code>
            </td>
        </tr>
</table>

### GetPosition {#PacketStreamSink.GetPosition}

<p>Retrieves the current outgoing-edge position of the stream.</p>
<p>Only used for output streams, where the driver serves <code>PacketStreamSink</code>. For input
streams the client serves it; the driver doesn't call this method, and the client
replies <code>ZX_ERR_NOT_SUPPORTED</code>.</p>
<p>See <code>PacketStreamPosition</code> for the meaning of <code>frame_position</code>, <code>timestamp</code>, and
<code>frame_rate</code>.</p>
<p>Behavior when called before <code>PacketStreamControl.Start</code> or while stopped is
unspecified; clients should not rely on it.</p>
<p>Returns <code>ZX_ERR_NOT_SUPPORTED</code> if the server cannot report a position.</p>



#### Request {#PacketStreamSink.GetPosition_Request}

&lt;EMPTY&gt;


#### Response {#PacketStreamSink.GetPosition_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_GetPosition_Result'>PacketStreamSink_GetPosition_Result</a></code>
            </td>
        </tr>
</table>

### PutPacket {#PacketStreamSink.PutPacket}

<p>Submits a packet to be processed by the server.</p>
<p>The client may queue multiple packets by calling <code>PutPacket</code> repeatedly.
Packets are processed in the order they were submitted. This call
blocks until the payload is processed. When this call returns, the
buffer region is guaranteed to be available for reuse.</p>
<p>Returns <code>ZX_ERR_BAD_STATE</code> if the stream is not configured. Behavior when called
before <code>PacketStreamControl.Start</code> is currently unspecified and may return
<code>ZX_ERR_BAD_STATE</code>; clients should not rely on it.
Returns <code>ZX_ERR_CANCELED</code> if <code>FlushPackets</code> was called.
Returns <code>ZX_ERR_INVALID_ARGS</code> if the packet is invalid. This includes:</p>
<ul>
<li>The payload is missing.</li>
<li><code>inline_data</code> is used but <code>supported_buffer_types</code> does not include <code>INLINE</code>.</li>
<li><code>vmo_transfer</code> is used but <code>supported_buffer_types</code> does not include <code>CLIENT_OWNED</code> or
<code>DRIVER_OWNED</code>.</li>
<li><code>vmo_id</code> is unrecognized, or <code>vmo_offset</code> + <code>payload_size</code> exceeds the VMO size.</li>
</ul>
<p>Note: The server is not required to detect if a VMO region is currently in use by a
previous pending packet. Clients are responsible for managing buffer usage.</p>



#### Request {#PacketStreamSink.PutPacket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSinkPutPacketRequest'>PacketStreamSinkPutPacketRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PacketStreamSink.PutPacket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_PutPacket_Result'>PacketStreamSink_PutPacket_Result</a></code>
            </td>
        </tr>
</table>

## RingBuffer {#RingBuffer}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=132)*
<p>Ring buffers are used to convey audio between parties (usually in different processes), allowing
concurrent, asynchronous data access without requiring locks. This pattern works because both
parties share an understanding of which buffer areas are safe to access, and how those areas
change over time.</p>
<p>For in-depth description of the responsibilities for both <em>producers</em> and <em>consumers</em>,
before the ring buffer is started as well as while it is active, please see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/ring_buffer.md">Ring Buffer Behavior</a>.</p>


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

<p>Requests a shared buffer to be used for moving bulk audio data between client and driver.</p>
<p>The client requests <code>min_frames</code> as the size for part of the ring buffer it needs.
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
If the ring buffer is "outgoing" (conveys audio data from client to device), then the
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

<p>Sets which channels are active via a bitmask.</p>
<p>The total number of channels is the <code>number_of_channels</code> in <code>Format</code>, specifically in
<code>PcmFormat</code>, i.e. this bitmask has up to <code>number_of_channels</code> bits set (maximum 64).
The least significant bit corresponds to channel index 0. Channels not set (bits are 0) in
the bitmask are inactive. By default all channels are active. Hence creating a RingBuffer
turns on the hardware associated for all channels.</p>
<p>Inactive channels indicate to the driver that it may turn off hardware associated with the
inactive channels. A subsequent <code>SetActiveChannels</code> setting an inactive channel to active
may incur in a <code>turn_on_delay</code> to actually restart playback/capture of the channels.</p>
<p>Deactivating one, several, or all channels does not <code>Stop</code> the ring buffer, nor does it
change the ring buffer's behavior with regard to position. Once <code>Start</code> is called, a ring
buffer's position advances (and position notifications sent as needed) regardless of the
number of active channels, including if no channels are active. This means that the format
in the ring buffer is not changed.</p>
<p>If the driver does not support deactivating channels, it must return <code>ZX_ERR_NOT_SUPPORTED</code>.
If the mask is incorrect, i.e. enables channels outside the number of bits to use for a
given <code>number_of_channels</code>, then the driver must return <code>ZX_ERR_INVALID_ARGS</code>.</p>
<p>The <code>set_time</code> value (in the CLOCK_MONOTONIC timeline) indicates when configuring
the hardware to activate or deactivate channels is completed. <code>set_time</code> does not include
the potential <code>turn_on_delay</code>, the driver does not delay the reply waiting for the
hardware to actually turn on, the driver replies with a <code>set_time</code> indicating when the
hardware configuration was completed. If the requested channel configuration is already
active, the returned <code>set_time</code> can be before <code>SetActiveChannels</code> was called but must be
before the reply is sent. If called again with the same configuration, the reply must
include the same <code>set_time</code> value as was previously returned.</p>
<p>For input channels, it is not required that the driver zero-out inactive channels.</p>
<p>If <code>SetActiveChannels</code> is called for a second time before the first call has completed,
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

<p>Start the ring buffer.</p>
<p>The <code>start_time</code> value (in the CLOCK_MONOTONIC timeline) indicates when position began
moving, starting at the beginning of the ring buffer, i.e. the driver has started to read or
write from or to the ring buffer position 0, subject to the overall position and buffering
behavior described in 'Ring buffer behavior' below.</p>
<p>If <code>Start</code> is called before <code>GetVmo</code>, the channel must be closed with <code>ZX_ERR_BAD_STATE</code>.
If <code>Start</code> is called while this RingBuffer is already started, or if <code>Start</code> is called for
a second time before the first call has completed, then the channel must be closed with an
error <code>ZX_ERR_BAD_STATE</code> returned.
If <code>Start</code> is called before <code>SetActiveChannels</code>, then by default all channels are active.</p>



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

<p>Stop the ring buffer.</p>
<p>Once this call's response is received, no further position notifications will be sent until
<code>Start</code> is called again.</p>
<p>If <code>Stop</code> is called before <code>GetVmo</code>, the channel must be closed with <code>ZX_ERR_BAD_STATE</code>.</p>



#### Request {#RingBuffer.Stop_Request}

&lt;EMPTY&gt;


#### Response {#RingBuffer.Stop_Response}

&lt;EMPTY&gt;

### WatchClockRecoveryPositionInfo {#RingBuffer.WatchClockRecoveryPositionInfo}

<p>Gets the ring buffer current position via a hanging get.</p>
<p><code>WatchClockRecoveryPositionInfo</code> may only be called after <code>GetVmo</code> was called, where a
<code>clock_recovery_notifications_per_ring</code> was specified.</p>
<p>The driver must respond to a client's first <code>WatchClockRecoveryPositionInfo</code> call, but will
not respond to subsequent client calls until the position information has changed from what
was most recently provided to that client.</p>
<p>The driver must not respond to a <code>WatchClockRecoveryPositionInfo</code> until after it has replied
to the <code>Start</code> command.</p>
<p>At the <code>start_time</code> returned by <code>Start</code>, position is always 0. From there, it
progresses at the rate specified by the rate, sample format (and clock domain,
if the device is not in the same clock domain as<code>CLOCK_MONOTONIC</code>).</p>
<p>If <code>clock_recovery_notifications_per_ring</code> is not zero, the driver will reply with its
estimated position to be used for clock recovery at most at
<code>clock_recovery_notifications_per_ring</code> frequency.</p>
<p>The <code>RingBufferPositionInfo</code> return values must include timestamps that are monotonically
increasing.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if there is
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

<p>Get information about delays via a hanging get.</p>
<p>The driver will immediately reply to the first <code>WatchDelayInfo</code> sent by the client.
The driver will not respond to subsequent client <code>WatchDelayInfo</code> calls until the delay info
changes from what was most recently reported.</p>
<p>If <code>WatchDelayInfo</code> is called for a second time before the first call has completed, the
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
*Defined in [fuchsia.hardware.audio/stream_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=113)*
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/streaming">Audio Driver Streaming Interface</a></p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<p><b>DEPRECATED </b></p>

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
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/streaming">Audio Driver Streaming Interface</a>.</p>
<h1>Deprecation</h1>
<p>Not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
with one Ring Buffer, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<p><b>DEPRECATED </b></p>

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
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=126)*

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
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=134)*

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

### Composite_CreatePacketStream_Response  {#Composite_CreatePacketStream_Response data-text="Composite_CreatePacketStream_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=287)*

&lt;EMPTY&gt;

### Composite_CreateRingBuffer_Response  {#Composite_CreateRingBuffer_Response data-text="Composite_CreateRingBuffer_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=214)*

&lt;EMPTY&gt;

### Composite_GetDaiFormats_Response  {#Composite_GetDaiFormats_Response data-text="Composite_GetDaiFormats_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=230)*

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

### Composite_GetPacketStreamFormats_Response  {#Composite_GetPacketStreamFormats_Response data-text="Composite_GetPacketStreamFormats_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=264)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Composite_GetPacketStreamFormats_Response.packet_stream_formats">
            <td><code>packet_stream_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats2'>SupportedFormats2</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Composite_GetProperties_Response  {#Composite_GetProperties_Response data-text="Composite_GetProperties_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=177)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Composite_GetProperties_Response.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#CompositeProperties'>CompositeProperties</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Composite_GetRingBufferFormats_Response  {#Composite_GetRingBufferFormats_Response data-text="Composite_GetRingBufferFormats_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=195)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Composite_GetRingBufferFormats_Response.ring_buffer_formats">
            <td><code>ring_buffer_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats2'>SupportedFormats2</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Composite_Reset_Response  {#Composite_Reset_Response data-text="Composite_Reset_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=174)*

&lt;EMPTY&gt;

### Composite_SetDaiFormat_Response  {#Composite_SetDaiFormat_Response data-text="Composite_SetDaiFormat_Response"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=245)*

&lt;EMPTY&gt;

### DaiFormat  {#DaiFormat data-text="DaiFormat"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=88)*
<p>DAI format. Frames are made up of <code>number_of_channels</code> samples which have <code>bits_per_sample</code> bits
of data within <code>bits_per_slot</code> arranged in <code>frame_format</code>. For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/dai">Digital Audio Interface</a>.</p>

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
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=69)*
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
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=116)*
<p>Formats supported by the DAI. Frames are made up of <code>number_of_channels</code> samples which have
<code>bits_per_sample</code> bits of data within <code>bits_per_slot</code> bits arranged in <code>frame_formats</code>.
All values listed in each vector are supported. When not all combinations supported by the driver
can be described with one <code>DaiSupportedFormats</code>, <code>GetDaiFormats</code> returns more than one
<code>DaiSupportedFormats</code> in the returned vector.
For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/dai">Digital Audio Interface</a>.</p>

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
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=91)*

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
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=99)*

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

### PacketStreamControl_AllocateVmos_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketStreamControl_AllocateVmos_Response data-text="PacketStreamControl_AllocateVmos_Response"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=166)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PacketStreamControl_AllocateVmos_Response.vmos">
            <td><code>vmos</code></td>
            <td>
                <code><a class='link' href='#VmoInfos'>VmoInfos</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PacketStreamControl_DeallocateVmos_Response  {#PacketStreamControl_DeallocateVmos_Response data-text="PacketStreamControl_DeallocateVmos_Response"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=175)*

&lt;EMPTY&gt;

### PacketStreamControl_GetProperties_Response  {#PacketStreamControl_GetProperties_Response data-text="PacketStreamControl_GetProperties_Response"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=150)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PacketStreamControl_GetProperties_Response.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#PacketStreamProperties'>PacketStreamProperties</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PacketStreamControl_RegisterVmos_Response  {#PacketStreamControl_RegisterVmos_Response data-text="PacketStreamControl_RegisterVmos_Response"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=189)*

&lt;EMPTY&gt;

### PacketStreamControl_SetPacketStreamSink_Response  {#PacketStreamControl_SetPacketStreamSink_Response data-text="PacketStreamControl_SetPacketStreamSink_Response"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=237)*

&lt;EMPTY&gt;

### PacketStreamControl_UnregisterVmos_Response  {#PacketStreamControl_UnregisterVmos_Response data-text="PacketStreamControl_UnregisterVmos_Response"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=196)*

&lt;EMPTY&gt;

### PcmFormat  {#PcmFormat data-text="PcmFormat"}
*Defined in [fuchsia.hardware.audio/pcm_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=113)*
<p>Format supporting PCM audio. Frames are made up of <code>number_of_channels</code> samples
which have <code>valid_bits_per_sample</code> bits of most-significant (left-justified) data within
<code>bytes_per_sample</code> bytes.</p>
<p>For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/streaming">Audio Driver Streaming Interface</a>.</p>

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
            <td><p>Bytes allocated to hold a sample, must be greater than or equal to the valid sample size in
<code>valid_bits_per_sample</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PcmFormat.valid_bits_per_sample">
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of valid bits in a sample, must be less than or equal to <code>bytes_per_sample &#42; 8</code>.
If less than <code>bytes_per_sample &#42; 8</code>, the valid bits (those containing audio)
are left justified, and any additional bits must be ignored by the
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=101)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RingBufferPositionInfo.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The driver's best estimate of the time (in the CLOCK_MONOTONIC timeline) at which the
playback/capture pointer reached the position indicated by <code>position</code>.</p>
<p><code>turn_on_delay</code> impact should not be incorporated into 'timestamp'.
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=198)*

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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=266)*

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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=279)*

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

*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=40)*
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

*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=14)*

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
        <tr id="DriverError.FATAL_ERROR">
<td><h3 id="DriverError.FATAL_ERROR" class="add-link hide-from-toc">FATAL_ERROR</h3></td>
            <td><code>6</code></td>
            <td><p>A fatal error has occurred in the driver. The connection is no longer
usable and the client should close it.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
</table>

### EncodingType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EncodingType data-text="EncodingType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/encoding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/encoding.fidl;l=17)*
<p>The type of encoding used for the stream.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EncodingType.AAC">
<td><h3 id="EncodingType.AAC" class="add-link hide-from-toc">AAC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="EncodingType.SBC">
<td><h3 id="EncodingType.SBC" class="add-link hide-from-toc">SBC</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="EncodingType.MP3">
<td><h3 id="EncodingType.MP3" class="add-link hide-from-toc">MP3</h3></td>
            <td><code>3</code></td>
            <td><p>MPEG-1/2 Audio Layer III.</p>
</td>
        </tr>
</table>

### GetVmoError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetVmoError data-text="GetVmoError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=115)*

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

*Defined in [fuchsia.hardware.audio/plug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/plug.fidl;l=21)*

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

*Defined in [fuchsia.hardware.audio/pcm_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=15)*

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

### SingularUniqueId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SingularUniqueId data-text="SingularUniqueId"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/unique_id.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/unique_id.fidl;l=17)*
<p>Identifies devices that are unique within the system.
A UniqueId for these devices consists of the enum value followed by (UNIQUE_ID_SIZE - 1) zeroes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SingularUniqueId.DSP">
<td><h3 id="SingularUniqueId.DSP" class="add-link hide-from-toc">DSP</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SingularUniqueId.BUILTIN_SPEAKER">
<td><h3 id="SingularUniqueId.BUILTIN_SPEAKER" class="add-link hide-from-toc">BUILTIN_SPEAKER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SingularUniqueId.BUILTIN_HEADPHONE_JACK">
<td><h3 id="SingularUniqueId.BUILTIN_HEADPHONE_JACK" class="add-link hide-from-toc">BUILTIN_HEADPHONE_JACK</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SingularUniqueId.BUILTIN_MICROPHONE">
<td><h3 id="SingularUniqueId.BUILTIN_MICROPHONE" class="add-link hide-from-toc">BUILTIN_MICROPHONE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="SingularUniqueId.BUILTIN_HEADSET_JACK">
<td><h3 id="SingularUniqueId.BUILTIN_HEADSET_JACK" class="add-link hide-from-toc">BUILTIN_HEADSET_JACK</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### AllocateVmosConfig  {#AllocateVmosConfig data-text="AllocateVmosConfig"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=64)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocateVmosConfig.min_vmo_size">
<td><h3 id="AllocateVmosConfig.min_vmo_size" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_vmo_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The minimum size required for each VMO, in bytes.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="AllocateVmosConfig.vmo_count">
<td><h3 id="AllocateVmosConfig.vmo_count" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of VMOs to allocate.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### ChannelAttributes  {#ChannelAttributes data-text="ChannelAttributes"}


*Defined in [fuchsia.hardware.audio/pcm_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=27)*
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


*Defined in [fuchsia.hardware.audio/pcm_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=48)*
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


*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=41)*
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


*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=9)*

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
                <code><a class='link' href='#UniqueId'>UniqueId</a></code>
            </td>
            <td><p>Unique identifier for the codec. If not included, there is no unique id for this Codec.
See <code>unique_id.fidl</code> for considerations about specific pre-defined values and ranges.</p>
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
                <code><a class='link' href='#UniqueId'>UniqueId</a></code>
            </td>
            <td><p>A unique identifier. If not included, there is no unique id for this Device.
See <code>unique_id.fidl</code> for considerations about specific pre-defined values and ranges.</p>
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
                <code><a class='link' href='#UniqueId'>UniqueId</a></code>
            </td>
            <td><p>A unique identifier for the DAI. If not included, there is no unique id for this DAI.
See <code>unique_id.fidl</code> for considerations about specific pre-defined values and ranges.</p>
<p>Optional.</p>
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
<p>"Internal" refers to the hardware between the DAI interconnect and the ring buffer (such as
an SoC audio subsystem), whereas "external" refers to hardware on the far side of any DAI
interconnect (such as hardware codecs).</p>
<p>For a given frame during playback, this is any delay after the driver copies it out of the
ring buffer, before it exits any interconnect.
For a given frame during recording, this is any delay after it enters the interconnect,
before the driver moves it into the ring buffer.</p>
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
<p>"External" refers to hardware on the far side of any DAI interconnect (such as hardware
codecs), whereas "internal" refers to hardware between the DAI interconnect and the ring
buffer (such as an SoC audio subsystem).</p>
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

### Encoding  {#Encoding data-text="Encoding"}


*Defined in [fuchsia.hardware.audio/encoding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/encoding.fidl;l=75)*
<p>Format specification for an encoded audio stream.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Encoding.decoded_channel_count">
<td><h3 id="Encoding.decoded_channel_count" class="add-link hide-from-toc">1</h3></td>
            <td><code>decoded_channel_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of channels for the stream, once it is decoded.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Encoding.decoded_frame_rate">
<td><h3 id="Encoding.decoded_frame_rate" class="add-link hide-from-toc">2</h3></td>
            <td><code>decoded_frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The frame rate for the stream, once it is decoded. This is a hint for decoders.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="Encoding.average_encoding_bitrate">
<td><h3 id="Encoding.average_encoding_bitrate" class="add-link hide-from-toc">3</h3></td>
            <td><code>average_encoding_bitrate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The average bitrate of the stream in bits per second.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Encoding.encoding_type">
<td><h3 id="Encoding.encoding_type" class="add-link hide-from-toc">4</h3></td>
            <td><code>encoding_type</code></td>
            <td>
                <code><a class='link' href='#EncodingType'>EncodingType</a></code>
            </td>
            <td><p>The encoding type for the stream.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### Format  {#Format data-text="Format"}


*Defined in [fuchsia.hardware.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/format.fidl;l=28)*
<p>Deprecated: Use <code>Format2</code> instead.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Format.pcm_format">
<td><h3 id="Format.pcm_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_format</code></td>
            <td>
                <code><a class='link' href='#PcmFormat'>PcmFormat</a></code>
            </td>
            <td></td>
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

### PacketStreamControlSetPacketStreamSinkRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketStreamControlSetPacketStreamSinkRequest data-text="PacketStreamControlSetPacketStreamSinkRequest"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=235)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControlSetPacketStreamSinkRequest.stream">
<td><h3 id="PacketStreamControlSetPacketStreamSinkRequest.stream" class="add-link hide-from-toc">1</h3></td>
            <td><code>stream</code></td>
            <td>
                <code>client_end:<a class='link' href='#PacketStreamSink'>PacketStreamSink</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControlStartRequest  {#PacketStreamControlStartRequest data-text="PacketStreamControlStartRequest"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=247)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamControlStopRequest  {#PacketStreamControlStopRequest data-text="PacketStreamControlStopRequest"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=269)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamControl_GetPacketStreamSink_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketStreamControl_GetPacketStreamSink_Response data-text="PacketStreamControl_GetPacketStreamSink_Response"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=214)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_GetPacketStreamSink_Response.stream">
<td><h3 id="PacketStreamControl_GetPacketStreamSink_Response.stream" class="add-link hide-from-toc">1</h3></td>
            <td><code>stream</code></td>
            <td>
                <code>client_end:<a class='link' href='#PacketStreamSink'>PacketStreamSink</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_Start_Response  {#PacketStreamControl_Start_Response data-text="PacketStreamControl_Start_Response"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=247)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamControl_Stop_Response  {#PacketStreamControl_Stop_Response data-text="PacketStreamControl_Stop_Response"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=269)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamPosition  {#PacketStreamPosition data-text="PacketStreamPosition"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=274)*
<p>The outgoing-edge position of a packet-stream, returned by <code>PacketStreamSink.GetPosition</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamPosition.frame_position">
<td><h3 id="PacketStreamPosition.frame_position" class="add-link hide-from-toc">1</h3></td>
            <td><code>frame_position</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The frame position at the PacketStream's outgoing edge, counted at <code>frame_rate</code>.
This reflects frames decoded and exiting this <code>PACKET_STREAM</code> element and makes no
assertion about downstream signalprocessing delays or when the audio is acoustically
emitted to a listener. This position never decreases.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PacketStreamPosition.timestamp">
<td><h3 id="PacketStreamPosition.timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The monotonic time at which the sample represented by <code>frame_position</code> was at the
outgoing edge of this PacketStream element.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PacketStreamPosition.frame_rate">
<td><h3 id="PacketStreamPosition.frame_rate" class="add-link hide-from-toc">3</h3></td>
            <td><code>frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The frame rate, in frames per second, at which <code>frame_position</code> is counted. This is
the decoded rate of the stream, which can differ from <code>Encoding.decoded_frame_rate</code>
since that field is only a hint.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### PacketStreamProperties  {#PacketStreamProperties data-text="PacketStreamProperties"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=23)*
<p>Properties of the packet-stream. These values don't change once the packet-stream is created.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamProperties.needs_cache_flush_or_invalidate">
<td><h3 id="PacketStreamProperties.needs_cache_flush_or_invalidate" class="add-link hide-from-toc">1</h3></td>
            <td><code>needs_cache_flush_or_invalidate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to true, indicates that the packet-stream runs in a different cache coherency
domain. Clients must ensure data writes are flushed to main memory (during output)
or invalidated before reading (during input).</p>
<p>When set to false, the server and client are in the same coherency domain.
Synchronization (e.g., fences) is still required to order reads and writes.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PacketStreamProperties.supported_buffer_types">
<td><h3 id="PacketStreamProperties.supported_buffer_types" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_buffer_types</code></td>
            <td>
                <code><a class='link' href='#BufferType'>BufferType</a></code>
            </td>
            <td><p>The buffer methods supported by this driver.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### PacketStreamSinkDrainRequest  {#PacketStreamSinkDrainRequest data-text="PacketStreamSinkDrainRequest"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=396)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamSinkFlushPacketsRequest  {#PacketStreamSinkFlushPacketsRequest data-text="PacketStreamSinkFlushPacketsRequest"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=355)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamSinkPutPacketRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketStreamSinkPutPacketRequest data-text="PacketStreamSinkPutPacketRequest"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=331)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamSinkPutPacketRequest.payload">
<td><h3 id="PacketStreamSinkPutPacketRequest.payload" class="add-link hide-from-toc">1</h3></td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataTransfer'>DataTransfer</a></code>
            </td>
            <td><p>Location of the payload for this packet.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### PacketStreamSink_Drain_Response  {#PacketStreamSink_Drain_Response data-text="PacketStreamSink_Drain_Response"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=396)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamSink_FlushPackets_Response  {#PacketStreamSink_FlushPackets_Response data-text="PacketStreamSink_FlushPackets_Response"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=355)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PacketStreamSink_PutPacket_Response  {#PacketStreamSink_PutPacket_Response data-text="PacketStreamSink_PutPacket_Response"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=339)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PcmSupportedFormats  {#PcmSupportedFormats data-text="PcmSupportedFormats"}


*Defined in [fuchsia.hardware.audio/pcm_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=70)*
<p>Format supporting PCM audio. Each frame consists of one or more
(number_of_channels) samples, stored contiguously. Within the <code>bytes_per_sample</code> allocated for
each sample, <code>valid_bits_per_sample</code> bits of data are stored in the most-significant
(left-justified) portion.</p>
<p>All values listed in each vector are supported. This implies a cross-product: any listed
item in one vector is supported in combination with any listed item in another vector.
When not all combinations supported by the driver can be described with one
<code>PcmSupportedFormats</code> table, <code>GetSupportedFormats</code> must return a vector with multiple
<code>SupportedFormats</code> entries.</p>
<p>For more detailed information see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/streaming">Audio Driver Streaming Interface</a>.</p>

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
            <td><p>Vector of possible <code>SampleFormat</code>s supported.
Values in this vector must be unique.</p>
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

### RegisterVmosConfig [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RegisterVmosConfig data-text="RegisterVmosConfig"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=77)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegisterVmosConfig.vmo_infos">
<td><h3 id="RegisterVmosConfig.vmo_infos" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo_infos</code></td>
            <td>
                <code><a class='link' href='#VmoInfos'>VmoInfos</a></code>
            </td>
            <td><p>The list of VMOs to register with the driver.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RingBufferProperties  {#RingBufferProperties data-text="RingBufferProperties"}


*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=55)*
<p>Properties of the ring buffer. These values don't change once the ring buffer is created.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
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
after writing, or (more commonly) by obeying the Producer/Consumer pattern described in
<a href="https://fuchsia.dev/fuchsia-src/development/audio/ring_buffer.md">Ring Buffer Behavior</a>.</p>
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
accept (during capture) frames, after a channel is activated by <code>SetActiveChannels</code>.</p>
<p>The driver estimates that after <code>SetActiveChannels(channel)-&gt;(set_time)</code> enables a channel,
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
            <td><p>Size (in bytes) of the temporary buffers or FIFOs used by the driver when consuming or
generating the ring buffer contents.</p>
<p>The <code>driver_transfer_bytes</code> field is covered extensively in
<a href="https://fuchsia.dev/fuchsia-src/development/audio/ring_buffer.md">Ring Buffer Behavior</a>.</p>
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
                <code><a class='link' href='#UniqueId'>UniqueId</a></code>
            </td>
            <td><p>A unique identifier. If not included, there is no unique id for this StreamConfig.
See <code>unique_id.fidl</code> for considerations about specific pre-defined values and ranges.</p>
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

### SupportedEncodings  {#SupportedEncodings data-text="SupportedEncodings"}


*Defined in [fuchsia.hardware.audio/encoding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/encoding.fidl;l=34)*
<p>Supported formats for encoded audio.</p>
<p>This table defines a valid set of configurations. All fields are independent, which
implies a cross-product: any listed <code>channel_set</code> is supported at any listed
<code>frame_rate</code> for any listed <code>encoded_type</code>.</p>
<p>If a device supports multiple encoders with <em>different</em> rate/channel constraints
(e.g. AAC supports 48kHz but SBC only supports 44.1kHz), the device must
report them as separate entries in the <code>SupportedFormats2</code> vector.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SupportedEncodings.decoded_channel_sets">
<td><h3 id="SupportedEncodings.decoded_channel_sets" class="add-link hide-from-toc">1</h3></td>
            <td><code>decoded_channel_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelSet'>ChannelSet</a>&gt;:64</code>
            </td>
            <td><p>Vector of possible <code>ChannelSets</code> supported.
A <code>ChannelSet</code> specifies a channel configuration (including a channel-count), plus a number
of optional attributes.</p>
<p>Each entry in this vector must describe a unique channel count. For example, this
vector cannot contain two different <code>ChannelSet</code> entries that both apply to a
2-channel configuration.
Values must be listed in ascending order of channel count.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="SupportedEncodings.decoded_frame_rates">
<td><h3 id="SupportedEncodings.decoded_frame_rates" class="add-link hide-from-toc">2</h3></td>
            <td><code>decoded_frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;:64</code>
            </td>
            <td><p>Vector of possible frame rates supported.
If present, must contain at least one value.
Values must be listed in ascending order.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SupportedEncodings.min_encoding_bitrate">
<td><h3 id="SupportedEncodings.min_encoding_bitrate" class="add-link hide-from-toc">3</h3></td>
            <td><code>min_encoding_bitrate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The minimum encoding bitrate of the stream in bits per second.
Cannot exceed 'max_encoding_bitrate', if both are present.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SupportedEncodings.max_encoding_bitrate">
<td><h3 id="SupportedEncodings.max_encoding_bitrate" class="add-link hide-from-toc">4</h3></td>
            <td><code>max_encoding_bitrate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum encoding bitrate of the stream in bits per second.
Cannot be less than 'min_encoding_bitrate', if both are present.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SupportedEncodings.encoding_types">
<td><h3 id="SupportedEncodings.encoding_types" class="add-link hide-from-toc">5</h3></td>
            <td><code>encoding_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EncodingType'>EncodingType</a>&gt;:64</code>
            </td>
            <td><p>The encoder types that support the configurations listed above.
Must contain at least one value. Values in this vector must be unique.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### SupportedFormats  {#SupportedFormats data-text="SupportedFormats"}


*Defined in [fuchsia.hardware.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/format.fidl;l=9)*
<p>Deprecated: Use <code>SupportedFormats2</code> instead.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SupportedFormats.pcm_supported_formats">
<td><h3 id="SupportedFormats.pcm_supported_formats" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_supported_formats</code></td>
            <td>
                <code><a class='link' href='#PcmSupportedFormats'>PcmSupportedFormats</a></code>
            </td>
            <td></td>
        </tr>
</table>

### VmoInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoInfo data-text="VmoInfo"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=87)*
<p>VMO information for registering VMOs. Used in <code>RegisterVmos</code> and <code>AllocateVmos</code> to pair
a VMO handle with a unique ID.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VmoInfo.id">
<td><h3 id="VmoInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
            <td><p>ID corresponding to the VMO.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="VmoInfo.vmo">
<td><h3 id="VmoInfo.vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Handle to the VMO.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### VmoTransfer [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoTransfer data-text="VmoTransfer"}


*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=128)*
<p>This describes a VMO section containing audio data.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VmoTransfer.vmo_id">
<td><h3 id="VmoTransfer.vmo_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo_id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
            <td><p>ID of a VMO that was previously registered or allocated.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="VmoTransfer.vmo_offset">
<td><h3 id="VmoTransfer.vmo_offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset into the VMO to start reading or writing.
This is relative to the start of that VMO.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="VmoTransfer.payload_size">
<td><h3 id="VmoTransfer.payload_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>payload_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to read/write from/to this VMO region.</p>
<p>Required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Codec_GetDaiFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Codec_GetDaiFormats_Result data-text="Codec_GetDaiFormats_Result"}
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=126)*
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
*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=134)*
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

### Composite_CreatePacketStream_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_CreatePacketStream_Result data-text="Composite_CreatePacketStream_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=287)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_CreatePacketStream_Result.response">
<td><h3 id="Composite_CreatePacketStream_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_CreatePacketStream_Response'>Composite_CreatePacketStream_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_CreatePacketStream_Result.err">
<td><h3 id="Composite_CreatePacketStream_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_CreatePacketStream_Result.framework_err">
<td><h3 id="Composite_CreatePacketStream_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_CreateRingBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_CreateRingBuffer_Result data-text="Composite_CreateRingBuffer_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=214)*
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
        <tr id="Composite_CreateRingBuffer_Result.framework_err">
<td><h3 id="Composite_CreateRingBuffer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_GetDaiFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_GetDaiFormats_Result data-text="Composite_GetDaiFormats_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=230)*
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
        <tr id="Composite_GetDaiFormats_Result.framework_err">
<td><h3 id="Composite_GetDaiFormats_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_GetPacketStreamFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_GetPacketStreamFormats_Result data-text="Composite_GetPacketStreamFormats_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=264)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_GetPacketStreamFormats_Result.response">
<td><h3 id="Composite_GetPacketStreamFormats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_GetPacketStreamFormats_Response'>Composite_GetPacketStreamFormats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_GetPacketStreamFormats_Result.err">
<td><h3 id="Composite_GetPacketStreamFormats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_GetPacketStreamFormats_Result.framework_err">
<td><h3 id="Composite_GetPacketStreamFormats_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_GetProperties_Result data-text="Composite_GetProperties_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=177)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Composite_GetProperties_Result.response">
<td><h3 id="Composite_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Composite_GetProperties_Response'>Composite_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Composite_GetProperties_Result.framework_err">
<td><h3 id="Composite_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_GetRingBufferFormats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_GetRingBufferFormats_Result data-text="Composite_GetRingBufferFormats_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=195)*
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
        <tr id="Composite_GetRingBufferFormats_Result.framework_err">
<td><h3 id="Composite_GetRingBufferFormats_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_Reset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_Reset_Result data-text="Composite_Reset_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=174)*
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
        <tr id="Composite_Reset_Result.framework_err">
<td><h3 id="Composite_Reset_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Composite_SetDaiFormat_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Composite_SetDaiFormat_Result data-text="Composite_SetDaiFormat_Result"}
*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=245)*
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
        <tr id="Composite_SetDaiFormat_Result.framework_err">
<td><h3 id="Composite_SetDaiFormat_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DaiFrameFormat [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DaiFrameFormat data-text="DaiFrameFormat"}
*Defined in [fuchsia.hardware.audio/dai_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai_format.fidl;l=30)*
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
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=91)*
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
*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=99)*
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

### DataTransfer [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataTransfer data-text="DataTransfer"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=115)*
<p>Data to be transferred. There are two supported ways data may be conveyed, corresponding to the
two members of the DataTransfer union:</p>
<ol>
<li>
<p>vmo_transfer: A region within a VMO previously known to the driver. This VMO must have been
established via <code>PacketStreamControl.RegisterVmos</code> (if client-allocated) or
<code>PacketStreamControl.AllocateVmos</code> (if driver-allocated). Future requests refer to this
buffer by the unique <code>vmo_id</code>. Because VMOs are reused across requests, the one-time
cost of pinning/mapping is amortized.</p>
</li>
<li>
<p>data: The payload is provided directly within the message. This mode is intended for
small transfers or control information, not high-throughput streaming.</p>
</li>
</ol>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataTransfer.vmo_transfer">
<td><h3 id="DataTransfer.vmo_transfer" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo_transfer</code></td>
            <td>
                <code><a class='link' href='#VmoTransfer'>VmoTransfer</a></code>
            </td>
            <td><p>Data is stored in a region of a registered VMO.
Requires <code>PacketStreamProperties.supported_buffer_types</code> to include <code>CLIENT_OWNED</code>
or <code>DRIVER_OWNED</code>.</p>
</td>
        </tr>
        <tr id="DataTransfer.inline_data">
<td><h3 id="DataTransfer.inline_data" class="add-link hide-from-toc">2</h3></td>
            <td><code>inline_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8192</code>
            </td>
            <td><p>Embedded data buffer.
Requires <code>PacketStreamProperties.supported_buffer_types</code> to include <code>INLINE</code>.</p>
</td>
        </tr>
</table>

### Format2 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Format2 data-text="Format2"}
*Defined in [fuchsia.hardware.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/format.fidl;l=35)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Format2.pcm_format">
<td><h3 id="Format2.pcm_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_format</code></td>
            <td>
                <code><a class='link' href='#PcmFormat'>PcmFormat</a></code>
            </td>
            <td><p>Format for linear PCM (uncompressed) samples.</p>
</td>
        </tr>
        <tr id="Format2.encoding">
<td><h3 id="Format2.encoding" class="add-link hide-from-toc">2</h3></td>
            <td><code>encoding</code></td>
            <td>
                <code><a class='link' href='#Encoding'>Encoding</a></code>
            </td>
            <td><p>Format for encoded audio.</p>
</td>
        </tr>
</table>

### PacketStreamControl_AllocateVmos_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketStreamControl_AllocateVmos_Result data-text="PacketStreamControl_AllocateVmos_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=166)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_AllocateVmos_Result.response">
<td><h3 id="PacketStreamControl_AllocateVmos_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_AllocateVmos_Response'>PacketStreamControl_AllocateVmos_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_AllocateVmos_Result.err">
<td><h3 id="PacketStreamControl_AllocateVmos_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_AllocateVmos_Result.framework_err">
<td><h3 id="PacketStreamControl_AllocateVmos_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_DeallocateVmos_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_DeallocateVmos_Result data-text="PacketStreamControl_DeallocateVmos_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=175)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_DeallocateVmos_Result.response">
<td><h3 id="PacketStreamControl_DeallocateVmos_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_DeallocateVmos_Response'>PacketStreamControl_DeallocateVmos_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_DeallocateVmos_Result.err">
<td><h3 id="PacketStreamControl_DeallocateVmos_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_DeallocateVmos_Result.framework_err">
<td><h3 id="PacketStreamControl_DeallocateVmos_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_GetPacketStreamSink_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketStreamControl_GetPacketStreamSink_Result data-text="PacketStreamControl_GetPacketStreamSink_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=214)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_GetPacketStreamSink_Result.response">
<td><h3 id="PacketStreamControl_GetPacketStreamSink_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_GetPacketStreamSink_Response'>PacketStreamControl_GetPacketStreamSink_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_GetPacketStreamSink_Result.err">
<td><h3 id="PacketStreamControl_GetPacketStreamSink_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_GetPacketStreamSink_Result.framework_err">
<td><h3 id="PacketStreamControl_GetPacketStreamSink_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_GetProperties_Result data-text="PacketStreamControl_GetProperties_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=150)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_GetProperties_Result.response">
<td><h3 id="PacketStreamControl_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_GetProperties_Response'>PacketStreamControl_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_GetProperties_Result.framework_err">
<td><h3 id="PacketStreamControl_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_RegisterVmos_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_RegisterVmos_Result data-text="PacketStreamControl_RegisterVmos_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=189)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_RegisterVmos_Result.response">
<td><h3 id="PacketStreamControl_RegisterVmos_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_RegisterVmos_Response'>PacketStreamControl_RegisterVmos_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_RegisterVmos_Result.err">
<td><h3 id="PacketStreamControl_RegisterVmos_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_RegisterVmos_Result.framework_err">
<td><h3 id="PacketStreamControl_RegisterVmos_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_SetPacketStreamSink_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_SetPacketStreamSink_Result data-text="PacketStreamControl_SetPacketStreamSink_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=237)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_SetPacketStreamSink_Result.response">
<td><h3 id="PacketStreamControl_SetPacketStreamSink_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_SetPacketStreamSink_Response'>PacketStreamControl_SetPacketStreamSink_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_SetPacketStreamSink_Result.err">
<td><h3 id="PacketStreamControl_SetPacketStreamSink_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_SetPacketStreamSink_Result.framework_err">
<td><h3 id="PacketStreamControl_SetPacketStreamSink_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_Start_Result data-text="PacketStreamControl_Start_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=247)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_Start_Result.response">
<td><h3 id="PacketStreamControl_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_Start_Response'>PacketStreamControl_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_Start_Result.err">
<td><h3 id="PacketStreamControl_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_Start_Result.framework_err">
<td><h3 id="PacketStreamControl_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_Stop_Result data-text="PacketStreamControl_Stop_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=269)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_Stop_Result.response">
<td><h3 id="PacketStreamControl_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_Stop_Response'>PacketStreamControl_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_Stop_Result.err">
<td><h3 id="PacketStreamControl_Stop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_Stop_Result.framework_err">
<td><h3 id="PacketStreamControl_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamControl_UnregisterVmos_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamControl_UnregisterVmos_Result data-text="PacketStreamControl_UnregisterVmos_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamControl_UnregisterVmos_Result.response">
<td><h3 id="PacketStreamControl_UnregisterVmos_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamControl_UnregisterVmos_Response'>PacketStreamControl_UnregisterVmos_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_UnregisterVmos_Result.err">
<td><h3 id="PacketStreamControl_UnregisterVmos_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamControl_UnregisterVmos_Result.framework_err">
<td><h3 id="PacketStreamControl_UnregisterVmos_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamSink_Drain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamSink_Drain_Result data-text="PacketStreamSink_Drain_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=396)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamSink_Drain_Result.response">
<td><h3 id="PacketStreamSink_Drain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_Drain_Response'>PacketStreamSink_Drain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_Drain_Result.err">
<td><h3 id="PacketStreamSink_Drain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_Drain_Result.framework_err">
<td><h3 id="PacketStreamSink_Drain_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamSink_FlushPackets_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamSink_FlushPackets_Result data-text="PacketStreamSink_FlushPackets_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=355)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamSink_FlushPackets_Result.response">
<td><h3 id="PacketStreamSink_FlushPackets_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_FlushPackets_Response'>PacketStreamSink_FlushPackets_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_FlushPackets_Result.err">
<td><h3 id="PacketStreamSink_FlushPackets_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_FlushPackets_Result.framework_err">
<td><h3 id="PacketStreamSink_FlushPackets_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamSink_GetPosition_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamSink_GetPosition_Result data-text="PacketStreamSink_GetPosition_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=372)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamSink_GetPosition_Result.response">
<td><h3 id="PacketStreamSink_GetPosition_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamPosition'>PacketStreamPosition</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_GetPosition_Result.err">
<td><h3 id="PacketStreamSink_GetPosition_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_GetPosition_Result.framework_err">
<td><h3 id="PacketStreamSink_GetPosition_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PacketStreamSink_PutPacket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketStreamSink_PutPacket_Result data-text="PacketStreamSink_PutPacket_Result"}
*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=339)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStreamSink_PutPacket_Result.response">
<td><h3 id="PacketStreamSink_PutPacket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PacketStreamSink_PutPacket_Response'>PacketStreamSink_PutPacket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_PutPacket_Result.err">
<td><h3 id="PacketStreamSink_PutPacket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStreamSink_PutPacket_Result.framework_err">
<td><h3 id="PacketStreamSink_PutPacket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_GetVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RingBuffer_GetVmo_Result data-text="RingBuffer_GetVmo_Result"}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=198)*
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=266)*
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
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/ring_buffer.fidl;l=279)*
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

### SupportedFormats2 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SupportedFormats2 data-text="SupportedFormats2"}
*Defined in [fuchsia.hardware.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/format.fidl;l=17)*
<p>All the possible formats supported by this device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SupportedFormats2.pcm_supported_formats">
<td><h3 id="SupportedFormats2.pcm_supported_formats" class="add-link hide-from-toc">1</h3></td>
            <td><code>pcm_supported_formats</code></td>
            <td>
                <code><a class='link' href='#PcmSupportedFormats'>PcmSupportedFormats</a></code>
            </td>
            <td><p>Supported formats for linear PCM (uncompressed) samples, with attributes.</p>
</td>
        </tr>
        <tr id="SupportedFormats2.supported_encodings">
<td><h3 id="SupportedFormats2.supported_encodings" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_encodings</code></td>
            <td>
                <code><a class='link' href='#SupportedEncodings'>SupportedEncodings</a></code>
            </td>
            <td><p>Supported formats for non-LPCM encoded audio (e.g. AAC, MP3).</p>
</td>
        </tr>
</table>


## **BITS**

### BufferType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferType data-text="BufferType"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.audio/packet_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=50)*
<p>Types of buffer ownership/transfer supported by the stream.
Multiple values can be supported by the driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BufferType.CLIENT_OWNED">
<td><h3 id="BufferType.CLIENT_OWNED" class="add-link hide-from-toc">CLIENT_OWNED</h3></td>
            <td>1</td>
            <td><p>The client allocates the VMO and registers it with the driver.</p>
</td>
        </tr>
        <tr id="BufferType.DRIVER_OWNED">
<td><h3 id="BufferType.DRIVER_OWNED" class="add-link hide-from-toc">DRIVER_OWNED</h3></td>
            <td>2</td>
            <td><p>The driver allocates the VMO and passes handles to the client.</p>
</td>
        </tr>
        <tr id="BufferType.INLINE">
<td><h3 id="BufferType.INLINE" class="add-link hide-from-toc">INLINE</h3></td>
            <td>4</td>
            <td><p>Data is sent inline within the FIDL message.
This can be used exclusively (standalone) without allocating or registering VMOs,
or mixed in-stream with packets of other buffer types.</p>
</td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=6">MAX_COUNT_CHANNELS_IN_RING_BUFFER</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_CHANNEL_SETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=8">MAX_COUNT_CHANNEL_SETS</a></td>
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
        <tr id="MAX_COUNT_ENCODED_CHANNEL_SETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/encoding.fidl;l=7">MAX_COUNT_ENCODED_CHANNEL_SETS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_ENCODED_SUPPORTED_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/encoding.fidl;l=10">MAX_COUNT_ENCODED_SUPPORTED_RATES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_ENCODED_TYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/encoding.fidl;l=13">MAX_COUNT_ENCODED_TYPES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=11">MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=7">MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=10">MAX_COUNT_SUPPORTED_RATES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_SAMPLE_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=9">MAX_COUNT_SUPPORTED_SAMPLE_FORMATS</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/pcm_format.fidl;l=12">MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE</a></td>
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
        <tr id="MAX_INLINE_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=15">MAX_INLINE_TRANSFER_SIZE</a></td>
                <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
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
        <tr id="VMO_VECTOR_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=19">VMO_VECTOR_MAX</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of VMOs that can be registered or allocated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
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
        <tr id="UniqueId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/unique_id.fidl;l=12">UniqueId</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#UNIQUE_ID_SIZE'>UNIQUE_ID_SIZE</a></code>]</td>
            <td><p>UniqueId arrays starting with 0x42, 0x54, ... (or <code>BT</code> in ASCII) are
reserved for drivers implementing Bluetooth technologies.
UniqueId arrays starting with 0x55, 0x53, 0x42, ... (or <code>USB</code> in ASCII) are
reserved for drivers implementing USB technologies.
Note that even though the above values map to readable ASCII characters, array
values can span the entire uint8 range (0-255).</p>
</td>
        </tr>
        <tr id="VmoId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=12">VmoId</a></td>
            <td>
                <code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VmoInfos">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/packet_stream.fidl;l=100">VmoInfos</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#VMO_VECTOR_MAX'>VMO_VECTOR_MAX</a></code>]</td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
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

*Defined in [fuchsia.hardware.audio/codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=153)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="codec">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/codec.fidl;l=154">codec</a></td>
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

*Defined in [fuchsia.hardware.audio/dai.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=123)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="dai">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/dai.fidl;l=124">dai</a></td>
            <td>
                <code>fuchsia.hardware.audio/Dai</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### DeviceService {#DeviceService data-text="DeviceService"}

*Defined in [fuchsia.hardware.audio/composite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=290)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/composite.fidl;l=291">device</a></td>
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

*Defined in [fuchsia.hardware.audio/stream_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=181)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="stream_config">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio/stream_config.fidl;l=182">stream_config</a></td>
            <td>
                <code>fuchsia.hardware.audio/StreamConfig</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
