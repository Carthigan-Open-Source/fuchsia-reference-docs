<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.qualcomm.router

<p>QRTR related APIs for QRTR clients and servers.</p>
<p>Provides APIs for drivers wishing to communicate to the remote QRTR nodes
as clients.
Provides APIs for QRTR transport layer driver to connect to QRTR driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## QrtrClientConnection {#QrtrClientConnection}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=53)*
<p>The connection used between a QRTR client and the QRTR driver.</p>


### CloseConnection {#QrtrClientConnection.CloseConnection}

<p>Close the connection.</p>
<p>Server end drops its end of the channel after replying. This can be
used for synchronous resource release.</p>



#### Request {#QrtrClientConnection.CloseConnection_Request}

&lt;EMPTY&gt;


#### Response {#QrtrClientConnection.CloseConnection_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_CloseConnection_Result'>QrtrClientConnection_CloseConnection_Result</a></code>
            </td>
        </tr>
</table>

### GetNodeId {#QrtrClientConnection.GetNodeId}

<p>Retrieves the node id of AP.</p>



#### Request {#QrtrClientConnection.GetNodeId_Request}

&lt;EMPTY&gt;


#### Response {#QrtrClientConnection.GetNodeId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_GetNodeId_Result'>QrtrClientConnection_GetNodeId_Result</a></code>
            </td>
        </tr>
</table>

### GetPortId {#QrtrClientConnection.GetPortId}

<p>Retrieves the port id.</p>



#### Request {#QrtrClientConnection.GetPortId_Request}

&lt;EMPTY&gt;


#### Response {#QrtrClientConnection.GetPortId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_GetPortId_Result'>QrtrClientConnection_GetPortId_Result</a></code>
            </td>
        </tr>
</table>

### GetSignals {#QrtrClientConnection.GetSignals}

<p>Retrieves the signals eventpair.</p>
<ul>
<li>response <code>signals</code> an eventpair that is signalled with
<code>SIGNAL_READABLE</code> and <code>SIGNAL_WRITABLE</code> when
read and write buffers are available, respectively.</li>
</ul>



#### Request {#QrtrClientConnection.GetSignals_Request}

&lt;EMPTY&gt;


#### Response {#QrtrClientConnection.GetSignals_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_GetSignals_Result'>QrtrClientConnection_GetSignals_Result</a></code>
            </td>
        </tr>
</table>

### Read {#QrtrClientConnection.Read}

<p>Reads a QRTR frame via the connection.</p>
<p>Only one read request can be performed at a time.</p>
<ul>
<li><code>src_node_id</code>: Source node ID of the QRTR frame.</li>
<li><code>src_port</code>: Source port of the QRTR frame.</li>
<li><code>data</code>: QRTR payload.</li>
</ul>
<ul>
<li>Errors:
<ul>
<li><code>WOULD_BLOCK</code>: Cannot read; should wait in non-blocking mode.</li>
<li><code>ALREADY_PENDING</code>: More than one read operation is pending in blocking mode.</li>
<li><code>INTERNAL_ERROR</code>: Unexpected QRTR error.</li>
</ul>
</li>
</ul>



#### Request {#QrtrClientConnection.Read_Request}

&lt;EMPTY&gt;


#### Response {#QrtrClientConnection.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_Read_Result'>QrtrClientConnection_Read_Result</a></code>
            </td>
        </tr>
</table>

### Write {#QrtrClientConnection.Write}

<p>Writes a QRTR frame.</p>
<p>Only one write request can be performed at a time.</p>
<ul>
<li>Errors:
<ul>
<li><code>WOULD_BLOCK</code>: Cannot write; should wait in non-blocking mode.</li>
<li><code>ALREADY_PENDING</code>: More than one write operation is pending in blocking mode.</li>
<li><code>REMOTE_NODE_UNAVAILABLE</code>: Target node unavailable.</li>
<li><code>INTERNAL_ERROR</code>: Unexpected QRTR error.</li>
</ul>
</li>
</ul>



#### Request {#QrtrClientConnection.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dst_node_id</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dst_port</code></td>
            <td>
                <code><a class='link' href='#PortId'>PortId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#QrtrClientConnection.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_Write_Result'>QrtrClientConnection_Write_Result</a></code>
            </td>
        </tr>
</table>

## QrtrConnector {#QrtrConnector}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=126)*
<p>Vends client connections with no access constraints in QRTR.</p>


### GetConnection {#QrtrConnector.GetConnection}

<p>Gets a new connection from QRTR.</p>
<p>If <code>port</code> is specificed in options, creates a connection with target
port. Otherwise, assigns a random port for the connection.</p>
<ul>
<li>Errors:
<ul>
<li><code>INTERNAL_ERROR</code>: Unexpected QRTR error.</li>
<li><code>INVALID_ARGS</code>: Invalid arguments in <code>ConnectionOptions</code>.</li>
<li><code>NO_RESOURCES</code>: No non-reserved port available.</li>
<li><code>ALREADY_BOUND</code>: Specified port in <code>ConnectionOptions</code> is in use.</li>
</ul>
</li>
</ul>



#### Request {#QrtrConnector.GetConnection_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>proxy</code></td>
            <td>
                <code>server_end:<a class='link' href='#QrtrClientConnection'>QrtrClientConnection</a></code>
            </td>
        </tr>
</table>


#### Response {#QrtrConnector.GetConnection_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrConnector_GetConnection_Result'>QrtrConnector_GetConnection_Result</a></code>
            </td>
        </tr>
</table>

## QrtrTransportChannel {#QrtrTransportChannel}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=147)*
<p>The channel for a transport driver that communicates with the remote
processor and the QRTR driver.</p>
<p>Every message is preambled by a QRTR header, consult the appropriate
specification for format.</p>


### Read {#QrtrTransportChannel.Read}

<p>Reads a QRTR frame from a transport driver.</p>
<p>Blocks until an inbound frame is ready to be consumed.
Only one read request can be performed at a time.</p>
<ul>
<li><code>data</code>: QRTR frame.</li>
</ul>
<ul>
<li>Errors:
<ul>
<li><code>ALREADY_PENDING</code>: More than one read operation is pending.</li>
<li><code>INTERNAL_ERROR</code>: Unexpected QRTR error.</li>
</ul>
</li>
</ul>



#### Request {#QrtrTransportChannel.Read_Request}

&lt;EMPTY&gt;


#### Response {#QrtrTransportChannel.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrTransportChannel_Read_Result'>QrtrTransportChannel_Read_Result</a></code>
            </td>
        </tr>
</table>

### Write {#QrtrTransportChannel.Write}

<p>Writes a QRTR frame to a transport driver.</p>
<p>Only one write request can be performed at a time.</p>
<ul>
<li>Errors:
<ul>
<li><code>ALREADY_PENDING</code>: More than one write operation is pending.</li>
<li><code>INTERNAL_ERROR</code>: Unexpected QRTR error.</li>
</ul>
</li>
</ul>



#### Request {#QrtrTransportChannel.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#QrtrTransportChannel.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrTransportChannel_Write_Result'>QrtrTransportChannel_Write_Result</a></code>
            </td>
        </tr>
</table>

## QrtrTransportConnector {#QrtrTransportConnector}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=174)*
<p>Used by a transport driver that communicates with a remote processor
to establish a new channel to the QRTR driver.</p>


### EstablishConnection {#QrtrTransportConnector.EstablishConnection}

<p>Establishes a channel.</p>
<p>Child drivers should only establish one connection to the QRTR driver.</p>



#### Request {#QrtrTransportConnector.EstablishConnection_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TransportConnectionOptions'>TransportConnectionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>proxy</code></td>
            <td>
                <code>client_end:<a class='link' href='#QrtrTransportChannel'>QrtrTransportChannel</a></code>
            </td>
        </tr>
</table>


#### Response {#QrtrTransportConnector.EstablishConnection_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#QrtrTransportConnector_EstablishConnection_Result'>QrtrTransportConnector_EstablishConnection_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### QrtrClientConnection_CloseConnection_Response  {#QrtrClientConnection_CloseConnection_Response data-text="QrtrClientConnection_CloseConnection_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=107)*

&lt;EMPTY&gt;

### QrtrClientConnection_GetNodeId_Response  {#QrtrClientConnection_GetNodeId_Response data-text="QrtrClientConnection_GetNodeId_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=99)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="QrtrClientConnection_GetNodeId_Response.node_id">
            <td><code>node_id</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QrtrClientConnection_GetPortId_Response  {#QrtrClientConnection_GetPortId_Response data-text="QrtrClientConnection_GetPortId_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=94)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="QrtrClientConnection_GetPortId_Response.port_id">
            <td><code>port_id</code></td>
            <td>
                <code><a class='link' href='#PortId'>PortId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QrtrClientConnection_GetSignals_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#QrtrClientConnection_GetSignals_Response data-text="QrtrClientConnection_GetSignals_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=89)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="QrtrClientConnection_GetSignals_Response.signals">
            <td><code>signals</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QrtrClientConnection_Read_Response  {#QrtrClientConnection_Read_Response data-text="QrtrClientConnection_Read_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=64)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="QrtrClientConnection_Read_Response.src_node_id">
            <td><code>src_node_id</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="QrtrClientConnection_Read_Response.src_port">
            <td><code>src_port</code></td>
            <td>
                <code><a class='link' href='#PortId'>PortId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="QrtrClientConnection_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QrtrClientConnection_Write_Response  {#QrtrClientConnection_Write_Response data-text="QrtrClientConnection_Write_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=82)*

&lt;EMPTY&gt;

### QrtrConnector_GetConnection_Response  {#QrtrConnector_GetConnection_Response data-text="QrtrConnector_GetConnection_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=139)*

&lt;EMPTY&gt;

### QrtrTransportChannel_Read_Response  {#QrtrTransportChannel_Read_Response data-text="QrtrTransportChannel_Read_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=156)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="QrtrTransportChannel_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QrtrTransportChannel_Write_Response  {#QrtrTransportChannel_Write_Response data-text="QrtrTransportChannel_Write_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=168)*

&lt;EMPTY&gt;

### QrtrTransportConnector_EstablishConnection_Response  {#QrtrTransportConnector_EstablishConnection_Response data-text="QrtrTransportConnector_EstablishConnection_Response"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=186)*

&lt;EMPTY&gt;


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=31)*
<p>Error codes for QRTR operations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INTERNAL_ERROR">
<td><h3 id="Error.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>Internal error in QRTR.</p>
</td>
        </tr>
        <tr id="Error.ALREADY_PENDING">
<td><h3 id="Error.ALREADY_PENDING" class="add-link hide-from-toc">ALREADY_PENDING</h3></td>
            <td><code>2</code></td>
            <td><p>Returned by blocking <a class='link' href='#QrtrClientConnection.Read'>QrtrClientConnection.Read</a> and
<a class='link' href='#QrtrClientConnection.Write'>QrtrClientConnection.Write</a> due to resource constraints.</p>
</td>
        </tr>
        <tr id="Error.REMOTE_NODE_UNAVAILABLE">
<td><h3 id="Error.REMOTE_NODE_UNAVAILABLE" class="add-link hide-from-toc">REMOTE_NODE_UNAVAILABLE</h3></td>
            <td><code>3</code></td>
            <td><p>Remote node unavailable.</p>
</td>
        </tr>
        <tr id="Error.ALREADY_BOUND">
<td><h3 id="Error.ALREADY_BOUND" class="add-link hide-from-toc">ALREADY_BOUND</h3></td>
            <td><code>4</code></td>
            <td><p>Port is already bound.</p>
</td>
        </tr>
        <tr id="Error.NOT_SUPPORTED">
<td><h3 id="Error.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>5</code></td>
            <td><p>Operation is not supported.</p>
</td>
        </tr>
        <tr id="Error.WOULD_BLOCK">
<td><h3 id="Error.WOULD_BLOCK" class="add-link hide-from-toc">WOULD_BLOCK</h3></td>
            <td><code>6</code></td>
            <td><p>Returned by non-blocking <a class='link' href='#QrtrClientConnection.Read'>QrtrClientConnection.Read</a> and
<a class='link' href='#QrtrClientConnection.Write'>QrtrClientConnection.Write</a>.</p>
</td>
        </tr>
        <tr id="Error.NO_RESOURCES">
<td><h3 id="Error.NO_RESOURCES" class="add-link hide-from-toc">NO_RESOURCES</h3></td>
            <td><code>7</code></td>
            <td><p>No resources.</p>
</td>
        </tr>
        <tr id="Error.INVALID_ARGS">
<td><h3 id="Error.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>8</code></td>
            <td><p>Invalid args.</p>
</td>
        </tr>
</table>


## **TABLES**

### ConnectionOptions  {#ConnectionOptions data-text="ConnectionOptions"}


*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=111)*
<p>Connection Options used by QrtrConnector.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionOptions.blocking">
<td><h3 id="ConnectionOptions.blocking" class="add-link hide-from-toc">1</h3></td>
            <td><code>blocking</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Blocking mode</p>
<p>Optional. Interpreted as true if absent.</p>
</td>
        </tr>
        <tr id="ConnectionOptions.port">
<td><h3 id="ConnectionOptions.port" class="add-link hide-from-toc">2</h3></td>
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='#PortId'>PortId</a></code>
            </td>
            <td><p>Request to reserve a Port when creating the connection.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### TransportConnectionOptions  {#TransportConnectionOptions data-text="TransportConnectionOptions"}


*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=179)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TransportConnectionOptions.net_id">
<td><h3 id="TransportConnectionOptions.net_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>net_id</code></td>
            <td>
                <code><a class='link' href='#NetId'>NetId</a></code>
            </td>
            <td><p>Network Cluster ID</p>
<p>Optional. Interpreted as <code>NET_ID_DEFAULT_VALUE</code> if absent.</p>
</td>
        </tr>
</table>


## **UNIONS**

### QrtrClientConnection_CloseConnection_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrClientConnection_CloseConnection_Result data-text="QrtrClientConnection_CloseConnection_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=107)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrClientConnection_CloseConnection_Result.response">
<td><h3 id="QrtrClientConnection_CloseConnection_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_CloseConnection_Response'>QrtrClientConnection_CloseConnection_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_CloseConnection_Result.framework_err">
<td><h3 id="QrtrClientConnection_CloseConnection_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrClientConnection_GetNodeId_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrClientConnection_GetNodeId_Result data-text="QrtrClientConnection_GetNodeId_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=99)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrClientConnection_GetNodeId_Result.response">
<td><h3 id="QrtrClientConnection_GetNodeId_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_GetNodeId_Response'>QrtrClientConnection_GetNodeId_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_GetNodeId_Result.framework_err">
<td><h3 id="QrtrClientConnection_GetNodeId_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrClientConnection_GetPortId_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrClientConnection_GetPortId_Result data-text="QrtrClientConnection_GetPortId_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=94)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrClientConnection_GetPortId_Result.response">
<td><h3 id="QrtrClientConnection_GetPortId_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_GetPortId_Response'>QrtrClientConnection_GetPortId_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_GetPortId_Result.framework_err">
<td><h3 id="QrtrClientConnection_GetPortId_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrClientConnection_GetSignals_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#QrtrClientConnection_GetSignals_Result data-text="QrtrClientConnection_GetSignals_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrClientConnection_GetSignals_Result.response">
<td><h3 id="QrtrClientConnection_GetSignals_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_GetSignals_Response'>QrtrClientConnection_GetSignals_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_GetSignals_Result.framework_err">
<td><h3 id="QrtrClientConnection_GetSignals_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrClientConnection_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrClientConnection_Read_Result data-text="QrtrClientConnection_Read_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrClientConnection_Read_Result.response">
<td><h3 id="QrtrClientConnection_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_Read_Response'>QrtrClientConnection_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_Read_Result.err">
<td><h3 id="QrtrClientConnection_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_Read_Result.framework_err">
<td><h3 id="QrtrClientConnection_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrClientConnection_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrClientConnection_Write_Result data-text="QrtrClientConnection_Write_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrClientConnection_Write_Result.response">
<td><h3 id="QrtrClientConnection_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrClientConnection_Write_Response'>QrtrClientConnection_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_Write_Result.err">
<td><h3 id="QrtrClientConnection_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrClientConnection_Write_Result.framework_err">
<td><h3 id="QrtrClientConnection_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrConnector_GetConnection_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrConnector_GetConnection_Result data-text="QrtrConnector_GetConnection_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=139)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrConnector_GetConnection_Result.response">
<td><h3 id="QrtrConnector_GetConnection_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrConnector_GetConnection_Response'>QrtrConnector_GetConnection_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrConnector_GetConnection_Result.err">
<td><h3 id="QrtrConnector_GetConnection_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrConnector_GetConnection_Result.framework_err">
<td><h3 id="QrtrConnector_GetConnection_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrTransportChannel_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrTransportChannel_Read_Result data-text="QrtrTransportChannel_Read_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=156)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrTransportChannel_Read_Result.response">
<td><h3 id="QrtrTransportChannel_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrTransportChannel_Read_Response'>QrtrTransportChannel_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrTransportChannel_Read_Result.err">
<td><h3 id="QrtrTransportChannel_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrTransportChannel_Read_Result.framework_err">
<td><h3 id="QrtrTransportChannel_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrTransportChannel_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrTransportChannel_Write_Result data-text="QrtrTransportChannel_Write_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=168)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrTransportChannel_Write_Result.response">
<td><h3 id="QrtrTransportChannel_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrTransportChannel_Write_Response'>QrtrTransportChannel_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrTransportChannel_Write_Result.err">
<td><h3 id="QrtrTransportChannel_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrTransportChannel_Write_Result.framework_err">
<td><h3 id="QrtrTransportChannel_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### QrtrTransportConnector_EstablishConnection_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#QrtrTransportConnector_EstablishConnection_Result data-text="QrtrTransportConnector_EstablishConnection_Result"}
*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=186)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="QrtrTransportConnector_EstablishConnection_Result.response">
<td><h3 id="QrtrTransportConnector_EstablishConnection_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#QrtrTransportConnector_EstablishConnection_Response'>QrtrTransportConnector_EstablishConnection_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrTransportConnector_EstablishConnection_Result.err">
<td><h3 id="QrtrTransportConnector_EstablishConnection_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="QrtrTransportConnector_EstablishConnection_Result.framework_err">
<td><h3 id="QrtrTransportConnector_EstablishConnection_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="NET_ID_DEFAULT_VALUE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=20">NET_ID_DEFAULT_VALUE</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SIGNAL_READABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=24">SIGNAL_READABLE</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal asserted on event handle when the <a class='link' href='#QrtrClientConnection.Read'>QrtrClientConnection.Read</a> method
can return data.</p>
</td>
        </tr>
        <tr id="SIGNAL_WRITABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=28">SIGNAL_WRITABLE</a></td>
                <td>
                    <code>33554432</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal asserted on event handle when the <a class='link' href='#QrtrClientConnection.Write'>QrtrClientConnection.Write</a> method
can accept data.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="NetId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=18">NetId</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>Network Cluster Id, used for QRTR frame forwarding among transports.</p>
</td>
        </tr>
        <tr id="NodeId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=16">NodeId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="PortId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=15">PortId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### ClientService {#ClientService data-text="ClientService"}

*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=189)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="qrtr_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=190">qrtr_connector</a></td>
            <td>
                <code>fuchsia.hardware.qualcomm.router/QrtrConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### TransportService {#TransportService data-text="TransportService"}

*Defined in [fuchsia.hardware.qualcomm.router/qrtr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=193)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="qrtr_transport_connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.router/qrtr.fidl;l=194">qrtr_transport_connector</a></td>
            <td>
                <code>fuchsia.hardware.qualcomm.router/QrtrTransportConnector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
