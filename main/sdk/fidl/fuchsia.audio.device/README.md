<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.audio.device

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=109)*
<p>A <code>Control</code> instance is used to change the settings or state of an audio
device. It also creates the ring buffer used to pass audio data between
client and device. Each <code>Control</code> is associated with an initialized audio
device; conversely each device is associated with either zero or one
<code>Control</code> at any time.</p>


### CodecStart {#Control.CodecStart}

<p>Start the Codec hardware. If successful, this returns after the Codec was started and
<code>start_time</code> indicates the time when the hardware started. Note that the Codec's DaiFormat
must be set (by a successful <code>SetDaiFormat</code> call) before calling this method.</p>
<p>Should only be called for Codec devices.</p>



#### Request {#Control.CodecStart_Request}

&lt;EMPTY&gt;


#### Response {#Control.CodecStart_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Control_CodecStart_Result'>Control_CodecStart_Result</a></code>
            </td>
        </tr>
</table>

### CodecStop {#Control.CodecStop}

<p>Stop the Codec hardware. If successful, this returns after the Codec was stopped and
<code>stop_time</code> indicates the time when the hardware stopped. Note that the Codec's DaiFormat
must be set (by a successful <code>SetDaiFormat</code> call) before calling this method.</p>
<p>Should only be called for Codec devices.</p>



#### Request {#Control.CodecStop_Request}

&lt;EMPTY&gt;


#### Response {#Control.CodecStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Control_CodecStop_Result'>Control_CodecStop_Result</a></code>
            </td>
        </tr>
</table>

### CreateRingBuffer {#Control.CreateRingBuffer}

<p>Create the ring buffer used to pass audio to/from this device. If the device is
Composite, then the targeted RING_BUFFER ENDPOINT must be identified by <code>element_id</code>.</p>
<p>Should only be called for Composite and StreamConfig devices.</p>



#### Request {#Control.CreateRingBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControlCreateRingBufferRequest'>ControlCreateRingBufferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Control.CreateRingBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Control_CreateRingBuffer_Result'>Control_CreateRingBuffer_Result</a></code>
            </td>
        </tr>
</table>

### GetElements {#Control.GetElements}

<p>Returns a vector of supported processing elements.
Must return one or more processing elements, or <code>ZX_ERR_NOT_SUPPORTED</code>.
If <code>GetTopologies</code> returns one or more topologies, then <code>GetElements</code> must return one or
more elements.</p>



#### Request {#Control.GetElements_Request}

&lt;EMPTY&gt;


#### Response {#Control.GetElements_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Reader_GetElements_Result'>Reader_GetElements_Result</a></code>
            </td>
        </tr>
</table>

### GetTopologies {#Control.GetTopologies}

<p>Returns a vector of supported topologies.
Must return one or more topologies, or <code>ZX_ERR_NOT_SUPPORTED</code>.
If more than one topology is returned, then the client may choose any of the topologies from
the list with <code>SetTopology</code>.
If only one topology is returned, then the topology definition is informational only since
the one and only topology used can't be changed with <code>SetTopology</code>.
If <code>GetElements</code> returns one or more elements, then <code>GetTopologies</code> must return one or
more topologies.</p>



#### Request {#Control.GetTopologies_Request}

&lt;EMPTY&gt;


#### Response {#Control.GetTopologies_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Reader_GetTopologies_Result'>Reader_GetTopologies_Result</a></code>
            </td>
        </tr>
</table>

### Reset {#Control.Reset}

<p>Reset the hardware -- stopping the hardware, releasing any ring buffers, and clearing any
DaiFormats or RingBufferFormats that were set.</p>
<p>This method returns when the hardware reset is complete.
After calling this method, the device is still controlled, but any ring buffers must be
re-created and re-started.
For devices with DAI_INTERCONNECTs (such as Codecs and some Composites), <code>SetDaiFormat</code> and
<code>CodecStart</code> must be called again (in that order) to return the interconnect to the active
operational mode.
As applicable, <code>SetTopology</code> and <code>SetElementState</code> must also be called.</p>
<p>Should only be called for Codec and Composite devices.</p>



#### Request {#Control.Reset_Request}

&lt;EMPTY&gt;


#### Response {#Control.Reset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Control_Reset_Result'>Control_Reset_Result</a></code>
            </td>
        </tr>
</table>

### SetDaiFormat {#Control.SetDaiFormat}

<p>Set the wire format for the digital interconnect connected to this Codec endpoint.
This method returns information related to the format that was set, including delay values.
If the device is Composite, then the targeted DAI_INTERCONNECT ENDPOINT must be identified
by <code>element_id</code>.</p>
<p>Should only be called for Codec and Composite devices.</p>



#### Request {#Control.SetDaiFormat_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControlSetDaiFormatRequest'>ControlSetDaiFormatRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Control.SetDaiFormat_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Control_SetDaiFormat_Result'>Control_SetDaiFormat_Result</a></code>
            </td>
        </tr>
</table>

### SetElementState {#Control.SetElementState}

<p>Controls a processing element using a unique ElementId returned by <code>GetElements</code>.
Note that <code>SettableElementState</code> is a subset of <code>ElementState</code>, because some fields returned
from <code>WatchElementState</code> (e.g. <code>latency</code>) can only be observed (not set) by the client.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if the <code>processing_element_id</code> does not match an id returned
by <code>GetElements</code> or the type of <code>SettableTypeSpecificElementState</code> does not
match the <code>ElementType</code> of the processing element returned by
<code>GetElements</code> for this id.
The driver may return <code>ZX_ERR_INVALID_ARGS</code> if the <code>state</code> values are invalid, i.e. any
of the values violates rules specified in this protocol, e.g. trying to change an
<code>EQUALIZER</code> processing element's <code>EqualizerBandState</code> <code>frequency</code> when this processing
element did not advertise <code>CAN_CONTROL_FREQUENCY</code> in its <code>supported_controls</code>.</p>
<p><code>SetElementState</code> may be called before or after non-<code>SignalProcessing</code> protocol
calls. If called after non-<code>SignalProcessing</code> protocol calls then
<code>SetElementState</code> may or may not require renegotiation of the driver state as
reached with calls of the protocol composing <code>SignalProcessing</code>, e.g. <code>Dai</code>.
For instance, <code>SetElementState</code> changing an <code>AGL</code> processing element's parameters
may not require renegotiation of the <code>Dai</code> state because changing a gain parameter usually
does not change the set of supported audio formats.
By contrast, if <code>SetElementState</code> changes the parameters of a <code>CONNECTION_POINT</code>
element, the change may require renegotiation because it may invalidate the set of
supported formats returned in a previous <code>GetDaiFormats</code> <code>Dai</code> protocol call.</p>
<p>It is the driver's job to determine when renegotiation is required. If renegotiation is
required, then <code>SetElementState</code> must return <code>ZX_ERR_BAD_STATE</code> and the client must
close the protocol channel such that the protocol negotiations are started over.
The client then must make the <code>SetElementState</code> call that returned
<code>ZX_ERR_BAD_STATE</code> before any non-<code>SignalProcessing</code> protocol calls.</p>



#### Request {#Control.SetElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#ElementId'>ElementId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SettableElementState'>SettableElementState</a></code>
            </td>
        </tr>
</table>


#### Response {#Control.SetElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SignalProcessing_SetElementState_Result'>SignalProcessing_SetElementState_Result</a></code>
            </td>
        </tr>
</table>

### SetGain {#Control.SetGain}

<p>Change the device's overall gain state.</p>
<p>Should only be called for StreamConfig devices.</p>



#### Request {#Control.SetGain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControlSetGainRequest'>ControlSetGainRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Control.SetGain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Control_SetGain_Result'>Control_SetGain_Result</a></code>
            </td>
        </tr>
</table>

### SetTopology {#Control.SetTopology}

<p>Sets the topology to be used using an id to the vector returned by <code>GetTopologies</code>.
The current topology is communicated by <code>WatchTopology</code> responses. To change which topology
is active, a client uses <code>SetTopology</code>.
If the specified <code>topology_id</code> is not within the<code>topologies</code> returned by <code>GetTopologies</code>,
this call will return <code>ZX_ERR_INVALID_ARGS</code>.
If <code>GetTopologies</code> returns only one <code>Topology</code>, <code>SetTopology</code> is optional and has no effect.</p>
<p><code>SetTopology</code> may be called before or after non-<code>SignalProcessing</code> protocol calls.
If called after non-<code>SignalProcessing</code> protocol calls, then <code>SetTopology</code> may return
<code>ZX_ERR_BAD_STATE</code> to indicate that the operation can not proceed without renegotiation of
the driver state. See <code>SetElementState</code> for further discussion.</p>



#### Request {#Control.SetTopology_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>topology_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#TopologyId'>TopologyId</a></code>
            </td>
        </tr>
</table>


#### Response {#Control.SetTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#SignalProcessing_SetTopology_Result'>SignalProcessing_SetTopology_Result</a></code>
            </td>
        </tr>
</table>

### WatchElementState {#Control.WatchElementState}

<p>Get the processing element state via a hanging get.
For a given <code>processing_element_id</code>, the driver will reply to the first <code>WatchElementState</code>
sent by the client. The driver will not respond to subsequent client <code>WatchElementState</code>
calls for a given <code>processing_element_id</code> until any field of the <code>Element</code> table changes
from what was most recently reported for that <code>processing_element_id</code>.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchElementState</code> for this client
and processing_element_id.</p>



#### Request {#Control.WatchElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#Control.WatchElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#ElementState'>ElementState</a></code>
            </td>
        </tr>
</table>

### WatchTopology {#Control.WatchTopology}

<p>Get the current topology via a hanging get.
The driver will immediately reply to the first <code>WatchTopology</code> sent by each client. The
driver will not respond to subsequent <code>WatchTopology</code> calls from that client until the
signal-processing topology changes, which occurs as a result of a <code>SetTopology</code> call.
The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchTopology</code> for this client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Control.WatchTopology_Request}

&lt;EMPTY&gt;


#### Response {#Control.WatchTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Reader_WatchTopology_Result'>Reader_WatchTopology_Result</a></code>
            </td>
        </tr>
</table>

## ControlCreator {#ControlCreator}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=69)*
<p>A <code>ControlCreator</code> interface creates <code>Control</code> instances. Each <code>Control</code> binds
to a single device. A device can only be bound to one <code>Control</code> at any time.</p>


### Create {#ControlCreator.Create}

<p>Create a <code>Control</code> for the specified device.</p>



#### Request {#ControlCreator.Create_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControlCreatorCreateRequest'>ControlCreatorCreateRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ControlCreator.Create_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControlCreator_Create_Result'>ControlCreator_Create_Result</a></code>
            </td>
        </tr>
</table>

## Observer {#Observer}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=250)*
<p><code>Observer</code> instances are used to learn the capabilities and state of an
audio device, and to stay informed as its state changes over time. Each
<code>Observer</code> is associated with an initialized audio device. An audio device
may be observed by multiple <code>Observer</code> instances.</p>


### GetElements {#Observer.GetElements}

<p>Returns a vector of supported processing elements.
Must return one or more processing elements, or <code>ZX_ERR_NOT_SUPPORTED</code>.
If <code>GetTopologies</code> returns one or more topologies, then <code>GetElements</code> must return one or
more elements.</p>



#### Request {#Observer.GetElements_Request}

&lt;EMPTY&gt;


#### Response {#Observer.GetElements_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Reader_GetElements_Result'>Reader_GetElements_Result</a></code>
            </td>
        </tr>
</table>

### GetReferenceClock {#Observer.GetReferenceClock}

<p>Retrieve the device's reference clock.</p>
<p>This clock will be in the domain specified in the device's <code>Info</code> table.</p>
<p>Should only be called for Composite or StreamConfig devices.</p>



#### Request {#Observer.GetReferenceClock_Request}

&lt;EMPTY&gt;


#### Response {#Observer.GetReferenceClock_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Observer_GetReferenceClock_Result'>Observer_GetReferenceClock_Result</a></code>
            </td>
        </tr>
</table>

### GetTopologies {#Observer.GetTopologies}

<p>Returns a vector of supported topologies.
Must return one or more topologies, or <code>ZX_ERR_NOT_SUPPORTED</code>.
If more than one topology is returned, then the client may choose any of the topologies from
the list with <code>SetTopology</code>.
If only one topology is returned, then the topology definition is informational only since
the one and only topology used can't be changed with <code>SetTopology</code>.
If <code>GetElements</code> returns one or more elements, then <code>GetTopologies</code> must return one or
more topologies.</p>



#### Request {#Observer.GetTopologies_Request}

&lt;EMPTY&gt;


#### Response {#Observer.GetTopologies_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Reader_GetTopologies_Result'>Reader_GetTopologies_Result</a></code>
            </td>
        </tr>
</table>

### WatchElementState {#Observer.WatchElementState}

<p>Get the processing element state via a hanging get.
For a given <code>processing_element_id</code>, the driver will reply to the first <code>WatchElementState</code>
sent by the client. The driver will not respond to subsequent client <code>WatchElementState</code>
calls for a given <code>processing_element_id</code> until any field of the <code>Element</code> table changes
from what was most recently reported for that <code>processing_element_id</code>.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchElementState</code> for this client
and processing_element_id.</p>



#### Request {#Observer.WatchElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#Observer.WatchElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#ElementState'>ElementState</a></code>
            </td>
        </tr>
</table>

### WatchGainState {#Observer.WatchGainState}

<p>Request notification of any change to the device's gain state.</p>
<p>Note: this only notifies of changes to controls described in the
device's<code>Info</code> table (<code>GainCapabilities</code> specifically). Use
<code>WatchElementState</code> for gain processing exposed as <code>SignalProcessing</code>
(<code>GetTopologies</code>, <code>GetElements</code>).</p>
<p>Should only be called for StreamConfig devices.</p>



#### Request {#Observer.WatchGainState_Request}

&lt;EMPTY&gt;


#### Response {#Observer.WatchGainState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Observer_WatchGainState_Result'>Observer_WatchGainState_Result</a></code>
            </td>
        </tr>
</table>

### WatchPlugState {#Observer.WatchPlugState}

<p>Request notification of any change to the device's plug state. When
called for the first time, it will return immediately.</p>
<p>Should only be called for Codec or StreamConfig devices.</p>



#### Request {#Observer.WatchPlugState_Request}

&lt;EMPTY&gt;


#### Response {#Observer.WatchPlugState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Observer_WatchPlugState_Result'>Observer_WatchPlugState_Result</a></code>
            </td>
        </tr>
</table>

### WatchTopology {#Observer.WatchTopology}

<p>Get the current topology via a hanging get.
The driver will immediately reply to the first <code>WatchTopology</code> sent by each client. The
driver will not respond to subsequent <code>WatchTopology</code> calls from that client until the
signal-processing topology changes, which occurs as a result of a <code>SetTopology</code> call.
The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchTopology</code> for this client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Observer.WatchTopology_Request}

&lt;EMPTY&gt;


#### Response {#Observer.WatchTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Reader_WatchTopology_Result'>Reader_WatchTopology_Result</a></code>
            </td>
        </tr>
</table>

## Provider {#Provider}
*Defined in [fuchsia.audio.device/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/provider.fidl;l=10)*
<p>Use the <code>Provider</code> interface to manually add devices that do not use the devfs
mechanism. (Devices that use devfs are automatically added, upon detection.)</p>


### AddDevice {#Provider.AddDevice}




#### Request {#Provider.AddDevice_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProviderAddDeviceRequest'>ProviderAddDeviceRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Provider.AddDevice_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Provider_AddDevice_Result'>Provider_AddDevice_Result</a></code>
            </td>
        </tr>
</table>

## Registry {#Registry}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=183)*
<p><code>Registry</code> instances notify clients as devices arrive and depart, and they
create observers (see <code>Observer</code>) that notify of more detailed state changes.</p>


### CreateObserver {#Registry.CreateObserver}

<p>Request an <code>Observer</code> for the specified device.</p>



#### Request {#Registry.CreateObserver_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RegistryCreateObserverRequest'>RegistryCreateObserverRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Registry.CreateObserver_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Registry_CreateObserver_Result'>Registry_CreateObserver_Result</a></code>
            </td>
        </tr>
</table>

### WatchDeviceRemoved {#Registry.WatchDeviceRemoved}

<p>Register for notification when an (active, added) device is removed.
Because the method only notifies of one removal, upon completion it
should immediately be re-called, in case other removals have occurred.
Calls to this method will pend until the removal of a device that was
included in a previous <code>WatchDevicesAdded</code> response.</p>



#### Request {#Registry.WatchDeviceRemoved_Request}

&lt;EMPTY&gt;


#### Response {#Registry.WatchDeviceRemoved_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Registry_WatchDeviceRemoved_Result'>Registry_WatchDeviceRemoved_Result</a></code>
            </td>
        </tr>
</table>

### WatchDevicesAdded {#Registry.WatchDevicesAdded}

<p>Register for notification when one or more devices are added.
The <code>devices</code> vector will always contain at least one <code>Info</code> entry.</p>



#### Request {#Registry.WatchDevicesAdded_Request}

&lt;EMPTY&gt;


#### Response {#Registry.WatchDevicesAdded_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Registry_WatchDevicesAdded_Result'>Registry_WatchDevicesAdded_Result</a></code>
            </td>
        </tr>
</table>

## RingBuffer {#RingBuffer}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=348)*
<p>A <code>RingBuffer</code> instance controls data flow for the associated audio stream.</p>


### SetActiveChannels {#RingBuffer.SetActiveChannels}

<p>Request that specific individual channels be powered down/up, if the
device supports this. This is intended for idle power conservation.</p>
<p>Channels are specified by bitmask; the least significant bit corresponds
to channel 0. Each bit not set indicates that the channel can be
deactivated. <code>SetActiveChannels</code> does not change how a ring buffer
responds to <code>Start</code>/<code>Stop</code>, specifically with regards to position.</p>
<p>Devices are not required to obey <code>SetActiveChannels</code>. For example, they
are not required to zero-out an input stream's inactive channels, and
data written to inactive channels of an output stream's ring buffer may
still be played.</p>
<p>If not called, then by default all channels will be active.</p>



#### Request {#RingBuffer.SetActiveChannels_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBufferSetActiveChannelsRequest'>RingBufferSetActiveChannelsRequest</a></code>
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

<p>Start the ring buffer, beginning at the first frame of the ring buffer.</p>



#### Request {#RingBuffer.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBufferStartRequest'>RingBufferStartRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#RingBuffer.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_Start_Result'>RingBuffer_Start_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#RingBuffer.Stop}

<p>Stop the ring buffer.</p>



#### Request {#RingBuffer.Stop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBufferStopRequest'>RingBufferStopRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#RingBuffer.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_Stop_Result'>RingBuffer_Stop_Result</a></code>
            </td>
        </tr>
</table>

### WatchDelayInfo {#RingBuffer.WatchDelayInfo}

<p>Request delay information via a hanging get. The RingBuffer will respond
immediately to the first <code>WatchDelayInfo</code> call. Subsequent calls will
only be completed when the delay info has changed from previously
communicated values.</p>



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



## **ENUMS**

### ControlCodecStartError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlCodecStartError data-text="ControlCodecStartError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=294)*
<p>Errors returned by <code>Control/CodecStart</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlCodecStartError.DEVICE_ERROR">
<td><h3 id="ControlCodecStartError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="ControlCodecStartError.WRONG_DEVICE_TYPE">
<td><h3 id="ControlCodecStartError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ControlCodecStartError.ALREADY_PENDING">
<td><h3 id="ControlCodecStartError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>CodecStart</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="ControlCodecStartError.DAI_FORMAT_NOT_SET">
<td><h3 id="ControlCodecStartError.DAI_FORMAT_NOT_SET" class="add-link hide-from-toc">DAI_FORMAT_NOT_SET</h3></td>
            <td><code>4</code></td>
            <td><p><code>SetDaiFormat</code> was not called before making this call.</p>
</td>
        </tr>
        <tr id="ControlCodecStartError.ALREADY_STARTED">
<td><h3 id="ControlCodecStartError.ALREADY_STARTED" class="add-link hide-from-toc">ALREADY_STARTED</h3></td>
            <td><code>5</code></td>
            <td><p>The device was already started when this call was made.</p>
</td>
        </tr>
        <tr id="ControlCodecStartError.OTHER">
<td><h3 id="ControlCodecStartError.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>6</code></td>
            <td><p>The driver returned some other error. This call may be retried.</p>
</td>
        </tr>
</table>

### ControlCodecStopError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlCodecStopError data-text="ControlCodecStopError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=315)*
<p>Errors returned by <code>Control/CodecStop</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlCodecStopError.DEVICE_ERROR">
<td><h3 id="ControlCodecStopError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="ControlCodecStopError.WRONG_DEVICE_TYPE">
<td><h3 id="ControlCodecStopError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ControlCodecStopError.ALREADY_PENDING">
<td><h3 id="ControlCodecStopError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>CodecStop</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="ControlCodecStopError.DAI_FORMAT_NOT_SET">
<td><h3 id="ControlCodecStopError.DAI_FORMAT_NOT_SET" class="add-link hide-from-toc">DAI_FORMAT_NOT_SET</h3></td>
            <td><code>4</code></td>
            <td><p><code>SetDaiFormat</code> was not called before making this call.</p>
</td>
        </tr>
        <tr id="ControlCodecStopError.ALREADY_STOPPED">
<td><h3 id="ControlCodecStopError.ALREADY_STOPPED" class="add-link hide-from-toc">ALREADY_STOPPED</h3></td>
            <td><code>5</code></td>
            <td><p>The device was already stopped when this call was made.</p>
</td>
        </tr>
        <tr id="ControlCodecStopError.OTHER">
<td><h3 id="ControlCodecStopError.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>6</code></td>
            <td><p>The driver returned some other error. This call may be retried.</p>
</td>
        </tr>
</table>

### ControlCreateRingBufferError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlCreateRingBufferError data-text="ControlCreateRingBufferError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=231)*
<p>Errors returned by <code>Control/CreateRingBuffer</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlCreateRingBufferError.DEVICE_ERROR">
<td><h3 id="ControlCreateRingBufferError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.WRONG_DEVICE_TYPE">
<td><h3 id="ControlCreateRingBufferError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.ALREADY_PENDING">
<td><h3 id="ControlCreateRingBufferError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>CreateRingBuffer</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.INVALID_ELEMENT_ID">
<td><h3 id="ControlCreateRingBufferError.INVALID_ELEMENT_ID" class="add-link hide-from-toc">INVALID_ELEMENT_ID</h3></td>
            <td><code>4</code></td>
            <td><p>The required <code>element_id</code> is missing or does not refer to a <code>RING_BUFFER</code> element.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.INVALID_OPTIONS">
<td><h3 id="ControlCreateRingBufferError.INVALID_OPTIONS" class="add-link hide-from-toc">INVALID_OPTIONS</h3></td>
            <td><code>5</code></td>
            <td><p>The required <code>options</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.INVALID_FORMAT">
<td><h3 id="ControlCreateRingBufferError.INVALID_FORMAT" class="add-link hide-from-toc">INVALID_FORMAT</h3></td>
            <td><code>6</code></td>
            <td><p>The required <code>options.format</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.INVALID_MIN_BYTES">
<td><h3 id="ControlCreateRingBufferError.INVALID_MIN_BYTES" class="add-link hide-from-toc">INVALID_MIN_BYTES</h3></td>
            <td><code>7</code></td>
            <td><p>The required <code>options.ring_buffer_min_bytes</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.INVALID_RING_BUFFER">
<td><h3 id="ControlCreateRingBufferError.INVALID_RING_BUFFER" class="add-link hide-from-toc">INVALID_RING_BUFFER</h3></td>
            <td><code>8</code></td>
            <td><p>The required <code>ring_buffer_server</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.ALREADY_ALLOCATED">
<td><h3 id="ControlCreateRingBufferError.ALREADY_ALLOCATED" class="add-link hide-from-toc">ALREADY_ALLOCATED</h3></td>
            <td><code>9</code></td>
            <td><p>An active <code>RingBuffer</code> instance already exists for this <code>Control</code>.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.FORMAT_MISMATCH">
<td><h3 id="ControlCreateRingBufferError.FORMAT_MISMATCH" class="add-link hide-from-toc">FORMAT_MISMATCH</h3></td>
            <td><code>10</code></td>
            <td><p>The device does not support the specified format.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.BAD_RING_BUFFER_OPTION">
<td><h3 id="ControlCreateRingBufferError.BAD_RING_BUFFER_OPTION" class="add-link hide-from-toc">BAD_RING_BUFFER_OPTION</h3></td>
            <td><code>11</code></td>
            <td><p>The device cannot create a ring buffer with the specified options.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferError.OTHER">
<td><h3 id="ControlCreateRingBufferError.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>12</code></td>
            <td><p>The driver returned some other error. This call may be retried.</p>
</td>
        </tr>
</table>

### ControlCreatorError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlCreatorError data-text="ControlCreatorError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=85)*
<p>Errors returned by <code>ControlCreator/Create</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlCreatorError.INVALID_TOKEN_ID">
<td><h3 id="ControlCreatorError.INVALID_TOKEN_ID" class="add-link hide-from-toc">INVALID_TOKEN_ID</h3></td>
            <td><code>1</code></td>
            <td><p>The required <code>token_id</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlCreatorError.INVALID_CONTROL">
<td><h3 id="ControlCreatorError.INVALID_CONTROL" class="add-link hide-from-toc">INVALID_CONTROL</h3></td>
            <td><code>2</code></td>
            <td><p>The required <code>control_server</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlCreatorError.DEVICE_NOT_FOUND">
<td><h3 id="ControlCreatorError.DEVICE_NOT_FOUND" class="add-link hide-from-toc">DEVICE_NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>No device with <code>token_id</code> was found. Either this token has never been
used, or the device with <code>token_id</code> has been removed.</p>
</td>
        </tr>
        <tr id="ControlCreatorError.DEVICE_ERROR">
<td><h3 id="ControlCreatorError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>4</code></td>
            <td><p>The device with <code>token_id</code> encountered an error and cannot be controlled.</p>
</td>
        </tr>
        <tr id="ControlCreatorError.ALREADY_ALLOCATED">
<td><h3 id="ControlCreatorError.ALREADY_ALLOCATED" class="add-link hide-from-toc">ALREADY_ALLOCATED</h3></td>
            <td><code>5</code></td>
            <td><p>A <code>Control</code> associated with <code>token_id</code> already exists. This device is
already being actively controlled.</p>
</td>
        </tr>
</table>

### ControlResetError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlResetError data-text="ControlResetError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=336)*
<p>Errors returned by <code>Control/Reset</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlResetError.DEVICE_ERROR">
<td><h3 id="ControlResetError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="ControlResetError.WRONG_DEVICE_TYPE">
<td><h3 id="ControlResetError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ControlResetError.ALREADY_PENDING">
<td><h3 id="ControlResetError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>Reset</code> call has not yet completed.</p>
</td>
        </tr>
</table>

### ControlSetDaiFormatError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlSetDaiFormatError data-text="ControlSetDaiFormatError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=270)*
<p>Errors returned by <code>Control/SetDaiFormat</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlSetDaiFormatError.DEVICE_ERROR">
<td><h3 id="ControlSetDaiFormatError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatError.WRONG_DEVICE_TYPE">
<td><h3 id="ControlSetDaiFormatError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatError.ALREADY_PENDING">
<td><h3 id="ControlSetDaiFormatError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>SetDaiFormat</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatError.INVALID_ELEMENT_ID">
<td><h3 id="ControlSetDaiFormatError.INVALID_ELEMENT_ID" class="add-link hide-from-toc">INVALID_ELEMENT_ID</h3></td>
            <td><code>4</code></td>
            <td><p>The required <code>element_id</code> is missing or does not refer to a <code>DAI_INTERCONNECT</code> element.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatError.INVALID_DAI_FORMAT">
<td><h3 id="ControlSetDaiFormatError.INVALID_DAI_FORMAT" class="add-link hide-from-toc">INVALID_DAI_FORMAT</h3></td>
            <td><code>5</code></td>
            <td><p>The required <code>dai_format</code> is missing or invalid.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatError.FORMAT_MISMATCH">
<td><h3 id="ControlSetDaiFormatError.FORMAT_MISMATCH" class="add-link hide-from-toc">FORMAT_MISMATCH</h3></td>
            <td><code>6</code></td>
            <td><p>The device does not support the specified dai_format.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatError.OTHER">
<td><h3 id="ControlSetDaiFormatError.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>7</code></td>
            <td><p>The driver returned some other error. This call may be retried.</p>
</td>
        </tr>
</table>

### ControlSetGainError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ControlSetGainError data-text="ControlSetGainError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=207)*
<p>Errors returned by <code>Control/SetGain</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ControlSetGainError.DEVICE_ERROR">
<td><h3 id="ControlSetGainError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="ControlSetGainError.WRONG_DEVICE_TYPE">
<td><h3 id="ControlSetGainError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ControlSetGainError.INVALID_GAIN_STATE">
<td><h3 id="ControlSetGainError.INVALID_GAIN_STATE" class="add-link hide-from-toc">INVALID_GAIN_STATE</h3></td>
            <td><code>3</code></td>
            <td><p>The required <code>target_state</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlSetGainError.INVALID_GAIN_DB">
<td><h3 id="ControlSetGainError.INVALID_GAIN_DB" class="add-link hide-from-toc">INVALID_GAIN_DB</h3></td>
            <td><code>4</code></td>
            <td><p>The required <code>target_state.gain_db</code> is missing.</p>
</td>
        </tr>
        <tr id="ControlSetGainError.GAIN_OUT_OF_RANGE">
<td><h3 id="ControlSetGainError.GAIN_OUT_OF_RANGE" class="add-link hide-from-toc">GAIN_OUT_OF_RANGE</h3></td>
            <td><code>5</code></td>
            <td><p>The specified gain is outside the device's allowed range.</p>
</td>
        </tr>
        <tr id="ControlSetGainError.MUTE_UNAVAILABLE">
<td><h3 id="ControlSetGainError.MUTE_UNAVAILABLE" class="add-link hide-from-toc">MUTE_UNAVAILABLE</h3></td>
            <td><code>6</code></td>
            <td><p>MUTE is requested, but the device has no MUTE control.</p>
</td>
        </tr>
        <tr id="ControlSetGainError.AGC_UNAVAILABLE">
<td><h3 id="ControlSetGainError.AGC_UNAVAILABLE" class="add-link hide-from-toc">AGC_UNAVAILABLE</h3></td>
            <td><code>7</code></td>
            <td><p>Enabling AGC is requested, but the device has no AGC.</p>
</td>
        </tr>
</table>

### DeviceType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceType data-text="DeviceType"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=75)*
<p>The protocol used by the driver, and (if StreamConfig) its directionality.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceType.CODEC">
<td><h3 id="DeviceType.CODEC" class="add-link hide-from-toc">CODEC</h3></td>
            <td><code>1</code></td>
            <td><p>The device uses the <code>fuchsia.hardware.audio/Codec</code> protocol.</p>
</td>
        </tr>
        <tr id="DeviceType.COMPOSITE">
<td><h3 id="DeviceType.COMPOSITE" class="add-link hide-from-toc">COMPOSITE</h3></td>
            <td><code>2</code></td>
            <td><p>The device uses the <code>fuchsia.hardware.audio/Composite</code> protocol.</p>
</td>
        </tr>
        <tr id="DeviceType.DAI">
<td><h3 id="DeviceType.DAI" class="add-link hide-from-toc">DAI</h3></td>
            <td><code>3</code></td>
            <td><p>The device uses the <code>fuchsia.hardware.audio/Dai</code> protocol.</p>
</td>
        </tr>
        <tr id="DeviceType.INPUT">
<td><h3 id="DeviceType.INPUT" class="add-link hide-from-toc">INPUT</h3></td>
            <td><code>4</code></td>
            <td><p>The device uses <code>fuchsia.hardware.audio/StreamConfig</code> and is a source of audio streams.</p>
</td>
        </tr>
        <tr id="DeviceType.OUTPUT">
<td><h3 id="DeviceType.OUTPUT" class="add-link hide-from-toc">OUTPUT</h3></td>
            <td><code>5</code></td>
            <td><p>Device uses <code>fuchsia.hardware.audio/StreamConfig</code> and is a destination for audio streams.</p>
</td>
        </tr>
</table>

### ObserverGetReferenceClockError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ObserverGetReferenceClockError data-text="ObserverGetReferenceClockError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=322)*
<p>Errors returned by <code>Observer/GetReferenceClock</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ObserverGetReferenceClockError.DEVICE_ERROR">
<td><h3 id="ObserverGetReferenceClockError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be observed.</p>
</td>
        </tr>
        <tr id="ObserverGetReferenceClockError.WRONG_DEVICE_TYPE">
<td><h3 id="ObserverGetReferenceClockError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ObserverGetReferenceClockError.DEVICE_CLOCK_UNAVAILABLE">
<td><h3 id="ObserverGetReferenceClockError.DEVICE_CLOCK_UNAVAILABLE" class="add-link hide-from-toc">DEVICE_CLOCK_UNAVAILABLE</h3></td>
            <td><code>3</code></td>
            <td><p>The device's reference clock could not be returned.</p>
</td>
        </tr>
</table>

### ObserverWatchGainStateError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ObserverWatchGainStateError data-text="ObserverWatchGainStateError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=298)*
<p>Errors returned by <code>Observer/WatchGainState</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ObserverWatchGainStateError.DEVICE_ERROR">
<td><h3 id="ObserverWatchGainStateError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be observed.</p>
</td>
        </tr>
        <tr id="ObserverWatchGainStateError.WRONG_DEVICE_TYPE">
<td><h3 id="ObserverWatchGainStateError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ObserverWatchGainStateError.ALREADY_PENDING">
<td><h3 id="ObserverWatchGainStateError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>WatchGainState</code> call has not yet completed.</p>
</td>
        </tr>
</table>

### ObserverWatchPlugStateError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ObserverWatchPlugStateError data-text="ObserverWatchPlugStateError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=310)*
<p>Errors returned by <code>Observer/WatchPlugState</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ObserverWatchPlugStateError.DEVICE_ERROR">
<td><h3 id="ObserverWatchPlugStateError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be observed.</p>
</td>
        </tr>
        <tr id="ObserverWatchPlugStateError.WRONG_DEVICE_TYPE">
<td><h3 id="ObserverWatchPlugStateError.WRONG_DEVICE_TYPE" class="add-link hide-from-toc">WRONG_DEVICE_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>This device type does not support the method that was called.</p>
</td>
        </tr>
        <tr id="ObserverWatchPlugStateError.ALREADY_PENDING">
<td><h3 id="ObserverWatchPlugStateError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>3</code></td>
            <td><p>The previous <code>WatchPlugState</code> call has not yet completed.</p>
</td>
        </tr>
</table>

### PlugDetectCapabilities [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PlugDetectCapabilities data-text="PlugDetectCapabilities"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=163)*
<p>The device's hot-plug capabilities.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PlugDetectCapabilities.HARDWIRED">
<td><h3 id="PlugDetectCapabilities.HARDWIRED" class="add-link hide-from-toc">HARDWIRED</h3></td>
            <td><code>0</code></td>
            <td><p>Device is always plugged in. Plug state cannot change.</p>
</td>
        </tr>
        <tr id="PlugDetectCapabilities.PLUGGABLE">
<td><h3 id="PlugDetectCapabilities.PLUGGABLE" class="add-link hide-from-toc">PLUGGABLE</h3></td>
            <td><code>1</code></td>
            <td><p>Device can be un/plugged and can asynchronously notify of changes.</p>
</td>
        </tr>
</table>

### PlugState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PlugState data-text="PlugState"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=172)*
<p>The current plugged-in state for the device.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PlugState.PLUGGED">
<td><h3 id="PlugState.PLUGGED" class="add-link hide-from-toc">PLUGGED</h3></td>
            <td><code>1</code></td>
            <td><p>Connected and available for audio streaming.</p>
</td>
        </tr>
        <tr id="PlugState.UNPLUGGED">
<td><h3 id="PlugState.UNPLUGGED" class="add-link hide-from-toc">UNPLUGGED</h3></td>
            <td><code>2</code></td>
            <td><p>Not connected; unavailable for audio streaming.</p>
</td>
        </tr>
</table>

### ProviderAddDeviceError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ProviderAddDeviceError data-text="ProviderAddDeviceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/provider.fidl;l=41)*
<p>Errors returned by the <code>Provider</code> protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ProviderAddDeviceError.INVALID_NAME">
<td><h3 id="ProviderAddDeviceError.INVALID_NAME" class="add-link hide-from-toc">INVALID_NAME</h3></td>
            <td><code>1</code></td>
            <td><p>The required <code>device_name</code> is incorrectly formed, empty or missing.</p>
</td>
        </tr>
        <tr id="ProviderAddDeviceError.INVALID_TYPE">
<td><h3 id="ProviderAddDeviceError.INVALID_TYPE" class="add-link hide-from-toc">INVALID_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>The required <code>device_type</code> is missing.</p>
</td>
        </tr>
        <tr id="ProviderAddDeviceError.INVALID_DRIVER_CLIENT">
<td><h3 id="ProviderAddDeviceError.INVALID_DRIVER_CLIENT" class="add-link hide-from-toc">INVALID_DRIVER_CLIENT</h3></td>
            <td><code>3</code></td>
            <td><p>The required <code>driver_client</code> is invalid or missing.</p>
</td>
        </tr>
        <tr id="ProviderAddDeviceError.WRONG_CLIENT_TYPE">
<td><h3 id="ProviderAddDeviceError.WRONG_CLIENT_TYPE" class="add-link hide-from-toc">WRONG_CLIENT_TYPE</h3></td>
            <td><code>4</code></td>
            <td><p>The protocol in <code>driver_client</code> is incompatible with <code>device_type</code> or is not supported yet.</p>
</td>
        </tr>
</table>

### RegistryCreateObserverError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegistryCreateObserverError data-text="RegistryCreateObserverError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=231)*
<p>Errors returned by <code>Registry/CreateObserver</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegistryCreateObserverError.INVALID_TOKEN_ID">
<td><h3 id="RegistryCreateObserverError.INVALID_TOKEN_ID" class="add-link hide-from-toc">INVALID_TOKEN_ID</h3></td>
            <td><code>1</code></td>
            <td><p>The required <code>token_id</code> is missing.</p>
</td>
        </tr>
        <tr id="RegistryCreateObserverError.INVALID_OBSERVER">
<td><h3 id="RegistryCreateObserverError.INVALID_OBSERVER" class="add-link hide-from-toc">INVALID_OBSERVER</h3></td>
            <td><code>2</code></td>
            <td><p>The required <code>observer_server</code> is missing.</p>
</td>
        </tr>
        <tr id="RegistryCreateObserverError.DEVICE_NOT_FOUND">
<td><h3 id="RegistryCreateObserverError.DEVICE_NOT_FOUND" class="add-link hide-from-toc">DEVICE_NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>No device with <code>token_id</code> was found. Either this token has never been
used, or the device with <code>token_id</code> has been removed.</p>
</td>
        </tr>
        <tr id="RegistryCreateObserverError.DEVICE_ERROR">
<td><h3 id="RegistryCreateObserverError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>4</code></td>
            <td><p>The device with <code>token_id</code> has encountered an error and can no longer be observed.</p>
</td>
        </tr>
</table>

### RegistryWatchDeviceRemovedError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegistryWatchDeviceRemovedError data-text="RegistryWatchDeviceRemovedError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=225)*
<p>Errors returned by <code>Registry/WatchDeviceRemoved</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegistryWatchDeviceRemovedError.ALREADY_PENDING">
<td><h3 id="RegistryWatchDeviceRemovedError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>1</code></td>
            <td><p>The previous <code>WatchDeviceRemoved</code> call has not yet completed.</p>
</td>
        </tr>
</table>

### RegistryWatchDevicesAddedError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegistryWatchDevicesAddedError data-text="RegistryWatchDevicesAddedError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=219)*
<p>Errors returned by <code>Registry/WatchDevicesAdded</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegistryWatchDevicesAddedError.ALREADY_PENDING">
<td><h3 id="RegistryWatchDevicesAddedError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>1</code></td>
            <td><p>The previous <code>WatchDevicesAdded</code> call has not yet completed.</p>
</td>
        </tr>
</table>

### RingBufferSetActiveChannelsError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RingBufferSetActiveChannelsError data-text="RingBufferSetActiveChannelsError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=401)*
<p>Errors returned by <code>RingBuffer/SetActiveChannels</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RingBufferSetActiveChannelsError.DEVICE_ERROR">
<td><h3 id="RingBufferSetActiveChannelsError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="RingBufferSetActiveChannelsError.ALREADY_PENDING">
<td><h3 id="RingBufferSetActiveChannelsError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>2</code></td>
            <td><p>The previous <code>SetActiveChannels</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="RingBufferSetActiveChannelsError.METHOD_NOT_SUPPORTED">
<td><h3 id="RingBufferSetActiveChannelsError.METHOD_NOT_SUPPORTED" class="add-link hide-from-toc">METHOD_NOT_SUPPORTED</h3></td>
            <td><code>3</code></td>
            <td><p>The device does not support <code>SetActiveChannels</code>. Individual channels
cannot be deactivated (all channels are always active).</p>
</td>
        </tr>
        <tr id="RingBufferSetActiveChannelsError.INVALID_CHANNEL_BITMASK">
<td><h3 id="RingBufferSetActiveChannelsError.INVALID_CHANNEL_BITMASK" class="add-link hide-from-toc">INVALID_CHANNEL_BITMASK</h3></td>
            <td><code>4</code></td>
            <td><p>The required <code>channel_bitmask</code> is missing.</p>
</td>
        </tr>
        <tr id="RingBufferSetActiveChannelsError.CHANNEL_OUT_OF_RANGE">
<td><h3 id="RingBufferSetActiveChannelsError.CHANNEL_OUT_OF_RANGE" class="add-link hide-from-toc">CHANNEL_OUT_OF_RANGE</h3></td>
            <td><code>5</code></td>
            <td><p>The passed <code>channel_bitmask</code> specifies channels that are beyond the
range of channels currently configured for this ring buffer.</p>
</td>
        </tr>
</table>

### RingBufferStartError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RingBufferStartError data-text="RingBufferStartError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=421)*
<p>Errors returned by <code>RingBuffer/Start</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RingBufferStartError.DEVICE_ERROR">
<td><h3 id="RingBufferStartError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="RingBufferStartError.ALREADY_PENDING">
<td><h3 id="RingBufferStartError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>2</code></td>
            <td><p>The previous <code>Start</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="RingBufferStartError.ALREADY_STARTED">
<td><h3 id="RingBufferStartError.ALREADY_STARTED" class="add-link hide-from-toc">ALREADY_STARTED</h3></td>
            <td><code>3</code></td>
            <td><p><code>Start</code> was called on a ring buffer that is already started.</p>
</td>
        </tr>
</table>

### RingBufferStopError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RingBufferStopError data-text="RingBufferStopError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=433)*
<p>Errors returned by <code>RingBuffer/Stop</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RingBufferStopError.DEVICE_ERROR">
<td><h3 id="RingBufferStopError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be controlled.</p>
</td>
        </tr>
        <tr id="RingBufferStopError.ALREADY_PENDING">
<td><h3 id="RingBufferStopError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>2</code></td>
            <td><p>The previous <code>Stop</code> call has not yet completed.</p>
</td>
        </tr>
        <tr id="RingBufferStopError.ALREADY_STOPPED">
<td><h3 id="RingBufferStopError.ALREADY_STOPPED" class="add-link hide-from-toc">ALREADY_STOPPED</h3></td>
            <td><code>3</code></td>
            <td><p><code>Stop</code> was called on a ring buffer that is already stopped.</p>
</td>
        </tr>
</table>

### RingBufferWatchDelayInfoError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RingBufferWatchDelayInfoError data-text="RingBufferWatchDelayInfoError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=445)*
<p>Errors returned by <code>RingBuffer/WatchDelayInfo</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RingBufferWatchDelayInfoError.DEVICE_ERROR">
<td><h3 id="RingBufferWatchDelayInfoError.DEVICE_ERROR" class="add-link hide-from-toc">DEVICE_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>This device has encountered an error and can no longer be observed.</p>
</td>
        </tr>
        <tr id="RingBufferWatchDelayInfoError.ALREADY_PENDING">
<td><h3 id="RingBufferWatchDelayInfoError.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>2</code></td>
            <td><p>The previous <code>WatchDelayInfo</code> call has not yet completed.</p>
</td>
        </tr>
</table>


## **TABLES**

### ChannelAttributes  {#ChannelAttributes data-text="ChannelAttributes"}


*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=167)*
<p>The attributes (e.g. frequency range) of a single channel.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelAttributes.min_frequency">
<td><h3 id="ChannelAttributes.min_frequency" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum frequency that this channel guarantees to emit/capture, in Hz.
If absent, this channel extends to the bottom of the device range.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="ChannelAttributes.max_frequency">
<td><h3 id="ChannelAttributes.max_frequency" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frequency that this channel guarantees to emit/capture, in Hz.
If absent, this channel extends to the top of the device range.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### ChannelSet  {#ChannelSet data-text="ChannelSet"}


*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=154)*
<p>One possible channel configuration for the device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelSet.attributes">
<td><h3 id="ChannelSet.attributes" class="add-link hide-from-toc">1</h3></td>
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelAttributes'>ChannelAttributes</a>&gt;:64</code>
            </td>
            <td><p>Each item in this vector describes the attributes (e.g. frequency range)
of that channel. The length of this vector defines the number of
channels supported by this ChannelSet. Must contain at least one entry.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### ControlCreateRingBufferRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ControlCreateRingBufferRequest data-text="ControlCreateRingBufferRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=131)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlCreateRingBufferRequest.element_id">
<td><h3 id="ControlCreateRingBufferRequest.element_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td><p>The element ID for an <code>ENDPOINT</code> of type <code>RING_BUFFER</code>.</p>
<p>Required for Composite; ignored for StreamConfig.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferRequest.options">
<td><h3 id="ControlCreateRingBufferRequest.options" class="add-link hide-from-toc">2</h3></td>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RingBufferOptions'>RingBufferOptions</a></code>
            </td>
            <td><p>Additional requirements about the actual ring buffer being created.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ControlCreateRingBufferRequest.ring_buffer_server">
<td><h3 id="ControlCreateRingBufferRequest.ring_buffer_server" class="add-link hide-from-toc">3</h3></td>
            <td><code>ring_buffer_server</code></td>
            <td>
                <code>server_end:<a class='link' href='#RingBuffer'>RingBuffer</a></code>
            </td>
            <td><p>The server_end of the <code>RingBuffer</code> to be created.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### ControlCreatorCreateRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ControlCreatorCreateRequest data-text="ControlCreatorCreateRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=71)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlCreatorCreateRequest.token_id">
<td><h3 id="ControlCreatorCreateRequest.token_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_id</code></td>
            <td>
                <code><a class='link' href='#TokenId'>TokenId</a></code>
            </td>
            <td><p>The token id for the device to be controlled.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ControlCreatorCreateRequest.control_server">
<td><h3 id="ControlCreatorCreateRequest.control_server" class="add-link hide-from-toc">2</h3></td>
            <td><code>control_server</code></td>
            <td>
                <code>server_end:<a class='link' href='#Control'>Control</a></code>
            </td>
            <td><p>The server_end of the <code>Control</code> to be created.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### ControlCreator_Create_Response  {#ControlCreator_Create_Response data-text="ControlCreator_Create_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=81)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ControlSetDaiFormatRequest  {#ControlSetDaiFormatRequest data-text="ControlSetDaiFormatRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=162)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlSetDaiFormatRequest.element_id">
<td><h3 id="ControlSetDaiFormatRequest.element_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td><p>The element ID for an <code>ENDPOINT</code> of type <code>DAI_INTERCONNECT</code>.</p>
<p>Required for Composite; ignored for Codec.</p>
</td>
        </tr>
        <tr id="ControlSetDaiFormatRequest.dai_format">
<td><h3 id="ControlSetDaiFormatRequest.dai_format" class="add-link hide-from-toc">2</h3></td>
            <td><code>dai_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#DaiFormat'>DaiFormat</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ControlSetGainRequest  {#ControlSetGainRequest data-text="ControlSetGainRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=120)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlSetGainRequest.target_state">
<td><h3 id="ControlSetGainRequest.target_state" class="add-link hide-from-toc">1</h3></td>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
            <td><p>The gain state to be set.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### Control_CodecStart_Response  {#Control_CodecStart_Response data-text="Control_CodecStart_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=178)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_CodecStart_Response.start_time">
<td><h3 id="Control_CodecStart_Response.start_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Control_CodecStop_Response  {#Control_CodecStop_Response data-text="Control_CodecStop_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=187)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_CodecStop_Response.stop_time">
<td><h3 id="Control_CodecStop_Response.stop_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>stop_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Control_CreateRingBuffer_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Control_CreateRingBuffer_Response data-text="Control_CreateRingBuffer_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=146)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_CreateRingBuffer_Response.properties">
<td><h3 id="Control_CreateRingBuffer_Response.properties" class="add-link hide-from-toc">1</h3></td>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#RingBufferProperties'>RingBufferProperties</a></code>
            </td>
            <td><p>Properties about the ring buffer and active audio stream as created.</p>
</td>
        </tr>
        <tr id="Control_CreateRingBuffer_Response.ring_buffer">
<td><h3 id="Control_CreateRingBuffer_Response.ring_buffer" class="add-link hide-from-toc">2</h3></td>
            <td><code>ring_buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.audio/'>fuchsia.audio</a>/<a class='link' href='../fuchsia.audio/#RingBuffer'>RingBuffer</a></code>
            </td>
            <td><p>An object that represents the audio stream and ring memory itself.
Note: ring-buffer VMO memory ranges must be cache-invalidated before
each read, and cache-flushed after each write.</p>
</td>
        </tr>
</table>

### Control_Reset_Response  {#Control_Reset_Response data-text="Control_Reset_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=203)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Control_SetDaiFormat_Response  {#Control_SetDaiFormat_Response data-text="Control_SetDaiFormat_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=169)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_SetDaiFormat_Response.state">
<td><h3 id="Control_SetDaiFormat_Response.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#CodecFormatInfo'>CodecFormatInfo</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Control_SetGain_Response  {#Control_SetGain_Response data-text="Control_SetGain_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=125)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### DelayInfo  {#DelayInfo data-text="DelayInfo"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=51)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DelayInfo.internal_delay">
<td><h3 id="DelayInfo.internal_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>internal_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate of the delay internal to the hardware it abstracts for
the chosen format. This duration must be non-negative.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DelayInfo.external_delay">
<td><h3 id="DelayInfo.external_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of pipeline delay beyond the interconnect (subsequent to the
DMA &quot;read&quot; position for output devices, or prior to the DMA &quot;write&quot;
position for input devices). If present, this duration must be non-negative.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### ElementDaiFormatSet  {#ElementDaiFormatSet data-text="ElementDaiFormatSet"}


*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=138)*
<p>This table represents the possible Dai formats that this endpoint can support.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementDaiFormatSet.element_id">
<td><h3 id="ElementDaiFormatSet.element_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td><p>The ID of the element being described. This must match an ENDPOINT (DAI_INTERCONNECT)
entry in the list of elements contained in the device's <code>Info</code> table. If describing the
supported DAI formats for a Codec or Dai device, this value should be
<code>DEFAULT_DAI_INTERCONNECT_ELEMENT_ID</code> (1).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ElementDaiFormatSet.format_sets">
<td><h3 id="ElementDaiFormatSet.format_sets" class="add-link hide-from-toc">2</h3></td>
            <td><code>format_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#DaiSupportedFormats'>DaiSupportedFormats</a>&gt;:64</code>
            </td>
            <td><p>The dai_format_set entries that this element supports.</p>
<p>Required. Must contain at least one entry.</p>
</td>
        </tr>
</table>

### ElementRingBufferFormatSet  {#ElementRingBufferFormatSet data-text="ElementRingBufferFormatSet"}


*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=122)*
<p>This table represents the possible RingBuffer formats that this endpoint can support.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementRingBufferFormatSet.element_id">
<td><h3 id="ElementRingBufferFormatSet.element_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td><p>The ID of the element being described. This must match an ENDPOINT (RING_BUFFER) entry
in the list of elements contained in the device's <code>Info</code> table. If describing the
supported RingBuffer formats for a Dai or StreamConfig device, this value should be
<code>DEFAULT_RING_BUFFER_ELEMENT_ID</code> (0).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ElementRingBufferFormatSet.format_sets">
<td><h3 id="ElementRingBufferFormatSet.format_sets" class="add-link hide-from-toc">2</h3></td>
            <td><code>format_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PcmFormatSet'>PcmFormatSet</a>&gt;:64</code>
            </td>
            <td><p>The ring_buffer_format_set entries that this element supports.</p>
<p>Required. Must contain at least one entry.</p>
</td>
        </tr>
</table>

### GainCapabilities  {#GainCapabilities data-text="GainCapabilities"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=134)*
<p>The device's overall gain capabilities.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainCapabilities.min_gain_db">
<td><h3 id="GainCapabilities.min_gain_db" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The device's minimum gain, in decibels.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="GainCapabilities.max_gain_db">
<td><h3 id="GainCapabilities.max_gain_db" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The device's maximum gain, in decibels.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="GainCapabilities.gain_step_db">
<td><h3 id="GainCapabilities.gain_step_db" class="add-link hide-from-toc">3</h3></td>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The precision of each gain-change step, in decibels.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="GainCapabilities.can_mute">
<td><h3 id="GainCapabilities.can_mute" class="add-link hide-from-toc">4</h3></td>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the device contains a distinct MUTE control. If false or
absent, it does not.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="GainCapabilities.can_agc">
<td><h3 id="GainCapabilities.can_agc" class="add-link hide-from-toc">5</h3></td>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Automatic Gain Control. If absent, this hardware does not support AGC.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### GainState  {#GainState data-text="GainState"}


*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=185)*
<p>The device's current state of gain.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainState.gain_db">
<td><h3 id="GainState.gain_db" class="add-link hide-from-toc">1</h3></td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Device-wide gain, in decibels.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="GainState.muted">
<td><h3 id="GainState.muted" class="add-link hide-from-toc">2</h3></td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Mute state for all channels. If absent, all channels are unmuted.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="GainState.agc_enabled">
<td><h3 id="GainState.agc_enabled" class="add-link hide-from-toc">3</h3></td>
            <td><code>agc_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Automatic Gain Control. If absent, disabled.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### Info  {#Info data-text="Info"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=20)*
<p>When a device is detected (or added via <code>Provider/AddDevice</code>), it is
queried for its properties and capabilities. Once this enumeration process
completes, it is announced to clients that are watching for device arrivals
via <code>Registry/WatchDevicesAdded</code>.</p>
<p>An <code>Info</code> table is returned for each audio device that has been added.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Info.token_id">
<td><h3 id="Info.token_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_id</code></td>
            <td>
                <code><a class='link' href='#TokenId'>TokenId</a></code>
            </td>
            <td><p>A device identifier that is guaranteed unique for this boot session, but
may change across reboots.</p>
<p>Required for all device types.</p>
</td>
        </tr>
        <tr id="Info.device_type">
<td><h3 id="Info.device_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_type</code></td>
            <td>
                <code><a class='link' href='#DeviceType'>DeviceType</a></code>
            </td>
            <td><p>The protocol used by the driver, and (if StreamConfig) its directionality.</p>
<p>Required for all device types.</p>
</td>
        </tr>
        <tr id="Info.device_name">
<td><h3 id="Info.device_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>device_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The device's high-level name, as received from devfs or the <code>Provider/AddDevice</code> caller.
This string must be non-empty.</p>
<p>Required for all device types.</p>
</td>
        </tr>
        <tr id="Info.manufacturer">
<td><h3 id="Info.manufacturer" class="add-link hide-from-toc">4</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The name of the device's manufacturer.
If present, this string must be non-empty.</p>
<p>Optional for all device types.</p>
</td>
        </tr>
        <tr id="Info.product">
<td><h3 id="Info.product" class="add-link hide-from-toc">5</h3></td>
            <td><code>product</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The device's high-level product name.
If present, this string must be non-empty.</p>
<p>Optional for all device types.</p>
</td>
        </tr>
        <tr id="Info.unique_instance_id">
<td><h3 id="Info.unique_instance_id" class="add-link hide-from-toc">6</h3></td>
            <td><code>unique_instance_id</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td><p>A 16-character ID provided by the driver that (if present) can be used
to differentiate instances of the same device. This value should not
change across system reboots.</p>
<p>Optional for all device types.</p>
</td>
        </tr>
        <tr id="Info.is_input">
<td><h3 id="Info.is_input" class="add-link hide-from-toc">7</h3></td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the device is a source (is_input TRUE) or destination (is_input FALSE) of audio.</p>
<p>Required for StreamConfig; optional for Codec; absent for Composite.</p>
</td>
        </tr>
        <tr id="Info.ring_buffer_format_sets">
<td><h3 id="Info.ring_buffer_format_sets" class="add-link hide-from-toc">8</h3></td>
            <td><code>ring_buffer_format_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ElementRingBufferFormatSet'>ElementRingBufferFormatSet</a>&gt;:64</code>
            </td>
            <td><p>The union of all formats the device can support, across all combinations of device
configuration settings.
If the device exposes one or more RingBuffer ENDPOINT elements, this field must be present
and its vector must contain exactly one entry for each relevant ENDPOINT element.
If the device exposes NO RingBuffer ENDPOINT elements, this field must be omitted (entirely
absent, rather than populated with an empty vector).
If present, must contain at least one element.</p>
<p>Required for StreamConfig; optional for Composite; absent for Codec.</p>
</td>
        </tr>
        <tr id="Info.dai_format_sets">
<td><h3 id="Info.dai_format_sets" class="add-link hide-from-toc">9</h3></td>
            <td><code>dai_format_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ElementDaiFormatSet'>ElementDaiFormatSet</a>&gt;:64</code>
            </td>
            <td><p>The union of all DAI formats the device can support, across all combinations
of device configuration settings.
If the device exposes one or more Dai ENDPOINT elements, this field must be present and its
vector must contain exactly one entry for each relevant ENDPOINT element.
If the device exposes NO Dai ENDPOINT elements, this field must be omitted (entirely absent,
rather than populated with an empty vector).
If present, must contain at least one element.</p>
<p>Required for Codec; optional for Composite; absent for StreamConfig.</p>
</td>
        </tr>
        <tr id="Info.gain_caps">
<td><h3 id="Info.gain_caps" class="add-link hide-from-toc">10</h3></td>
            <td><code>gain_caps</code></td>
            <td>
                <code><a class='link' href='#GainCapabilities'>GainCapabilities</a></code>
            </td>
            <td><p>The device's gain/mute capabilities.</p>
<p>Required for StreamConfig; absent for Codec and Composite.</p>
</td>
        </tr>
        <tr id="Info.plug_detect_caps">
<td><h3 id="Info.plug_detect_caps" class="add-link hide-from-toc">11</h3></td>
            <td><code>plug_detect_caps</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>The device's hot-plug capabilities.</p>
<p>Required for Codec and StreamConfig; absent for Composite.</p>
</td>
        </tr>
        <tr id="Info.clock_domain">
<td><h3 id="Info.clock_domain" class="add-link hide-from-toc">12</h3></td>
            <td><code>clock_domain</code></td>
            <td>
                <code><a class='link' href='#ClockDomain'>ClockDomain</a></code>
            </td>
            <td><p>An identifier for the clock domain in which the device's clock hardware
operates. Devices in the same clock domain remain perfectly
synchronized. They may drift relative to some other clock domain, but
all clocks in that domain will do so perfectly  <em>together</em>. Although
their clocks have the same rate, their positions may be offset by an
arbitrary, fixed amount.</p>
<p>There are two special values for clock domain:</p>
<ul>
<li>
<p><code>CLOCK_DOMAIN_MONOTONIC</code> means the hardware is driven by the system
montonic clock and will always be synchronized with that timeline.</p>
</li>
<li>
<p><code>CLOCK_DOMAIN_EXTERNAL</code> means the hardware is not synchronized with any
other known clocks (even any other clocks in <code>CLOCK_DOMAIN_EXTERNAL</code>).</p>
</li>
</ul>
<p>Required for Composite and StreamConfig; absent for Codec.</p>
</td>
        </tr>
        <tr id="Info.signal_processing_elements">
<td><h3 id="Info.signal_processing_elements" class="add-link hide-from-toc">13</h3></td>
            <td><code>signal_processing_elements</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Element'>Element</a>&gt;:64</code>
            </td>
            <td><p>The vector of supported signal-processing elements.
If present, must contain at least one element.</p>
<p>Required for Composite; optional for Codec and StreamConfig.</p>
</td>
        </tr>
        <tr id="Info.signal_processing_topologies">
<td><h3 id="Info.signal_processing_topologies" class="add-link hide-from-toc">14</h3></td>
            <td><code>signal_processing_topologies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#Topology'>Topology</a>&gt;:64</code>
            </td>
            <td><p>The vector of supported signal-processing topologies.
If present, must contain at least one element.</p>
<p>Required for Composite; optional for Codec and StreamConfig.</p>
</td>
        </tr>
</table>

### Observer_GetReferenceClock_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Observer_GetReferenceClock_Response data-text="Observer_GetReferenceClock_Response"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=291)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Observer_GetReferenceClock_Response.reference_clock">
<td><h3 id="Observer_GetReferenceClock_Response.reference_clock" class="add-link hide-from-toc">1</h3></td>
            <td><code>reference_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
            <td><p>The device's reference clock.</p>
</td>
        </tr>
</table>

### Observer_WatchGainState_Response  {#Observer_WatchGainState_Response data-text="Observer_WatchGainState_Response"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=269)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Observer_WatchGainState_Response.state">
<td><h3 id="Observer_WatchGainState_Response.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
            <td><p>The device's most recent gain state.</p>
</td>
        </tr>
</table>

### Observer_WatchPlugState_Response  {#Observer_WatchPlugState_Response data-text="Observer_WatchPlugState_Response"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=278)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Observer_WatchPlugState_Response.state">
<td><h3 id="Observer_WatchPlugState_Response.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
            <td><p>The device's current plug state.</p>
</td>
        </tr>
        <tr id="Observer_WatchPlugState_Response.plug_time">
<td><h3 id="Observer_WatchPlugState_Response.plug_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>plug_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The time (in CLOCK_MONOTONIC) of the most-recent change in plug state.</p>
</td>
        </tr>
</table>

### PcmFormatSet  {#PcmFormatSet data-text="PcmFormatSet"}


*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=101)*
<p>This table contains vectors representing three dimensions of device
configuration (channelization, sample format, frame rate). The device should
support all combinations of the items in these vectors.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PcmFormatSet.channel_sets">
<td><h3 id="PcmFormatSet.channel_sets" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelSet'>ChannelSet</a>&gt;:64</code>
            </td>
            <td><p>The number of channel sets that the device supports. This must contain
at least one <code>ChannelSet</code> entry.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PcmFormatSet.sample_types">
<td><h3 id="PcmFormatSet.sample_types" class="add-link hide-from-toc">2</h3></td>
            <td><code>sample_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.audio/'>fuchsia.audio</a>/<a class='link' href='../fuchsia.audio/#SampleType'>SampleType</a>&gt;:32</code>
            </td>
            <td><p>The number of sample formats that the device supports. This must
contain least one <code>AudioSampleFormat</code> entry.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="PcmFormatSet.frame_rates">
<td><h3 id="PcmFormatSet.frame_rates" class="add-link hide-from-toc">3</h3></td>
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;:64</code>
            </td>
            <td><p>The number of frame rates that the device supports. This must contain at
least one frame rate entry.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### ProviderAddDeviceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProviderAddDeviceRequest data-text="ProviderAddDeviceRequest"}


*Defined in [fuchsia.audio.device/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/provider.fidl;l=11)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderAddDeviceRequest.device_name">
<td><h3 id="ProviderAddDeviceRequest.device_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>device_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The device's high-level name. Must not be an empty string.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ProviderAddDeviceRequest.device_type">
<td><h3 id="ProviderAddDeviceRequest.device_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_type</code></td>
            <td>
                <code><a class='link' href='#DeviceType'>DeviceType</a></code>
            </td>
            <td><p>Indicates the protocol used by the device, as well as (if StreamConfig) whether
it is an input (a source of audio) or an output (a destination for audio).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ProviderAddDeviceRequest.driver_client">
<td><h3 id="ProviderAddDeviceRequest.driver_client" class="add-link hide-from-toc">3</h3></td>
            <td><code>driver_client</code></td>
            <td>
                <code><a class='link' href='#DriverClient'>DriverClient</a></code>
            </td>
            <td><p>The client_end of the protocol channel (Codec, Composite, Dai or StreamConfig)
that this service will use to configure/observe the device.
For now, <code>AddDevice</code> only accepts a <code>codec_client</code>, <code>composite_client</code> or
<code>stream_config_client</code> here.</p>
<p>Required.</p>
<h1>Deprecation</h1>
<p>Codec, Dai and StreamConfig are not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>
, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>
</td>
        </tr>
</table>

### Provider_AddDevice_Response  {#Provider_AddDevice_Response data-text="Provider_AddDevice_Response"}


*Defined in [fuchsia.audio.device/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/provider.fidl;l=37)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### RegistryCreateObserverRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RegistryCreateObserverRequest data-text="RegistryCreateObserverRequest"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=205)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegistryCreateObserverRequest.token_id">
<td><h3 id="RegistryCreateObserverRequest.token_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_id</code></td>
            <td>
                <code><a class='link' href='#TokenId'>TokenId</a></code>
            </td>
            <td><p>The token of the device to be observed.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RegistryCreateObserverRequest.observer_server">
<td><h3 id="RegistryCreateObserverRequest.observer_server" class="add-link hide-from-toc">2</h3></td>
            <td><code>observer_server</code></td>
            <td>
                <code>server_end:<a class='link' href='#Observer'>Observer</a></code>
            </td>
            <td><p>The server end of the <code>Observer</code> that will be created.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### Registry_CreateObserver_Response  {#Registry_CreateObserver_Response data-text="Registry_CreateObserver_Response"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=215)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Registry_WatchDeviceRemoved_Response  {#Registry_WatchDeviceRemoved_Response data-text="Registry_WatchDeviceRemoved_Response"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=199)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Registry_WatchDeviceRemoved_Response.token_id">
<td><h3 id="Registry_WatchDeviceRemoved_Response.token_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_id</code></td>
            <td>
                <code><a class='link' href='#TokenId'>TokenId</a></code>
            </td>
            <td><p>The token of the device least-recently removed.</p>
</td>
        </tr>
</table>

### Registry_WatchDevicesAdded_Response  {#Registry_WatchDevicesAdded_Response data-text="Registry_WatchDevicesAdded_Response"}


*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=186)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Registry_WatchDevicesAdded_Response.devices">
<td><h3 id="Registry_WatchDevicesAdded_Response.devices" class="add-link hide-from-toc">1</h3></td>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Info'>Info</a>&gt;:256</code>
            </td>
            <td><p>Devices added since <code>WatchDevicesAdded</code> was last called. When called
for the first time, this method returns all available audio devices
(even an empty vector, if no audio devices are present). Subsequent
calls will pend until additional devices become available.</p>
</td>
        </tr>
</table>

### RingBufferOptions  {#RingBufferOptions data-text="RingBufferOptions"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=13)*
<p>Parameters specified by a caller when creating a ring buffer.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBufferOptions.format">
<td><h3 id="RingBufferOptions.format" class="add-link hide-from-toc">1</h3></td>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.audio/'>fuchsia.audio</a>/<a class='link' href='../fuchsia.audio/#Format'>Format</a></code>
            </td>
            <td><p>The format (sample format, channelization, frame rate) of the ring
buffer to be created.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBufferOptions.ring_buffer_min_bytes">
<td><h3 id="RingBufferOptions.ring_buffer_min_bytes" class="add-link hide-from-toc">2</h3></td>
            <td><code>ring_buffer_min_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The minimum number of bytes required in the ring buffer. The actual
buffer may be larger, as required by the encoding, driver, device or OS.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RingBufferProperties  {#RingBufferProperties data-text="RingBufferProperties"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=30)*
<p>Information about the ring buffer or associated audio stream.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBufferProperties.valid_bits_per_sample">
<td><h3 id="RingBufferProperties.valid_bits_per_sample" class="add-link hide-from-toc">1</h3></td>
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The number of bits (starting with the most significant) that are valid,
within each individual sample. This may be be smaller than the actual
sample size, in the case of an input ring buffer fed by an 18-bit ADC
for example. Any additional bits of precision should be ignored.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBufferProperties.turn_on_delay">
<td><h3 id="RingBufferProperties.turn_on_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>turn_on_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The maximum delay until disabled channels become fully operational,
after calling <code>SetActiveChannels</code>. This is the worst-case duration when
reenabling all channels. The value must be non-negative.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RingBufferSetActiveChannelsRequest  {#RingBufferSetActiveChannelsRequest data-text="RingBufferSetActiveChannelsRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=363)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBufferSetActiveChannelsRequest.channel_bitmask">
<td><h3 id="RingBufferSetActiveChannelsRequest.channel_bitmask" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The channels to be activated (all others should be deactivated). No
bit should be set above the <code>channel_count</code> specified in the ring
buffer format (e.g. for a four-channel stream, <code>channel_bitmask</code>
must be in the [0x00, 0x0F] range).</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RingBufferStartRequest  {#RingBufferStartRequest data-text="RingBufferStartRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=380)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### RingBufferStopRequest  {#RingBufferStopRequest data-text="RingBufferStopRequest"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=388)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### RingBuffer_SetActiveChannels_Response  {#RingBuffer_SetActiveChannels_Response data-text="RingBuffer_SetActiveChannels_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=371)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_SetActiveChannels_Response.set_time">
<td><h3 id="RingBuffer_SetActiveChannels_Response.set_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>set_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The CLOCK_MONOTONIC time when the hardware was configured. Note:
this does not include the effects of <code>turn_on_delay</code> on streams.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RingBuffer_Start_Response  {#RingBuffer_Start_Response data-text="RingBuffer_Start_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=380)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_Start_Response.start_time">
<td><h3 id="RingBuffer_Start_Response.start_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The CLOCK_MONOTONIC time when the stream was started.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### RingBuffer_Stop_Response  {#RingBuffer_Stop_Response data-text="RingBuffer_Stop_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=388)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### RingBuffer_WatchDelayInfo_Response  {#RingBuffer_WatchDelayInfo_Response data-text="RingBuffer_WatchDelayInfo_Response"}


*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=394)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_WatchDelayInfo_Response.delay_info">
<td><h3 id="RingBuffer_WatchDelayInfo_Response.delay_info" class="add-link hide-from-toc">1</h3></td>
            <td><code>delay_info</code></td>
            <td>
                <code><a class='link' href='#DelayInfo'>DelayInfo</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ControlCreator_Create_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ControlCreator_Create_Result data-text="ControlCreator_Create_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlCreator_Create_Result.response">
<td><h3 id="ControlCreator_Create_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ControlCreator_Create_Response'>ControlCreator_Create_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ControlCreator_Create_Result.err">
<td><h3 id="ControlCreator_Create_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlCreatorError'>ControlCreatorError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ControlCreator_Create_Result.framework_err">
<td><h3 id="ControlCreator_Create_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Control_CodecStart_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Control_CodecStart_Result data-text="Control_CodecStart_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=178)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_CodecStart_Result.response">
<td><h3 id="Control_CodecStart_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_CodecStart_Response'>Control_CodecStart_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_CodecStart_Result.err">
<td><h3 id="Control_CodecStart_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlCodecStartError'>ControlCodecStartError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_CodecStart_Result.framework_err">
<td><h3 id="Control_CodecStart_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Control_CodecStop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Control_CodecStop_Result data-text="Control_CodecStop_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=187)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_CodecStop_Result.response">
<td><h3 id="Control_CodecStop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_CodecStop_Response'>Control_CodecStop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_CodecStop_Result.err">
<td><h3 id="Control_CodecStop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlCodecStopError'>ControlCodecStopError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_CodecStop_Result.framework_err">
<td><h3 id="Control_CodecStop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Control_CreateRingBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Control_CreateRingBuffer_Result data-text="Control_CreateRingBuffer_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=146)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_CreateRingBuffer_Result.response">
<td><h3 id="Control_CreateRingBuffer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_CreateRingBuffer_Response'>Control_CreateRingBuffer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_CreateRingBuffer_Result.err">
<td><h3 id="Control_CreateRingBuffer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlCreateRingBufferError'>ControlCreateRingBufferError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_CreateRingBuffer_Result.framework_err">
<td><h3 id="Control_CreateRingBuffer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Control_Reset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Control_Reset_Result data-text="Control_Reset_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=203)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_Reset_Result.response">
<td><h3 id="Control_Reset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_Reset_Response'>Control_Reset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_Reset_Result.err">
<td><h3 id="Control_Reset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlResetError'>ControlResetError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_Reset_Result.framework_err">
<td><h3 id="Control_Reset_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Control_SetDaiFormat_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Control_SetDaiFormat_Result data-text="Control_SetDaiFormat_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=169)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_SetDaiFormat_Result.response">
<td><h3 id="Control_SetDaiFormat_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_SetDaiFormat_Response'>Control_SetDaiFormat_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_SetDaiFormat_Result.err">
<td><h3 id="Control_SetDaiFormat_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlSetDaiFormatError'>ControlSetDaiFormatError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_SetDaiFormat_Result.framework_err">
<td><h3 id="Control_SetDaiFormat_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Control_SetGain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Control_SetGain_Result data-text="Control_SetGain_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=125)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Control_SetGain_Result.response">
<td><h3 id="Control_SetGain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_SetGain_Response'>Control_SetGain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_SetGain_Result.err">
<td><h3 id="Control_SetGain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControlSetGainError'>ControlSetGainError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Control_SetGain_Result.framework_err">
<td><h3 id="Control_SetGain_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DriverClient [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DriverClient data-text="DriverClient"}
*Defined in [fuchsia.audio.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=60)*
<p>The protocol channel used to configure and observe a device.</p>
<h1>Deprecation</h1>
<p>Codec, Dai and StreamConfig are not supported anymore, instead use an
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/composite">Audio Composite</a>, see
<a href="https://fuchsia.dev/fuchsia-src/development/audio/drivers/architecture">Audio Drivers Architecture</a></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverClient.codec">
<td><h3 id="DriverClient.codec" class="add-link hide-from-toc">1</h3></td>
            <td><code>codec</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#Codec'>Codec</a></code>
            </td>
            <td><p>Populated for drivers that use the <code>fuchsia_hardware_audio.Codec</code> interface.</p>
</td>
        </tr>
        <tr id="DriverClient.composite">
<td><h3 id="DriverClient.composite" class="add-link hide-from-toc">2</h3></td>
            <td><code>composite</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#Composite'>Composite</a></code>
            </td>
            <td><p>Populated for drivers that use the <code>fuchsia_hardware_audio.Composite</code> interface.</p>
</td>
        </tr>
        <tr id="DriverClient.dai">
<td><h3 id="DriverClient.dai" class="add-link hide-from-toc">3</h3></td>
            <td><code>dai</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#Dai'>Dai</a></code>
            </td>
            <td><p>Populated for drivers that use the <code>fuchsia_hardware_audio.Dai</code> interface.</p>
</td>
        </tr>
        <tr id="DriverClient.stream_config">
<td><h3 id="DriverClient.stream_config" class="add-link hide-from-toc">4</h3></td>
            <td><code>stream_config</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#StreamConfig'>StreamConfig</a></code>
            </td>
            <td><p>Populated for drivers that use the <code>fuchsia_hardware_audio.StreamConfig</code> interface.</p>
</td>
        </tr>
</table>

### Observer_GetReferenceClock_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Observer_GetReferenceClock_Result data-text="Observer_GetReferenceClock_Result"}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=291)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Observer_GetReferenceClock_Result.response">
<td><h3 id="Observer_GetReferenceClock_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Observer_GetReferenceClock_Response'>Observer_GetReferenceClock_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Observer_GetReferenceClock_Result.err">
<td><h3 id="Observer_GetReferenceClock_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ObserverGetReferenceClockError'>ObserverGetReferenceClockError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Observer_GetReferenceClock_Result.framework_err">
<td><h3 id="Observer_GetReferenceClock_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Observer_WatchGainState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Observer_WatchGainState_Result data-text="Observer_WatchGainState_Result"}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=269)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Observer_WatchGainState_Result.response">
<td><h3 id="Observer_WatchGainState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Observer_WatchGainState_Response'>Observer_WatchGainState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Observer_WatchGainState_Result.err">
<td><h3 id="Observer_WatchGainState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ObserverWatchGainStateError'>ObserverWatchGainStateError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Observer_WatchGainState_Result.framework_err">
<td><h3 id="Observer_WatchGainState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Observer_WatchPlugState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Observer_WatchPlugState_Result data-text="Observer_WatchPlugState_Result"}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=278)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Observer_WatchPlugState_Result.response">
<td><h3 id="Observer_WatchPlugState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Observer_WatchPlugState_Response'>Observer_WatchPlugState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Observer_WatchPlugState_Result.err">
<td><h3 id="Observer_WatchPlugState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ObserverWatchPlugStateError'>ObserverWatchPlugStateError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Observer_WatchPlugState_Result.framework_err">
<td><h3 id="Observer_WatchPlugState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Provider_AddDevice_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Provider_AddDevice_Result data-text="Provider_AddDevice_Result"}
*Defined in [fuchsia.audio.device/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/provider.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Provider_AddDevice_Result.response">
<td><h3 id="Provider_AddDevice_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_AddDevice_Response'>Provider_AddDevice_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Provider_AddDevice_Result.err">
<td><h3 id="Provider_AddDevice_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ProviderAddDeviceError'>ProviderAddDeviceError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Provider_AddDevice_Result.framework_err">
<td><h3 id="Provider_AddDevice_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Registry_CreateObserver_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Registry_CreateObserver_Result data-text="Registry_CreateObserver_Result"}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=215)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Registry_CreateObserver_Result.response">
<td><h3 id="Registry_CreateObserver_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Registry_CreateObserver_Response'>Registry_CreateObserver_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_CreateObserver_Result.err">
<td><h3 id="Registry_CreateObserver_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegistryCreateObserverError'>RegistryCreateObserverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_CreateObserver_Result.framework_err">
<td><h3 id="Registry_CreateObserver_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Registry_WatchDeviceRemoved_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Registry_WatchDeviceRemoved_Result data-text="Registry_WatchDeviceRemoved_Result"}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=199)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Registry_WatchDeviceRemoved_Result.response">
<td><h3 id="Registry_WatchDeviceRemoved_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Registry_WatchDeviceRemoved_Response'>Registry_WatchDeviceRemoved_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_WatchDeviceRemoved_Result.err">
<td><h3 id="Registry_WatchDeviceRemoved_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegistryWatchDeviceRemovedError'>RegistryWatchDeviceRemovedError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_WatchDeviceRemoved_Result.framework_err">
<td><h3 id="Registry_WatchDeviceRemoved_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Registry_WatchDevicesAdded_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Registry_WatchDevicesAdded_Result data-text="Registry_WatchDevicesAdded_Result"}
*Defined in [fuchsia.audio.device/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=186)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Registry_WatchDevicesAdded_Result.response">
<td><h3 id="Registry_WatchDevicesAdded_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Registry_WatchDevicesAdded_Response'>Registry_WatchDevicesAdded_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_WatchDevicesAdded_Result.err">
<td><h3 id="Registry_WatchDevicesAdded_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegistryWatchDevicesAddedError'>RegistryWatchDevicesAddedError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_WatchDevicesAdded_Result.framework_err">
<td><h3 id="Registry_WatchDevicesAdded_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_SetActiveChannels_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RingBuffer_SetActiveChannels_Result data-text="RingBuffer_SetActiveChannels_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=371)*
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
                <code><a class='link' href='#RingBufferSetActiveChannelsError'>RingBufferSetActiveChannelsError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_SetActiveChannels_Result.framework_err">
<td><h3 id="RingBuffer_SetActiveChannels_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RingBuffer_Start_Result data-text="RingBuffer_Start_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=380)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_Start_Result.response">
<td><h3 id="RingBuffer_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_Start_Response'>RingBuffer_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_Start_Result.err">
<td><h3 id="RingBuffer_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RingBufferStartError'>RingBufferStartError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_Start_Result.framework_err">
<td><h3 id="RingBuffer_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RingBuffer_Stop_Result data-text="RingBuffer_Stop_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=388)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer_Stop_Result.response">
<td><h3 id="RingBuffer_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_Stop_Response'>RingBuffer_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_Stop_Result.err">
<td><h3 id="RingBuffer_Stop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RingBufferStopError'>RingBufferStopError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RingBuffer_Stop_Result.framework_err">
<td><h3 id="RingBuffer_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer_WatchDelayInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RingBuffer_WatchDelayInfo_Result data-text="RingBuffer_WatchDelayInfo_Result"}
*Defined in [fuchsia.audio.device/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/control.fidl;l=394)*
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
        <tr id="RingBuffer_WatchDelayInfo_Result.err">
<td><h3 id="RingBuffer_WatchDelayInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RingBufferWatchDelayInfoError'>RingBufferWatchDelayInfoError</a></code>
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
        <tr id="DEFAULT_DAI_INTERCONNECT_ELEMENT_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=51">DEFAULT_DAI_INTERCONNECT_ELEMENT_ID</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>For devices with Codec or Dai drivers, there is only one DAI_INTERCONNECT entity. When a method
requires us to address the interconnect by ID, we use element_id 1. Codec and Dai drivers that
implement signalprocessing should not assign this ID to other elements.</p>
</td>
        </tr>
        <tr id="DEFAULT_RING_BUFFER_ELEMENT_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=46">DEFAULT_RING_BUFFER_ELEMENT_ID</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>For devices with Dai or StreamConfig drivers, there is only one RING_BUFFER entity. When a
method requires us to address the RingBuffer by ID, we use element_id 0. Dai and StreamConfig
drivers that implement signalprocessing should not assign this ID to other elements.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=34">MAX_COUNT_CHANNELS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#MAX_COUNT_CHANNELS_IN_RING_BUFFER'>MAX_COUNT_CHANNELS_IN_RING_BUFFER</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of channels that a device can report as supported.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_CHANNEL_SETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=25">MAX_COUNT_CHANNEL_SETS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#MAX_COUNT_CHANNEL_SETS'>MAX_COUNT_CHANNEL_SETS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of <code>ChannelSet</code>s that a device can report in a single PcmFormatSet.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_DAI_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=22">MAX_COUNT_DAI_FORMATS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#MAX_COUNT_DAI_FORMATS'>MAX_COUNT_DAI_FORMATS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=18">MAX_COUNT_DEVICES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of audio devices in the system at any time.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_FORMATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=21">MAX_COUNT_FORMATS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#MAX_COUNT_FORMATS'>MAX_COUNT_FORMATS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of <code>PcmFormatSet</code>s that a device can report as supported.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_PROCESSING_ELEMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=40">MAX_COUNT_PROCESSING_ELEMENTS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio.signalprocessing/'>fuchsia.hardware.audio.signalprocessing</a>/<a class='link' href='../fuchsia.hardware.audio.signalprocessing/#MAX_COUNT_PROCESSING_ELEMENTS'>MAX_COUNT_PROCESSING_ELEMENTS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of processing elements supported by a single device.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=31">MAX_COUNT_RATES</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#MAX_COUNT_SUPPORTED_RATES'>MAX_COUNT_SUPPORTED_RATES</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of frame rates that a device can report in a PcmFormatSet.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_SAMPLE_TYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=28">MAX_COUNT_SAMPLE_TYPES</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of distinct sample formats that a single PcmFormatSet can contain.</p>
</td>
        </tr>
        <tr id="MAX_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=37">MAX_STRING_SIZE</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#MAX_UI_STRING_SIZE'>MAX_UI_STRING_SIZE</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the strings for device, manufacturer and product names.</p>
</td>
        </tr>
        <tr id="UNIQUE_INSTANCE_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/registry.fidl;l=12">UNIQUE_INSTANCE_ID_SIZE</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#UNIQUE_ID_SIZE'>UNIQUE_ID_SIZE</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The length of the device's unique ID, in bytes.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ClockDomain">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=12">ClockDomain</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>Common aliases, consts and types used by more than one of the fuchsia.audio.device protocols.</p>
</td>
        </tr>
        <tr id="ElementId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=14">ElementId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="TokenId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=13">TokenId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="TopologyId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio.device/device.fidl;l=15">TopologyId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
</table>
