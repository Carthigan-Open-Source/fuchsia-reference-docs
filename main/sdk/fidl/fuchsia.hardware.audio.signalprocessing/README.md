<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.audio.signalprocessing

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.hardware.audio.signalprocessing/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/connector.fidl;l=8)*
<p>For an overview of the signal processing protocols see
<a href="//docs/concepts/drivers/driver_architectures/audio_drivers/audio_signal_processing.md">Audio Signal Processing</a></p>


### SignalProcessingConnect {#Connector.SignalProcessingConnect}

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



#### Request {#Connector.SignalProcessingConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>server_end:<a class='link' href='#SignalProcessing'>SignalProcessing</a></code>
            </td>
        </tr>
</table>


## Reader {#Reader}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=484)*
<p>This protocol is required for Composite audio drivers, and unsupported for other audio driver
types (Codec, Dai, StreamConfig).</p>
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_signal_processing">[Signal Processing Interface]</a>.</p>


### GetElements {#Reader.GetElements}

<p>Returns a vector of supported processing elements.
This vector must include one or more processing elements.</p>



#### Request {#Reader.GetElements_Request}

&lt;EMPTY&gt;


#### Response {#Reader.GetElements_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reader_GetElements_Result'>Reader_GetElements_Result</a></code>
            </td>
        </tr>
</table>

### GetTopologies {#Reader.GetTopologies}

<p>Returns a vector of supported topologies.
This vector must include one or more topologies.
If more than one topology is returned, then the client may select any topology from the
list by calling <code>SetTopology</code>.
If only one topology is returned, <code>SetTopology</code> can still be called but causes no change.</p>
<p>Each Element must be included in at least one Topology, but need not be included in every
Topology.</p>



#### Request {#Reader.GetTopologies_Request}

&lt;EMPTY&gt;


#### Response {#Reader.GetTopologies_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reader_GetTopologies_Result'>Reader_GetTopologies_Result</a></code>
            </td>
        </tr>
</table>

### WatchElementState {#Reader.WatchElementState}

<p>Get the processing element state via a hanging get.
For a given <code>processing_element_id</code>, the driver will immediately reply to the first
<code>WatchElementState</code> sent by the client. The driver will not respond to subsequent client
<code>WatchElementState</code> calls for that <code>processing_element_id</code> until any portion of the
<code>ElementState</code> has changed from what was most recently reported for that element.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_INVALID_ARGS</code>, if
<code>processing_element_id</code> does not match an ElementId returned by <code>GetElements</code>.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchElementState</code> for this client
and <code>processing_element_id</code>.</p>



#### Request {#Reader.WatchElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#Reader.WatchElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ElementState'>ElementState</a></code>
            </td>
        </tr>
</table>

### WatchTopology {#Reader.WatchTopology}

<p>Get the current topology via a hanging get.
The driver will immediately reply to the first <code>WatchTopology</code> sent by each client.
The driver will not respond to subsequent <code>WatchTopology</code> calls from that client until the
signal processing topology changes; this occurs as a result of a <code>SetTopology</code> call.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchTopology</code> for this client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#Reader.WatchTopology_Request}

&lt;EMPTY&gt;


#### Response {#Reader.WatchTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reader_WatchTopology_Result'>Reader_WatchTopology_Result</a></code>
            </td>
        </tr>
</table>

## SignalProcessing {#SignalProcessing}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=410)*
<p>This protocol is required for Composite audio drivers, and unsupported for other audio driver
types (Codec, Dai, StreamConfig).</p>
<p>For an overview see
<a href="https://fuchsia.dev/fuchsia-src/concepts/drivers/driver_architectures/audio_drivers/audio_signal_processing">[Signal Processing Interface]</a>.</p>


### GetElements {#SignalProcessing.GetElements}

<p>Returns a vector of supported processing elements.
This vector must include one or more processing elements.</p>



#### Request {#SignalProcessing.GetElements_Request}

&lt;EMPTY&gt;


#### Response {#SignalProcessing.GetElements_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reader_GetElements_Result'>Reader_GetElements_Result</a></code>
            </td>
        </tr>
</table>

### GetTopologies {#SignalProcessing.GetTopologies}

<p>Returns a vector of supported topologies.
This vector must include one or more topologies.
If more than one topology is returned, then the client may select any topology from the
list by calling <code>SetTopology</code>.
If only one topology is returned, <code>SetTopology</code> can still be called but causes no change.</p>
<p>Each Element must be included in at least one Topology, but need not be included in every
Topology.</p>



#### Request {#SignalProcessing.GetTopologies_Request}

&lt;EMPTY&gt;


#### Response {#SignalProcessing.GetTopologies_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reader_GetTopologies_Result'>Reader_GetTopologies_Result</a></code>
            </td>
        </tr>
</table>

### SetElementState {#SignalProcessing.SetElementState}

<p>Controls the processing element specified by <code>processing_element_id</code>, a unique ElementId
returned by <code>GetElements</code>.
The <code>state</code> specified in calls to <code>SetElementState</code> is a <code>SettableElementState</code>. This is a
subset of <code>ElementState</code> because some fields returned by <code>WatchElementState</code> (e.g. <code>latency</code>
or <code>plug_state</code>) can only be observed (not set) by the client.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>processing_element_id</code> does not match a known ElementId
returned by <code>GetElements</code>, or if <code>state</code> is not valid for the element. This entails any
violation of the rules specified in this protocol.</p>
<p>Examples:
<code>state</code> specifies that an element should be stopped or bypassed, but the corresponding
element does not specify (or explicitly set to false) <code>can_stop</code> or <code>can_bypass</code>.
<code>state</code> includes a <code>type_specific</code> entry, but that <code>SettableTypeSpecificElementState</code> does
not match the <code>ElementType</code> of the element corresponding to <code>processing_element_id</code>.
<code>state</code> changes an <code>EqualizerBandState</code> for an <code>EQUALIZER</code> element (so far so good), but
specifies a change to <code>frequency</code> when this element did not set <code>CAN_CONTROL_FREQUENCY</code>
in its <code>supported_controls</code>.
<code>state</code> specifies a <code>GainElementState</code> for a <code>GAIN</code> element with a <code>gain</code> value that is
-infinity, NAN, or outside the Element's stated <a class='link' href='#min_gain`, `max_gain'>min_gain<code>, </code>max_gain</a> range.</p>
<p>Callers may intersperse method calls to the <code>SignalProcessing</code> protocol with calls to other
driver protocols. Some non-<code>SignalProcessing</code> configuration changes may require a
renegotiation of the driver state before certain elements can receive a <code>SetElementState</code>.
For example, if a <code>DaiFormat</code> is changed, then <code>SetElementState</code> changing an <code>AGL</code> element's
parameters may not require renegotiation of driver state because changing gain parameters
usually does not change the set of supported audio formats.
By contrast, following the same <code>DaiFormat</code> change, before <code>SetElementState</code> can be called
on a <code>CONNECTION_POINT</code> element, the driver state may need to be reestablished because the
format change may invalidate the set of supported formats returned in a previous
<code>GetDaiFormats</code> protocol call for another part of the Topology.</p>
<p>It is the driver's job to determine when renegotiation is required. When this is needed,
the related <code>SetElementState</code> call must return <code>ZX_ERR_BAD_STATE</code> and the client must
close the protocol channel entirely, such that the protocol negotiations are started over.
The client then must re-invoke the <code>SetElementState</code> call that returned
<code>ZX_ERR_BAD_STATE</code> before any non-<code>SignalProcessing</code> protocol calls.</p>



#### Request {#SignalProcessing.SetElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SettableElementState'>SettableElementState</a></code>
            </td>
        </tr>
</table>


#### Response {#SignalProcessing.SetElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetElementState_Result'>SignalProcessing_SetElementState_Result</a></code>
            </td>
        </tr>
</table>

### SetTopology {#SignalProcessing.SetTopology}

<p>Sets the currently active topology by specifying a <code>topology_id</code>, which matches to an entry
in the vector returned by <code>GetTopologies</code>.
The currently active topology is communicated by <code>WatchTopology</code> responses. To change which
topology is active, a client uses <code>SetTopology</code>.</p>
<p>If <code>GetTopologies</code> returns only one <code>Topology</code>, <code>SetTopology</code> is optional and has no effect.</p>
<p>This call will fail and return <code>ZX_ERR_INVALID_ARGS</code> if the specified <code>topology_id</code> is not
found within the<code>topologies</code> returned by <code>GetTopologies</code>.</p>
<p><code>SetTopology</code> may be called before or after non-<code>SignalProcessing</code> protocol calls.
If called after non-<code>SignalProcessing</code> protocol calls, then <code>SetTopology</code> may return
<code>ZX_ERR_BAD_STATE</code> to indicate that the operation can not proceed without renegotiation of
the driver state. See <code>SetElementState</code> for further discussion.</p>



#### Request {#SignalProcessing.SetTopology_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>topology_id</code></td>
            <td>
                <code><a class='link' href='#TopologyId'>TopologyId</a></code>
            </td>
        </tr>
</table>


#### Response {#SignalProcessing.SetTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetTopology_Result'>SignalProcessing_SetTopology_Result</a></code>
            </td>
        </tr>
</table>

### WatchElementState {#SignalProcessing.WatchElementState}

<p>Get the processing element state via a hanging get.
For a given <code>processing_element_id</code>, the driver will immediately reply to the first
<code>WatchElementState</code> sent by the client. The driver will not respond to subsequent client
<code>WatchElementState</code> calls for that <code>processing_element_id</code> until any portion of the
<code>ElementState</code> has changed from what was most recently reported for that element.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_INVALID_ARGS</code>, if
<code>processing_element_id</code> does not match an ElementId returned by <code>GetElements</code>.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchElementState</code> for this client
and <code>processing_element_id</code>.</p>



#### Request {#SignalProcessing.WatchElementState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>processing_element_id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
        </tr>
</table>


#### Response {#SignalProcessing.WatchElementState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ElementState'>ElementState</a></code>
            </td>
        </tr>
</table>

### WatchTopology {#SignalProcessing.WatchTopology}

<p>Get the current topology via a hanging get.
The driver will immediately reply to the first <code>WatchTopology</code> sent by each client.
The driver will not respond to subsequent <code>WatchTopology</code> calls from that client until the
signal processing topology changes; this occurs as a result of a <code>SetTopology</code> call.</p>
<p>The driver will close the protocol channel with an error of <code>ZX_ERR_BAD_STATE</code>, if this
method is called again while there is already a pending <code>WatchTopology</code> for this client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#SignalProcessing.WatchTopology_Request}

&lt;EMPTY&gt;


#### Response {#SignalProcessing.WatchTopology_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reader_WatchTopology_Result'>Reader_WatchTopology_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### EdgePair  {#EdgePair data-text="EdgePair"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=367)*
<p>Edge pairs between processing elements, used to specify how audio flows sequentially through
a collection of processing elements
arrangements.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="EdgePair.processing_element_id_from">
            <td><code>processing_element_id_from</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="EdgePair.processing_element_id_to">
            <td><code>processing_element_id_to</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Reader_GetElements_Response  {#Reader_GetElements_Response data-text="Reader_GetElements_Response"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=487)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Reader_GetElements_Response.processing_elements">
            <td><code>processing_elements</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Element'>Element</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Reader_GetTopologies_Response  {#Reader_GetTopologies_Response data-text="Reader_GetTopologies_Response"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=517)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Reader_GetTopologies_Response.topologies">
            <td><code>topologies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Topology'>Topology</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Reader_WatchTopology_Response  {#Reader_WatchTopology_Response data-text="Reader_WatchTopology_Response"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=529)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Reader_WatchTopology_Response.topology_id">
            <td><code>topology_id</code></td>
            <td>
                <code><a class='link' href='#TopologyId'>TopologyId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SignalProcessing_SetElementState_Response  {#SignalProcessing_SetElementState_Response data-text="SignalProcessing_SetElementState_Response"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=476)*

&lt;EMPTY&gt;

### SignalProcessing_SetTopology_Response  {#SignalProcessing_SetTopology_Response data-text="SignalProcessing_SetTopology_Response"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=430)*

&lt;EMPTY&gt;


## **ENUMS**

### ElementType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ElementType data-text="ElementType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=20)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ElementType.VENDOR_SPECIFIC">
<td><h3 id="ElementType.VENDOR_SPECIFIC" class="add-link hide-from-toc">VENDOR_SPECIFIC</h3></td>
            <td><code>1</code></td>
            <td><p>Vendor Specific. A type of processing element not covered by any subsequent type definition.</p>
</td>
        </tr>
        <tr id="ElementType.CONNECTION_POINT">
<td><h3 id="ElementType.CONNECTION_POINT" class="add-link hide-from-toc">CONNECTION_POINT</h3></td>
            <td><code>3</code></td>
            <td><p>Controls pipelines channel mixing and routing.</p>
</td>
        </tr>
        <tr id="ElementType.GAIN">
<td><h3 id="ElementType.GAIN" class="add-link hide-from-toc">GAIN</h3></td>
            <td><code>4</code></td>
            <td><p>Gain control, a.k.a. Volume control.</p>
</td>
        </tr>
        <tr id="ElementType.AUTOMATIC_GAIN_CONTROL">
<td><h3 id="ElementType.AUTOMATIC_GAIN_CONTROL" class="add-link hide-from-toc">AUTOMATIC_GAIN_CONTROL</h3></td>
            <td><code>5</code></td>
            <td><p>Automatic Gain Control.
Automatically maintains a suitable signal level regardless of variation of its input.</p>
</td>
        </tr>
        <tr id="ElementType.AUTOMATIC_GAIN_LIMITER">
<td><h3 id="ElementType.AUTOMATIC_GAIN_LIMITER" class="add-link hide-from-toc">AUTOMATIC_GAIN_LIMITER</h3></td>
            <td><code>6</code></td>
            <td><p>Automatic Gain Limiter.
Automatically maintains a signal level below a level specified.
Input below the level is unaffected, and peaks above the level are attenuated.</p>
</td>
        </tr>
        <tr id="ElementType.DYNAMICS">
<td><h3 id="ElementType.DYNAMICS" class="add-link hide-from-toc">DYNAMICS</h3></td>
            <td><code>7</code></td>
            <td><p>Alters the dynamic range of the signal, e.g. dynamic range compression.</p>
</td>
        </tr>
        <tr id="ElementType.MUTE">
<td><h3 id="ElementType.MUTE" class="add-link hide-from-toc">MUTE</h3></td>
            <td><code>8</code></td>
            <td><p>Mute.</p>
</td>
        </tr>
        <tr id="ElementType.DELAY">
<td><h3 id="ElementType.DELAY" class="add-link hide-from-toc">DELAY</h3></td>
            <td><code>9</code></td>
            <td><p>Delay.</p>
</td>
        </tr>
        <tr id="ElementType.EQUALIZER">
<td><h3 id="ElementType.EQUALIZER" class="add-link hide-from-toc">EQUALIZER</h3></td>
            <td><code>10</code></td>
            <td><p>Equalizer.</p>
</td>
        </tr>
        <tr id="ElementType.SAMPLE_RATE_CONVERSION">
<td><h3 id="ElementType.SAMPLE_RATE_CONVERSION" class="add-link hide-from-toc">SAMPLE_RATE_CONVERSION</h3></td>
            <td><code>11</code></td>
            <td><p>Sample Rate Conversion.</p>
</td>
        </tr>
        <tr id="ElementType.ENDPOINT">
<td><h3 id="ElementType.ENDPOINT" class="add-link hide-from-toc">ENDPOINT</h3></td>
            <td><code>12</code></td>
            <td><p>The start/end of a pipeline.</p>
<h1>Deprecation</h1>
<p>Use <code>RING_BUFFER</code> or <code>DAI_INTERCONNECT</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="ElementType.RING_BUFFER">
<td><h3 id="ElementType.RING_BUFFER" class="add-link hide-from-toc">RING_BUFFER</h3></td>
            <td><code>13</code></td>
            <td><p>Ring Buffer.
This is the first of two types of elements that can start/end processing pipelines.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="ElementType.DAI_INTERCONNECT">
<td><h3 id="ElementType.DAI_INTERCONNECT" class="add-link hide-from-toc">DAI_INTERCONNECT</h3></td>
            <td><code>14</code></td>
            <td><p>Digital Audio Interface Interconnect.
This is the second of two types of elements that can start/end processing pipelines.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### EndpointType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EndpointType data-text="EndpointType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=39)*
<p>Endpoint types.</p>
<h1>Deprecation</h1>
<p>Use <code>ElementType</code> <code>RING_BUFFER</code> or <code>DAI_INTERCONNECT</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EndpointType.RING_BUFFER">
<td><h3 id="EndpointType.RING_BUFFER" class="add-link hide-from-toc">RING_BUFFER</h3></td>
            <td><code>1</code></td>
            <td><p>The endpoint represents a ring buffer.
A ring buffer processing element's id allows for multi-ring buffer topologies to
be supported by a driver providing the fuchsia.hardware.audio/Composite API.</p>
</td>
        </tr>
        <tr id="EndpointType.DAI_INTERCONNECT">
<td><h3 id="EndpointType.DAI_INTERCONNECT" class="add-link hide-from-toc">DAI_INTERCONNECT</h3></td>
            <td><code>2</code></td>
            <td><p>The endpoint represents a Digital Audio Interface Interconnect,
e.g. connecting an SoC audio subsystem to a DAC + amplifier hardware codec.</p>
</td>
        </tr>
</table>

### EqualizerBandType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EqualizerBandType data-text="EqualizerBandType"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/equalizer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=9)*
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
            <td><p>Decrease gain below a <code>frequency</code> with an optional <code>q</code>, a.k.a high pass.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.HIGH_CUT">
<td><h3 id="EqualizerBandType.HIGH_CUT" class="add-link hide-from-toc">HIGH_CUT</h3></td>
            <td><code>4</code></td>
            <td><p>Decrease gain above a <code>frequency</code> with an optional <code>q</code>, a.k.a low pass.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.LOW_SHELF">
<td><h3 id="EqualizerBandType.LOW_SHELF" class="add-link hide-from-toc">LOW_SHELF</h3></td>
            <td><code>5</code></td>
            <td><p>Decrease gain below a <code>frequency</code> for a <code>gain_db</code> amount with a plateau effect.</p>
</td>
        </tr>
        <tr id="EqualizerBandType.HIGH_SHELF">
<td><h3 id="EqualizerBandType.HIGH_SHELF" class="add-link hide-from-toc">HIGH_SHELF</h3></td>
            <td><code>6</code></td>
            <td><p>Decrease gain above a <code>frequency</code> for a <code>gain_db</code> amount with a plateau effect.</p>
</td>
        </tr>
</table>

### GainDomain [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GainDomain data-text="GainDomain"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/gain.fidl;l=7)*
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

### GainType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GainType data-text="GainType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/gain.fidl;l=19)*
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

### LevelType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LevelType data-text="LevelType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=11)*
<p>Level type.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LevelType.PEAK">
<td><h3 id="LevelType.PEAK" class="add-link hide-from-toc">PEAK</h3></td>
            <td><code>1</code></td>
            <td><p>Level Gain specified as peak.</p>
</td>
        </tr>
        <tr id="LevelType.RMS">
<td><h3 id="LevelType.RMS" class="add-link hide-from-toc">RMS</h3></td>
            <td><code>2</code></td>
            <td><p>Level specified as RMS.</p>
</td>
        </tr>
</table>

### PlugDetectCapabilities [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PlugDetectCapabilities data-text="PlugDetectCapabilities"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=25)*
<p>Plug detection capabilities for the interconnect.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PlugDetectCapabilities.HARDWIRED">
<td><h3 id="PlugDetectCapabilities.HARDWIRED" class="add-link hide-from-toc">HARDWIRED</h3></td>
            <td><code>0</code></td>
            <td><p>Interconnect is hardwired (will always be plugged in).</p>
</td>
        </tr>
        <tr id="PlugDetectCapabilities.CAN_ASYNC_NOTIFY">
<td><h3 id="PlugDetectCapabilities.CAN_ASYNC_NOTIFY" class="add-link hide-from-toc">CAN_ASYNC_NOTIFY</h3></td>
            <td><code>1</code></td>
            <td><p>Interconnect can be unplugged/plugged and can asynchronously notify of plug state changes.</p>
</td>
        </tr>
</table>

### ThresholdType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ThresholdType data-text="ThresholdType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=20)*
<p>Threshold type.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ThresholdType.ABOVE">
<td><h3 id="ThresholdType.ABOVE" class="add-link hide-from-toc">ABOVE</h3></td>
            <td><code>1</code></td>
            <td><p>Apply dynamics processing above the threshold.</p>
</td>
        </tr>
        <tr id="ThresholdType.BELOW">
<td><h3 id="ThresholdType.BELOW" class="add-link hide-from-toc">BELOW</h3></td>
            <td><code>2</code></td>
            <td><p>Apply dynamics processing below the threshold.</p>
</td>
        </tr>
</table>


## **TABLES**

### DaiInterconnect  {#DaiInterconnect data-text="DaiInterconnect"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=82)*
<p>Parameters for an <code>Element</code> with <code>ElementType</code> <code>DAI_INTERCONNECT</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DaiInterconnect.plug_detect_capabilities">
<td><h3 id="DaiInterconnect.plug_detect_capabilities" class="add-link hide-from-toc">1</h3></td>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>Plug Detect Capabilities.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### DaiInterconnectElementState  {#DaiInterconnectElementState data-text="DaiInterconnectElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=91)*
<p>State for an <code>Element</code> with <code>ElementType</code> <code>DAI_INTERCONNECT</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DaiInterconnectElementState.plug_state">
<td><h3 id="DaiInterconnectElementState.plug_state" class="add-link hide-from-toc">1</h3></td>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
            <td><p>The plug state for this DAI interconnect.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DaiInterconnectElementState.external_delay">
<td><h3 id="DaiInterconnectElementState.external_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The driver's best estimate of the external delay beyond this DAI endpoint, as the pipeline
is currently configured.</p>
<p><code>external_delay</code> must be taken into account by the client when determining the requirements
for minimum lead time (during playback) and minimum capture delay (during capture).</p>
<p>If not included, <code>external_delay</code> is unknown; the client may treat it however it chooses
(e.g. consider it zero or some other duration, autodetect it, etc).</p>
<p>Optional. If specified, must be non-negative.</p>
</td>
        </tr>
</table>

### Dynamics  {#Dynamics data-text="Dynamics"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=76)*
<p>Parameters for an <code>Element</code> with <code>type</code> equal to <code>DYNAMICS</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Dynamics.bands">
<td><h3 id="Dynamics.bands" class="add-link hide-from-toc">1</h3></td>
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DynamicsBand'>DynamicsBand</a>&gt;:64</code>
            </td>
            <td><p><code>Dynamics</code> elements in this protocol may support multiple bands. Each band specifies a
number of parameters in <code>DynamicsElementState</code> that can be changed with <code>SetElementState</code>.
The number of elements in the <code>bands</code> vector determines the number of bands supported by
this processing element.</p>
<p>Required. Must contain at least one entry.</p>
</td>
        </tr>
        <tr id="Dynamics.supported_controls">
<td><h3 id="Dynamics.supported_controls" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_controls</code></td>
            <td>
                <code><a class='link' href='#DynamicsSupportedControls'>DynamicsSupportedControls</a></code>
            </td>
            <td><p>The controls supported by this processing element (i.e. that can be changed by a call to
<code>SetElementState</code>).</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### DynamicsBand  {#DynamicsBand data-text="DynamicsBand"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=29)*
<p>Parameters for a <code>Dynamics</code> element band.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DynamicsBand.id">
<td><h3 id="DynamicsBand.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for this band, only required to be unique within the corresponding
<code>Element</code>, and valid until the channel associated with the <code>SignalProcessing</code>
protocol is closed.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### DynamicsBandState  {#DynamicsBandState data-text="DynamicsBandState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=95)*
<p>State for a single band within an <code>Element</code> with <code>type</code> equal to <code>DYNAMICS</code>.
<code>WatchElementState</code> may return control band fields, even if the values cannot be changed by the
client (i.e. the bits are not set in <code>supported_controls</code>).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DynamicsBandState.id">
<td><h3 id="DynamicsBandState.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for the band. Must match one of the <code>id</code>s specified in
<code>Dynamics</code> <code>bands</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.min_frequency">
<td><h3 id="DynamicsBandState.min_frequency" class="add-link hide-from-toc">2</h3></td>
            <td><code>min_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum frequency for the band in Hz.
This field could be 0, for instance for single band dynamics processing to specify
(together with max_frequency) that the band is full range.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.max_frequency">
<td><h3 id="DynamicsBandState.max_frequency" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frequency for the band in Hz.
This field could be the Nyquist frequency, for instance for single band dynamics
processing to specify (together with min_frequency) that the band is full range.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.threshold_db">
<td><h3 id="DynamicsBandState.threshold_db" class="add-link hide-from-toc">4</h3></td>
            <td><code>threshold_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The value beyond which the dynamics main processing starts (subject to the
<code>knee_width_db</code>), in input dB.
Some signal processing like <code>input_gain</code> and <code>output_gain</code> are not affected by this value.</p>
<p>Required. Must be finite.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.threshold_type">
<td><h3 id="DynamicsBandState.threshold_type" class="add-link hide-from-toc">5</h3></td>
            <td><code>threshold_type</code></td>
            <td>
                <code><a class='link' href='#ThresholdType'>ThresholdType</a></code>
            </td>
            <td><p>Dynamics processing is applied <code>ABOVE</code> or <code>BELOW</code> the threshold.</p>
<p>Required for <code>WatchElementState</code>.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.THRESHOLD_TYPE</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.ratio">
<td><h3 id="DynamicsBandState.ratio" class="add-link hide-from-toc">6</h3></td>
            <td><code>ratio</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The input-to-output dB ratio above or below (see <code>threshold_type</code>) the knee region.</p>
<p>Required. Must be finite.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.knee_width_db">
<td><h3 id="DynamicsBandState.knee_width_db" class="add-link hide-from-toc">7</h3></td>
            <td><code>knee_width_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The width of the knee region, in input dB. If present, cannot be negative.
If not included, the width of the knee region is unspecified.
A value of zero is a &quot;hard&quot; knee; larger values lead to &quot;softer&quot; knees.
This knee is centered on <code>threshold_db</code>.</p>
<p>Optional. If specified, must be finite.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.KNEE_WIDTH</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.attack">
<td><h3 id="DynamicsBandState.attack" class="add-link hide-from-toc">8</h3></td>
            <td><code>attack</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Attack time.
If not included, the attack time is unspecified.</p>
<p>Optional. If specified, must be non-negative.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.ATTACK</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.release">
<td><h3 id="DynamicsBandState.release" class="add-link hide-from-toc">9</h3></td>
            <td><code>release</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Release time.
If not included, the release time is unspecified.</p>
<p>Optional. If specified, must be non-negative.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.RELEASE</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.output_gain_db">
<td><h3 id="DynamicsBandState.output_gain_db" class="add-link hide-from-toc">10</h3></td>
            <td><code>output_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Output (a.k.a. make up or post) gain value in dB.
If not included, the output gain is unspecified.</p>
<p>Optional. If specified, must be finite.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.OUTPUT_GAIN</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.input_gain_db">
<td><h3 id="DynamicsBandState.input_gain_db" class="add-link hide-from-toc">11</h3></td>
            <td><code>input_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Input (a.k.a. pre) gain value in dB.
If not included, the input gain is unspecified.</p>
<p>Optional. If specified, must be finite.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.INPUT_GAIN</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.level_type">
<td><h3 id="DynamicsBandState.level_type" class="add-link hide-from-toc">12</h3></td>
            <td><code>level_type</code></td>
            <td>
                <code><a class='link' href='#LevelType'>LevelType</a></code>
            </td>
            <td><p>Level type (peak or RMS).
If not included, the level type is unspecified.</p>
<p>Optional.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.LEVEL_TYPE</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.lookahead">
<td><h3 id="DynamicsBandState.lookahead" class="add-link hide-from-toc">13</h3></td>
            <td><code>lookahead</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Look-ahead time.
If not included, the look-ahead time is unspecified.</p>
<p>Optional. If specified, must be non-negative.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.LOOKAHEAD</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
        <tr id="DynamicsBandState.linked_channels">
<td><h3 id="DynamicsBandState.linked_channels" class="add-link hide-from-toc">14</h3></td>
            <td><code>linked_channels</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Linked channels (a.k.a. Stereo linked for 2-channel systems).
If not included, the linked channels option is unspecified.
If true, the dynamics response is applied to all channels.
If false, each channel has its own dynamics response.</p>
<p>Optional.
Disallowed in <code>SetElementState</code> if <code>DynamicsSupportedControls.LINKED_CHANNELS</code> is not set
in <code>supported_controls</code>.</p>
</td>
        </tr>
</table>

### DynamicsElementState  {#DynamicsElementState data-text="DynamicsElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=205)*
<p>State for an <code>Element</code> with <code>type</code> equal to <code>DYNAMICS</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DynamicsElementState.band_states">
<td><h3 id="DynamicsElementState.band_states" class="add-link hide-from-toc">1</h3></td>
            <td><code>band_states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DynamicsBandState'>DynamicsBandState</a>&gt;:64</code>
            </td>
            <td><p>Each id must match an id from <code>Dynamics.bands</code> and ids cannot be repeated.
<code>band_states</code> must have at least one element.
The bands controlled by <code>band_states</code> are determined by each <code>band.id</code>.</p>
<p>Required. Must contain at least one entry.</p>
</td>
        </tr>
</table>

### Element  {#Element data-text="Element"}


*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=113)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Element.id">
<td><h3 id="Element.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#ElementId'>ElementId</a></code>
            </td>
            <td><p>Unique ID for this element. The scope of this id is only within the <code>SignalProcessing</code>
protocol lifespan, i.e. until the channel associated with the protocol is closed.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Element.type">
<td><h3 id="Element.type" class="add-link hide-from-toc">2</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ElementType'>ElementType</a></code>
            </td>
            <td><p>Processing element type.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Element.type_specific">
<td><h3 id="Element.type_specific" class="add-link hide-from-toc">3</h3></td>
            <td><code>type_specific</code></td>
            <td>
                <code><a class='link' href='#TypeSpecificElement'>TypeSpecificElement</a></code>
            </td>
            <td><p>Type-specific parameters for the processing element.</p>
<p>Required for <code>ElementType</code>s DAI_INTERCONNECT, DYNAMICS, EQUALIZER, GAIN, VENDOR_SPECIFIC.
Invalid if specified for elements of type AUTOMATIC_GAIN_CONTROL, AUTOMATIC_GAIN_LIMITER,
CONNECTION_POINT, DELAY, MUTE, RING_BUFFER or SAMPLE_RATE_CONVERSION.</p>
</td>
        </tr>
        <tr id="Element.can_disable">
<td><h3 id="Element.can_disable" class="add-link hide-from-toc">4</h3></td>
            <td><code>can_disable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Can the processing element be disabled via <code>SetElementState</code>.</p>
<h1>Deprecation</h1>
<p>Use <code>can_bypass</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="Element.description">
<td><h3 id="Element.description" class="add-link hide-from-toc">5</h3></td>
            <td><code>description</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>If included, a textual description of the processing element.</p>
<p>Optional. If present, must not be empty.</p>
</td>
        </tr>
        <tr id="Element.can_stop">
<td><h3 id="Element.can_stop" class="add-link hide-from-toc">6</h3></td>
            <td><code>can_stop</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the processing element can be stopped via <code>SetElementState</code>.
If not included or false, the processing element is always started.</p>
<p>Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="Element.can_bypass">
<td><h3 id="Element.can_bypass" class="add-link hide-from-toc">7</h3></td>
            <td><code>can_bypass</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the processing element can be bypassed via <code>SetElementState</code>.
If not included or false, the processing element cannot be bypassed.
By definition, elements of type DAI_INTERCONNECT or RING_BUFFER cannot be bypassed and
must never set this field to true.</p>
<p>Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### ElementState  {#ElementState data-text="ElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=194)*
<p>The current state of an element, as returned from the driver. Note that this table contains
fields that are not present in <code>SettableElementState</code>, since they cannot be changed by clients.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementState.type_specific">
<td><h3 id="ElementState.type_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>type_specific</code></td>
            <td>
                <code><a class='link' href='#TypeSpecificElementState'>TypeSpecificElementState</a></code>
            </td>
            <td><p>Type-specific state parameters for the processing element.</p>
<p>If this processing element is disabled and its type-specific state is provided, then the
type-specific state is only informational (e.g. the state of a stopped element, if it were
to be re-started without also providing additional superceding state information).</p>
<p>Required for DAI_INTERCONNECT, DYNAMICS, EQUALIZER, GAIN and VENDOR_SPECIFIC elements.
Invalid if specified for elements of type AUTOMATIC_GAIN_CONTROL, AUTOMATIC_GAIN_LIMITER,
CONNECTION_POINT, DELAY, MUTE, RING_BUFFER or SAMPLE_RATE_CONVERSION.</p>
</td>
        </tr>
        <tr id="ElementState.enabled">
<td><h3 id="ElementState.enabled" class="add-link hide-from-toc">2</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable/disable state for the processing element.</p>
<h1>Deprecation</h1>
<p>Use <code>bypassed</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="ElementState.latency">
<td><h3 id="ElementState.latency" class="add-link hide-from-toc">3</h3></td>
            <td><code>latency</code></td>
            <td>
                <code><a class='link' href='#Latency'>Latency</a></code>
            </td>
            <td><p>How much latency this element adds, if enabled.</p>
<h1>Deprecation</h1>
<p>Use <code>processing_delay</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="ElementState.vendor_specific_data">
<td><h3 id="ElementState.vendor_specific_data" class="add-link hide-from-toc">4</h3></td>
            <td><code>vendor_specific_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:4096</code>
            </td>
            <td><p>If included, an opaque object of octets for conveying vendor-specific information from the
driver to <code>SignalProcessing</code> clients.</p>
<p>Optional (permitted even if the element's type is not VENDOR_SPECIFIC).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="ElementState.started">
<td><h3 id="ElementState.started" class="add-link hide-from-toc">5</h3></td>
            <td><code>started</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The start/stop state for this processing element.
If true, the hardware associated with the element is started. If false, it is stopped.</p>
<p>If the corresponding <code>Element</code> omitted <code>can_stop</code> or set it to <code>false</code>, then this field
can never be <code>false</code>.</p>
<p>A stopped processing element does not provide its abstracted functionality.
No audio data flows through stopped elements.</p>
<p>Required.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="ElementState.bypassed">
<td><h3 id="ElementState.bypassed" class="add-link hide-from-toc">6</h3></td>
            <td><code>bypassed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The bypass state for this processing element.
If true, the hardware associated with the element is bypassed. If false or missing, the
associated hardware is not bypassed.</p>
<p>By default, processing elements are not bypassed.
If the corresponding <code>Element</code> omitted <code>can_bypass</code> or set it to <code>false</code>, then this field
can never be set to <code>true</code>.</p>
<p>A bypassed element does not affect the flow of audio through the topology.
Audio flows through a bypassed element, unchanged.</p>
<p>Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="ElementState.turn_on_delay">
<td><h3 id="ElementState.turn_on_delay" class="add-link hide-from-toc">7</h3></td>
            <td><code>turn_on_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>If included, the driver's best estimate of the amount of time it takes the element's
hardware to enter a fully operational mode after <code>started</code> has changed from false to true.
Hardware may require some duration to reach a fully operational mode after changing its
power state, for example.</p>
<p>If <code>turn_on_delay</code> is not taken into account, then an audio stream's initial frames might
be lost while audio elements are powering up.
If not included, <code>turn_on_delay</code> is unknown.</p>
<p>Optional. If specified, must be non-negative.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="ElementState.turn_off_delay">
<td><h3 id="ElementState.turn_off_delay" class="add-link hide-from-toc">8</h3></td>
            <td><code>turn_off_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>If included, the driver's best estimate of the amount of time it takes the element's
hardware to enter a fully disabled mode after <code>started</code> has changed from true to false.
Hardware may require some duration to get into a fully stopped state after a change in
power state, for example.</p>
<p>If <code>turn_off_delay</code> is not taken into account, more frames will be emitted/captured than a
client might expect, while audio elements are powering down.
If not included, <code>turn_off_delay</code> is unknown.</p>
<p>Optional. If specified, must be non-negative.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="ElementState.processing_delay">
<td><h3 id="ElementState.processing_delay" class="add-link hide-from-toc">9</h3></td>
            <td><code>processing_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>If included, the driver's best estimate of the delay added by this processing element,
as it is currently configured  (including <code>bypassed</code> state).</p>
<p>This value should be taken into account by timing-sensitive clients, when determining the
requirements for (playback) minimum lead time and minimum capture delay.</p>
<p>For an element of type <code>RING_BUFFER</code>, this delay should not include the inherent delay
added by the temporary buffering needed to copy data in and out of a ring buffer, which
is contained in the <code>RingBufferProperties</code> field <code>driver_transfer_bytes</code>.</p>
<p>Optional. If specified, must be non-negative.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### Endpoint  {#Endpoint data-text="Endpoint"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=56)*
<p>Parameters for an <code>Element</code> with <code>type</code> equal to <code>ENDPOINT</code>.</p>
<h1>Deprecation</h1>
<p>Use <code>DaiInterconnect</code> and <code>ElementType</code> <code>DAI_INTERCONNECT</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Endpoint.type">
<td><h3 id="Endpoint.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#EndpointType'>EndpointType</a></code>
            </td>
            <td><p>Specifies what the endpoint represents.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Endpoint.plug_detect_capabilities">
<td><h3 id="Endpoint.plug_detect_capabilities" class="add-link hide-from-toc">2</h3></td>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>Plug Detect Capabilities.
Required.</p>
</td>
        </tr>
</table>

### EndpointElementState  {#EndpointElementState data-text="EndpointElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=73)*
<p>State for an <code>Element</code> with <code>type</code> equal to <code>ENDPOINT</code>.</p>
<h1>Deprecation</h1>
<p>Use <code>DaiInterconnectElementState</code> and <code>ElementType</code> <code>DAI_INTERCONNECT</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EndpointElementState.plug_state">
<td><h3 id="EndpointElementState.plug_state" class="add-link hide-from-toc">1</h3></td>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
            <td><p>If included the plug detect state for this endpoint.</p>
<p>Required for servers.</p>
</td>
        </tr>
</table>

### Equalizer  {#Equalizer data-text="Equalizer"}


*Defined in [fuchsia.hardware.audio.signalprocessing/equalizer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=66)*
<p>Parameters for a <code>Element</code> with <code>type</code> equal to <code>EQUALIZER</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Equalizer.bands">
<td><h3 id="Equalizer.bands" class="add-link hide-from-toc">1</h3></td>
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EqualizerBand'>EqualizerBand</a>&gt;:64</code>
            </td>
            <td><p>Equalizers in this protocol are built by a number of bands, each specifying a number of
parameters here and in <code>EqualizerElementState</code> that can be changed with <code>SetElementState</code>.
The number of elements of the <code>bands</code> vector determines the number of bands
supported by this processing element.</p>
<p>Required. Must contain at least one entry.</p>
</td>
        </tr>
        <tr id="Equalizer.supported_controls">
<td><h3 id="Equalizer.supported_controls" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_controls</code></td>
            <td>
                <code><a class='link' href='#EqualizerSupportedControls'>EqualizerSupportedControls</a></code>
            </td>
            <td><p>The controls supported by this equalizer (i.e. that can be changed via <code>SetElementState</code>).</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="Equalizer.can_disable_bands">
<td><h3 id="Equalizer.can_disable_bands" class="add-link hide-from-toc">3</h3></td>
            <td><code>can_disable_bands</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If included and true, individual bands can be disabled via <code>SetElementState</code>.
If not included or false, bands are always enabled.
For EQ bands to be functional, the enclosing equalizer processing element must also be
started and not bypassed.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="Equalizer.min_frequency">
<td><h3 id="Equalizer.min_frequency" class="add-link hide-from-toc">4</h3></td>
            <td><code>min_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum frequency for all bands, in Hz.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Equalizer.max_frequency">
<td><h3 id="Equalizer.max_frequency" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frequency for all bands, in Hz.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Equalizer.max_q">
<td><h3 id="Equalizer.max_q" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_q</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum quality factor, usually denoted by &quot;Q&quot;, for all bands.
This indicates how narrow the frequency transition is. Higher Q values imply narrower
notches/peaks and steeper cuts/shelves. Must be positive.</p>
<p>Optional. If specified, must be finite.</p>
</td>
        </tr>
        <tr id="Equalizer.min_gain_db">
<td><h3 id="Equalizer.min_gain_db" class="add-link hide-from-toc">7</h3></td>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in dB.</p>
<p>Required, if <code>supported_controls</code> is present and includes <code>SUPPORTS_TYPE_PEAK</code>,
<code>SUPPORTS_TYPE_LOW_SHELF</code> or <code>SUPPORTS_TYPE_HIGH_SHELF</code>. Must be finite.
Disallowed, otherwise.</p>
</td>
        </tr>
        <tr id="Equalizer.max_gain_db">
<td><h3 id="Equalizer.max_gain_db" class="add-link hide-from-toc">8</h3></td>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in dB.</p>
<p>Required, if <code>supported_controls</code> is present and includes <code>SUPPORTS_TYPE_PEAK</code>,
<code>SUPPORTS_TYPE_LOW_SHELF</code> or <code>SUPPORTS_TYPE_HIGH_SHELF</code>. Must be finite.
Disallowed, otherwise.</p>
</td>
        </tr>
</table>

### EqualizerBand  {#EqualizerBand data-text="EqualizerBand"}


*Defined in [fuchsia.hardware.audio.signalprocessing/equalizer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=30)*
<p>Parameters for an equalizer Band.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerBand.id">
<td><h3 id="EqualizerBand.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for this band. Must only be unique within the corresponding <code>Element</code>.
Only valid until the channel associated with the <code>SignalProcessing</code> protocol is closed.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### EqualizerBandState  {#EqualizerBandState data-text="EqualizerBandState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/equalizer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=121)*
<p>State for a single band within a <code>Element</code> with <code>type</code> equal to <code>EQUALIZER</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerBandState.id">
<td><h3 id="EqualizerBandState.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID for the band. Must match one of the <code>id</code>s specified in <code>Equalizer</code> <code>bands</code>.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.type">
<td><h3 id="EqualizerBandState.type" class="add-link hide-from-toc">2</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#EqualizerBandType'>EqualizerBandType</a></code>
            </td>
            <td><p>Type of band.</p>
<p>Required.
If this is a call to <code>SetElementState</code>, then the corresponding <code>SUPPORTS_TYPE_...</code>
<code>EqualizerSupportedControls</code> bit for <code>type</code> must be set in <code>Element.supported_controls</code>.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.frequency">
<td><h3 id="EqualizerBandState.frequency" class="add-link hide-from-toc">3</h3></td>
            <td><code>frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Center frequency for the band.</p>
<p>Required.
If this is a call to <code>SetElementState</code> and represents a change in this band's frequency,
then <code>CAN_CONTROL_FREQUENCY</code> must be set in <code>Element.supported_controls</code>.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.q">
<td><h3 id="EqualizerBandState.q" class="add-link hide-from-toc">4</h3></td>
            <td><code>q</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Quality factor, usually denoted as &quot;Q&quot;.
Indicates how narrow the frequency transition is. Higher Q values imply narrower
notches/peaks and steeper cuts/shelves. Must be positive.</p>
<p>Optional.
If used in <code>SetElementState</code> and represents a change in this band's q, then <code>CAN_CONTROL_Q</code>
must be set in  <code>Element.supported_controls</code>. Must be finite.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.gain_db">
<td><h3 id="EqualizerBandState.gain_db" class="add-link hide-from-toc">5</h3></td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain in dB.</p>
<p>Required, for <code>EqualizerBandType</code> of <code>PEAK</code>, <code>LOW_SHELF</code> and <code>HIGH_SHELF</code>. Must be finite.
Disallowed, for <code>EqualizerBandType</code> of <code>NOTCH</code>, <code>LOW_CUT</code> and <code>HIGH_CUT</code>.</p>
</td>
        </tr>
        <tr id="EqualizerBandState.enabled">
<td><h3 id="EqualizerBandState.enabled" class="add-link hide-from-toc">6</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable/disable the band.
If disabled, audio still flows through the equalizer but this band has no effect.</p>
<p>If absent in the return value from <code>WatchElementState</code>, the band is enabled.
If omitted in a <code>SetElementState</code> call, the band's enable/disable state is unchanged.</p>
<p>Bypassing the entire enclosing processing element (by setting <code>ElementState.bypassed</code> to
true) does not change this field's value, although for an equalizer band to be functional,
its enclosing equalizer processing element must be both started and not bypassed.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### EqualizerElementState  {#EqualizerElementState data-text="EqualizerElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/equalizer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=171)*
<p>State for a <code>Element</code> with <code>type</code> equal to <code>EQUALIZER</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EqualizerElementState.bands_state">
<td><h3 id="EqualizerElementState.bands_state" class="add-link hide-from-toc">1</h3></td>
            <td><code>bands_state</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EqualizerBandState'>EqualizerBandState</a>&gt;:64</code>
            </td>
            <td><p>The states of the bands in this equalizer processing element.</p>
<h1>Deprecation</h1>
<p>Use <code>band_states</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="EqualizerElementState.band_states">
<td><h3 id="EqualizerElementState.band_states" class="add-link hide-from-toc">2</h3></td>
            <td><code>band_states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EqualizerBandState'>EqualizerBandState</a>&gt;:64</code>
            </td>
            <td><p>The states of the bands in this equalizer processing element.</p>
<p>The number of elements of the <code>band_states</code> vector must be equal or smaller than the
number of elements of the <code>bands</code> returned in returned in the corresponding
<code>Equalizer</code>. <code>band_states</code> must have at least one element.
The bands controlled by <code>band_states</code> are determined by each <code>band.id</code>.</p>
<p>Required. Must contain at least one entry.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### Gain  {#Gain data-text="Gain"}


*Defined in [fuchsia.hardware.audio.signalprocessing/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/gain.fidl;l=28)*
<p>Parameters for an <code>Element</code> with <code>type</code> equal to <code>GAIN</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Gain.type">
<td><h3 id="Gain.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#GainType'>GainType</a></code>
            </td>
            <td><p>Specifies what the numbers for gain represent, e.g. a percentage.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Gain.domain">
<td><h3 id="Gain.domain" class="add-link hide-from-toc">2</h3></td>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#GainDomain'>GainDomain</a></code>
            </td>
            <td><p>If included, the gain is applied in the specified <code>GainDomain</code>.
If not included, the gain domain is unspecified.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="Gain.min_gain">
<td><h3 id="Gain.min_gain" class="add-link hide-from-toc">3</h3></td>
            <td><code>min_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in <code>GainType</code> format.</p>
<p>Required. Must be finite.</p>
</td>
        </tr>
        <tr id="Gain.max_gain">
<td><h3 id="Gain.max_gain" class="add-link hide-from-toc">4</h3></td>
            <td><code>max_gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in <code>GainType</code> format.</p>
<p>Required. Must be finite.</p>
</td>
        </tr>
        <tr id="Gain.min_gain_step">
<td><h3 id="Gain.min_gain_step" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_gain_step</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain step in <code>GainType</code> format, this value must not be negative, but may be zero to
convey an effectively continuous range of values. Must not exceed <code>max_gain</code> - <code>min_gain</code>.
The actual gain set may be queried by the client with a <code>WatchElementState</code> call.</p>
<p>Required. Must be finite.</p>
</td>
        </tr>
</table>

### GainElementState  {#GainElementState data-text="GainElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/gain.fidl;l=59)*
<p>State for an <code>Element</code> with <code>type</code> equal to <code>GAIN</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainElementState.gain">
<td><h3 id="GainElementState.gain" class="add-link hide-from-toc">1</h3></td>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Current gain in <code>GainType</code> format.</p>
<p>Required. Must be finite.</p>
</td>
        </tr>
</table>

### PlugState  {#PlugState data-text="PlugState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dai_interconnect.fidl;l=11)*
<p>Plug state for the interconnect.
If the driver reports a <code>plug_detect_capabilities</code> equal to HARDWIRED, then the driver should
respond to <code>WatchElementState</code> only the first time it is called for a given interconnect, with
<code>plugged</code> set to true and <code>plug_state_time</code> set to time '0'.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PlugState.plugged">
<td><h3 id="PlugState.plugged" class="add-link hide-from-toc">1</h3></td>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the interconnect is currently plugged in.</p>
<p>Required</p>
</td>
        </tr>
        <tr id="PlugState.plug_state_time">
<td><h3 id="PlugState.plug_state_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>plug_state_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Indicates when the current <code>plugged</code> state was set, using <code>ZX_CLOCK_MONOTONIC</code>.
Cannot be negative.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### SettableElementState  {#SettableElementState data-text="SettableElementState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=319)*
<p>Processing element state that can be set by clients.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SettableElementState.type_specific">
<td><h3 id="SettableElementState.type_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>type_specific</code></td>
            <td>
                <code><a class='link' href='#SettableTypeSpecificElementState'>SettableTypeSpecificElementState</a></code>
            </td>
            <td><p>Type-specific element-state parameters that can be set by clients.</p>
<p>If an element is disabled, changes in this field (and all others in SettableElementState)
are purely informational and take no effect until the element is enabled.</p>
<p>If not set, then the element's previous <code>type_specific</code> state is preserved.</p>
<p>Optional for DYNAMICS, EQUALIZER, GAIN and VENDOR_SPECIFIC types.
Invalid if specified for AUTOMATIC_GAIN_CONTROL, AUTOMATIC_GAIN_LIMITER, CONNECTION_POINT,
DAI_INTERCONNECT, DELAY, MUTE, RING_BUFFER or SAMPLE_RATE_CONVERSION elements.</p>
</td>
        </tr>
        <tr id="SettableElementState.vendor_specific_data">
<td><h3 id="SettableElementState.vendor_specific_data" class="add-link hide-from-toc">2</h3></td>
            <td><code>vendor_specific_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:4096</code>
            </td>
            <td><p>If included, an opaque object of octets for conveying vendor-specific information from
a client to the audio driver.
This can be used with any element type, not just VENDOR_SPECIFIC elements.</p>
<p>Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="SettableElementState.started">
<td><h3 id="SettableElementState.started" class="add-link hide-from-toc">3</h3></td>
            <td><code>started</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to start or stop this processing element.
A stopped processing element does not provide its abstracted functionality.
Specifically, no audio data flows through a stopped element.</p>
<p>If the corresponding <code>Element</code> returned <code>can_stop</code> equals to <code>false</code>, then this field must
not be set to <code>false</code> -- <code>SetElementState</code> will return ZX_ERR_INVALID_ARGS in that case.
If not set, then the element's previous <code>started</code> state will be unchanged.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SettableElementState.bypassed">
<td><h3 id="SettableElementState.bypassed" class="add-link hide-from-toc">4</h3></td>
            <td><code>bypassed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to bypass this processing element.
A bypassed element does not affect the flow of audio through the topology.
Specifically, audio flows through a bypassed element, without change.</p>
<p>If the corresponding <code>Element</code> omits <code>can_bypass</code> or sets it to <code>false</code>, then this field
must not be set to <code>true</code>. If this occurs, <code>SetElementState</code> will fail and return error
<code>ZX_ERR_INVALID_ARGS</code>.
If not set, then the element's previous <code>bypassed</code> state will be unchanged.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### Topology  {#Topology data-text="Topology"}


*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=373)*
<p>A <code>Topology</code> specifies how processing elements are arranged within the hardware.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Topology.id">
<td><h3 id="Topology.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#TopologyId'>TopologyId</a></code>
            </td>
            <td><p>Unique ID for this topology. The scope of this id is only within the <code>SignalProcessing</code>
protocol lifespan, i.e. until the channel associated with the protocol is closed.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Topology.processing_elements_edge_pairs">
<td><h3 id="Topology.processing_elements_edge_pairs" class="add-link hide-from-toc">2</h3></td>
            <td><code>processing_elements_edge_pairs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EdgePair'>EdgePair</a>&gt;:64</code>
            </td>
            <td><p>Vector of processing elements edge pairs that specify connections between elements.
Processing elements are connected by edge pairs, to form multi-element pipelines.
A Topology can contain more than one distinct pipeline: the Topology need not be a single
interconnected sequence (e.g. Topology  A-&gt;B-&gt;C  D-&gt;E-&gt;F  is valid).</p>
<p>To define multiple possible configurations where one possibility can be selected by the
client, return multiple <code>Topology</code> entries in <code>GetTopologies</code>.</p>
<p>If a device does support multiple Topology entries, then each specific Topology is not
required to include every Element. However, every element must be included in at least one
Topology.</p>
<p>Within each Topology, every sequence of connected elements must begin with an element
of type DAI_INTERCONNECT or RING_BUFFER, and must end with an element of type
DAI_INTERCONNECT or RING_BUFFER.</p>
<p>An DAI_INTERCONNECT element is permitted to be the endpoint for an element sequence, but a
RING_BUFFER is required to be one. If a certain RING_BUFFER element is listed in an EdgeList
entry as a <code>processing_element_id_from</code>, then within that Topology it must not be listed in
any EdgeList entry as a <code>processing_element_id_to</code> (and vice versa).</p>
<p>Required. Must contain at least one entry.</p>
</td>
        </tr>
</table>

### VendorSpecific  {#VendorSpecific data-text="VendorSpecific"}


*Defined in [fuchsia.hardware.audio.signalprocessing/vendor_specific.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/vendor_specific.fidl;l=7)*
<p>Parameters for an <code>Element</code> with <code>type</code> equal to <code>VENDOR_SPECIFIC</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### VendorSpecificState  {#VendorSpecificState data-text="VendorSpecificState"}


*Defined in [fuchsia.hardware.audio.signalprocessing/vendor_specific.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/vendor_specific.fidl;l=10)*
<p>State for an <code>Element</code> with <code>type</code> equal to <code>VENDOR_SPECIFIC</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>


## **UNIONS**

### Latency [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Latency data-text="Latency"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=105)*
<h1>Deprecation</h1>
<p>Use <code>processing_delay</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Latency.latency_time">
<td><h3 id="Latency.latency_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>latency_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Latency added to the pipeline as a zx.Duration.</p>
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

### Reader_GetElements_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reader_GetElements_Result data-text="Reader_GetElements_Result"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=487)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reader_GetElements_Result.response">
<td><h3 id="Reader_GetElements_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reader_GetElements_Response'>Reader_GetElements_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reader_GetElements_Result.err">
<td><h3 id="Reader_GetElements_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Reader_GetTopologies_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reader_GetTopologies_Result data-text="Reader_GetTopologies_Result"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=517)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reader_GetTopologies_Result.response">
<td><h3 id="Reader_GetTopologies_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reader_GetTopologies_Response'>Reader_GetTopologies_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reader_GetTopologies_Result.err">
<td><h3 id="Reader_GetTopologies_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Reader_WatchTopology_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reader_WatchTopology_Result data-text="Reader_WatchTopology_Result"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=529)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reader_WatchTopology_Result.response">
<td><h3 id="Reader_WatchTopology_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reader_WatchTopology_Response'>Reader_WatchTopology_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reader_WatchTopology_Result.framework_err">
<td><h3 id="Reader_WatchTopology_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SettableTypeSpecificElementState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SettableTypeSpecificElementState data-text="SettableTypeSpecificElementState"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=303)*
<p>Type-specific processing element state that can be set by clients.
The type of processing element control is defined by the type of parameters provided in this
union. This type-specific variant must match the <code>ElementType</code> entry in the corresponding
<code>Element</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SettableTypeSpecificElementState.vendor_specific">
<td><h3 id="SettableTypeSpecificElementState.vendor_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_specific</code></td>
            <td>
                <code><a class='link' href='#VendorSpecificState'>VendorSpecificState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SettableTypeSpecificElementState.gain">
<td><h3 id="SettableTypeSpecificElementState.gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain</code></td>
            <td>
                <code><a class='link' href='#GainElementState'>GainElementState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SettableTypeSpecificElementState.equalizer">
<td><h3 id="SettableTypeSpecificElementState.equalizer" class="add-link hide-from-toc">3</h3></td>
            <td><code>equalizer</code></td>
            <td>
                <code><a class='link' href='#EqualizerElementState'>EqualizerElementState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SettableTypeSpecificElementState.dynamics">
<td><h3 id="SettableTypeSpecificElementState.dynamics" class="add-link hide-from-toc">4</h3></td>
            <td><code>dynamics</code></td>
            <td>
                <code><a class='link' href='#DynamicsElementState'>DynamicsElementState</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalProcessing_SetElementState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SignalProcessing_SetElementState_Result data-text="SignalProcessing_SetElementState_Result"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=476)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalProcessing_SetElementState_Result.response">
<td><h3 id="SignalProcessing_SetElementState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SignalProcessing_SetElementState_Response'>SignalProcessing_SetElementState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SignalProcessing_SetElementState_Result.err">
<td><h3 id="SignalProcessing_SetElementState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalProcessing_SetTopology_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SignalProcessing_SetTopology_Result data-text="SignalProcessing_SetTopology_Result"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=430)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TypeSpecificElement [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TypeSpecificElement data-text="TypeSpecificElement"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=74)*
<p>Type-specific Parameters for an <code>Element</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TypeSpecificElement.vendor_specific">
<td><h3 id="TypeSpecificElement.vendor_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_specific</code></td>
            <td>
                <code><a class='link' href='#VendorSpecific'>VendorSpecific</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElement.gain">
<td><h3 id="TypeSpecificElement.gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain</code></td>
            <td>
                <code><a class='link' href='#Gain'>Gain</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElement.equalizer">
<td><h3 id="TypeSpecificElement.equalizer" class="add-link hide-from-toc">3</h3></td>
            <td><code>equalizer</code></td>
            <td>
                <code><a class='link' href='#Equalizer'>Equalizer</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElement.dynamics">
<td><h3 id="TypeSpecificElement.dynamics" class="add-link hide-from-toc">4</h3></td>
            <td><code>dynamics</code></td>
            <td>
                <code><a class='link' href='#Dynamics'>Dynamics</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElement.endpoint">
<td><h3 id="TypeSpecificElement.endpoint" class="add-link hide-from-toc">5</h3></td>
            <td><code>endpoint</code></td>
            <td>
                <code><a class='link' href='#Endpoint'>Endpoint</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="TypeSpecificElement.dai_interconnect">
<td><h3 id="TypeSpecificElement.dai_interconnect" class="add-link hide-from-toc">6</h3></td>
            <td><code>dai_interconnect</code></td>
            <td>
                <code><a class='link' href='#DaiInterconnect'>DaiInterconnect</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### TypeSpecificElementState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TypeSpecificElementState data-text="TypeSpecificElementState"}
*Defined in [fuchsia.hardware.audio.signalprocessing/signal_processing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=166)*
<p>Type-specific processing element state, as returned from the driver.
The type of processing element control is defined by the type of parameters provided in this
union. This type-specific variant must match the <code>ElementType</code> entry in the corresponding
<code>Element</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TypeSpecificElementState.vendor_specific">
<td><h3 id="TypeSpecificElementState.vendor_specific" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_specific</code></td>
            <td>
                <code><a class='link' href='#VendorSpecificState'>VendorSpecificState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElementState.gain">
<td><h3 id="TypeSpecificElementState.gain" class="add-link hide-from-toc">2</h3></td>
            <td><code>gain</code></td>
            <td>
                <code><a class='link' href='#GainElementState'>GainElementState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElementState.equalizer">
<td><h3 id="TypeSpecificElementState.equalizer" class="add-link hide-from-toc">3</h3></td>
            <td><code>equalizer</code></td>
            <td>
                <code><a class='link' href='#EqualizerElementState'>EqualizerElementState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElementState.dynamics">
<td><h3 id="TypeSpecificElementState.dynamics" class="add-link hide-from-toc">4</h3></td>
            <td><code>dynamics</code></td>
            <td>
                <code><a class='link' href='#DynamicsElementState'>DynamicsElementState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TypeSpecificElementState.endpoint">
<td><h3 id="TypeSpecificElementState.endpoint" class="add-link hide-from-toc">5</h3></td>
            <td><code>endpoint</code></td>
            <td>
                <code><a class='link' href='#EndpointElementState'>EndpointElementState</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="TypeSpecificElementState.dai_interconnect">
<td><h3 id="TypeSpecificElementState.dai_interconnect" class="add-link hide-from-toc">6</h3></td>
            <td><code>dai_interconnect</code></td>
            <td>
                <code><a class='link' href='#DaiInterconnectElementState'>DaiInterconnectElementState</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>


## **BITS**

### DynamicsSupportedControls [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DynamicsSupportedControls data-text="DynamicsSupportedControls"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/dynamics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=41)*
<p>Supported controls for <code>Dynamics</code>.
If included, each bit representing a parameter of the dynamics processing bands can be changed
with <code>SetElementState</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DynamicsSupportedControls.KNEE_WIDTH">
<td><h3 id="DynamicsSupportedControls.KNEE_WIDTH" class="add-link hide-from-toc">KNEE_WIDTH</h3></td>
            <td>1</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>knee_width_db</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.ATTACK">
<td><h3 id="DynamicsSupportedControls.ATTACK" class="add-link hide-from-toc">ATTACK</h3></td>
            <td>2</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>attack</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.RELEASE">
<td><h3 id="DynamicsSupportedControls.RELEASE" class="add-link hide-from-toc">RELEASE</h3></td>
            <td>4</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>release</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.OUTPUT_GAIN">
<td><h3 id="DynamicsSupportedControls.OUTPUT_GAIN" class="add-link hide-from-toc">OUTPUT_GAIN</h3></td>
            <td>8</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>output_gain_db</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.INPUT_GAIN">
<td><h3 id="DynamicsSupportedControls.INPUT_GAIN" class="add-link hide-from-toc">INPUT_GAIN</h3></td>
            <td>16</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>input_gain_db</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.LOOKAHEAD">
<td><h3 id="DynamicsSupportedControls.LOOKAHEAD" class="add-link hide-from-toc">LOOKAHEAD</h3></td>
            <td>32</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>lookahead</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.LEVEL_TYPE">
<td><h3 id="DynamicsSupportedControls.LEVEL_TYPE" class="add-link hide-from-toc">LEVEL_TYPE</h3></td>
            <td>64</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>level_type</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.LINKED_CHANNELS">
<td><h3 id="DynamicsSupportedControls.LINKED_CHANNELS" class="add-link hide-from-toc">LINKED_CHANNELS</h3></td>
            <td>128</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>linked_channels</code> parameter.</p>
</td>
        </tr>
        <tr id="DynamicsSupportedControls.THRESHOLD_TYPE">
<td><h3 id="DynamicsSupportedControls.THRESHOLD_TYPE" class="add-link hide-from-toc">THRESHOLD_TYPE</h3></td>
            <td>256</td>
            <td><p>If set, <code>SetElementState</code> can change a dynamics band's <code>threshold_type</code> parameter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### EqualizerSupportedControls [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EqualizerSupportedControls data-text="EqualizerSupportedControls"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.audio.signalprocessing/equalizer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=39)*
<p>Equalizer supported controls specified in <code>Equalizer</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EqualizerSupportedControls.CAN_CONTROL_FREQUENCY">
<td><h3 id="EqualizerSupportedControls.CAN_CONTROL_FREQUENCY" class="add-link hide-from-toc">CAN_CONTROL_FREQUENCY</h3></td>
            <td>1</td>
            <td><p>If set, <code>SetElementState</code> can change an equalizer band's <code>frequency</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.CAN_CONTROL_Q">
<td><h3 id="EqualizerSupportedControls.CAN_CONTROL_Q" class="add-link hide-from-toc">CAN_CONTROL_Q</h3></td>
            <td>2</td>
            <td><p>If set, <code>SetElementState</code> can change an equalizer band's <code>q</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_PEAK">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_PEAK" class="add-link hide-from-toc">SUPPORTS_TYPE_PEAK</h3></td>
            <td>4</td>
            <td><p>If set, <code>SetElementState</code> can change a band's <code>type</code> to <code>EqualizerBandType.PEAK</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_NOTCH">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_NOTCH" class="add-link hide-from-toc">SUPPORTS_TYPE_NOTCH</h3></td>
            <td>8</td>
            <td><p>If set, <code>SetElementState</code> can change a band's <code>type</code> to <code>EqualizerBandType.NOTCH</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_CUT">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_CUT" class="add-link hide-from-toc">SUPPORTS_TYPE_LOW_CUT</h3></td>
            <td>16</td>
            <td><p>If set, <code>SetElementState</code> can change a band's <code>type</code> to <code>EqualizerBandType.LOW_CUT</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_CUT">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_CUT" class="add-link hide-from-toc">SUPPORTS_TYPE_HIGH_CUT</h3></td>
            <td>32</td>
            <td><p>If set, <code>SetElementState</code> can change a band's <code>type</code> to <code>EqualizerBandType.HIGH_CUT</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_SHELF">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_LOW_SHELF" class="add-link hide-from-toc">SUPPORTS_TYPE_LOW_SHELF</h3></td>
            <td>64</td>
            <td><p>If set, <code>SetElementState</code> can change a band's <code>type</code> <code>EqualizerBandType.LOW_SHELF</code>.</p>
</td>
        </tr>
        <tr id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_SHELF">
<td><h3 id="EqualizerSupportedControls.SUPPORTS_TYPE_HIGH_SHELF" class="add-link hide-from-toc">SUPPORTS_TYPE_HIGH_SHELF</h3></td>
            <td>128</td>
            <td><p>If set, <code>SetElementState</code> can change a band's <code>type</code> to <code>EqualizerBandType.HIGH_SHELF</code>.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BYTES_ELEMENT_VENDOR_SPECIFIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=18">MAX_BYTES_ELEMENT_VENDOR_SPECIFIC</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_DYNAMICS_BANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/dynamics.fidl;l=8">MAX_COUNT_DYNAMICS_BANDS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_EQUALIZER_BANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/equalizer.fidl;l=6">MAX_COUNT_EQUALIZER_BANDS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_PROCESSING_ELEMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=13">MAX_COUNT_PROCESSING_ELEMENTS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_PROCESSING_ELEMENTS_EDGE_PAIRS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=15">MAX_COUNT_PROCESSING_ELEMENTS_EDGE_PAIRS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COUNT_TOPOLOGIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=14">MAX_COUNT_TOPOLOGIES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=16">MAX_STRING_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ElementId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=10">ElementId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="TopologyId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/signal_processing.fidl;l=11">TopologyId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### ConnectorService {#ConnectorService data-text="ConnectorService"}

*Defined in [fuchsia.hardware.audio.signalprocessing/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/connector.fidl;l=25)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.audio.signalprocessing/connector.fidl;l=26">connector</a></td>
            <td>
                <code>fuchsia.hardware.audio.signalprocessing/Connector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
