[TOC]

# fuchsia.overnet.protocol


## **PROTOCOLS**

## Diagnostic {#Diagnostic}
*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=170)*

<p>Diagnostic information exported by Overnet peers.
This interface is additionally exported to the Overnet mesh.</p>

### Probe {#fuchsia.overnet.protocol/Diagnostic.Probe}

<p>Probe some basic statistics from this node</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#ProbeSelector'>ProbeSelector</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProbeResult'>ProbeResult</a></code>
            </td>
        </tr></table>

## UdpReachable {#UdpReachable}
*Defined in [fuchsia.overnet.protocol/relay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/relay.fidl;l=17)*

<p>This capability is advertised via Overnet's peer discovery protocol when a given node is
reachable via UDP.
This allows discovery of UDP Overnet connectivity via Overnet, enabling for example:</p>
<ul>
<li>Using a low bandwidth (serial? bluetooth?) link to discover and bootstrap a higher bandwidth
UDP based link.</li>
<li>Using an intermediate UDP based node to discover and connect directly to other UDP based
nodes.</li>
</ul>

### GetPossibleAddressList {#fuchsia.overnet.protocol/UdpReachable.GetPossibleAddressList}

<p>Hanging-get style returns the latest list of socket addresses that this node <em>may</em> be
reachable from.
This can change over time as extra sockets are added or removed, or NAT-ed addresses
for existing sockets are learned, or indeed as connected networks change.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### BeginTransfer {#BeginTransfer}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=96)*

<p>Body for <a class='link' href='#StreamControl.begin_transfer'>StreamControl.begin_transfer</a>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BeginTransfer.new_destination_node">
            <td><code>new_destination_node</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The new owner of this stream endpoint.</p>
</td>
            <td>No default</td>
        </tr><tr id="BeginTransfer.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>A key to identify this transfer of ownership.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelHandle {#ChannelHandle}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=29)*

<p>A proxied channel.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelHandle.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#ChannelRights'>ChannelRights</a></code>
            </td>
            <td><p>The handle rights that are given to this handle.</p>
</td>
            <td>No default</td>
        </tr><tr id="ChannelHandle.stream_ref">
            <td><code>stream_ref</code></td>
            <td>
                <code><a class='link' href='#StreamRef'>StreamRef</a></code>
            </td>
            <td><p>The Overnet proxy stream that was created to carry this channel.
The protocol over said stream will be a <code>ZirconChannel</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ConnectToService {#ConnectToService}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=47)*

<p>Create a new stream, labelled <code>stream_id</code>, to communicate with the
advertised service <code>service_name</code>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ConnectToService.service_name">
            <td><code>service_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>Which service to connect to.</p>
</td>
            <td>No default</td>
        </tr><tr id="ConnectToService.stream_ref">
            <td><code>stream_ref</code></td>
            <td>
                <code><a class='link' href='#StreamRef'>StreamRef</a></code>
            </td>
            <td><p>On which QUIC stream will this service connection be formed.</p>
</td>
            <td>No default</td>
        </tr><tr id="ConnectToService.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#ChannelRights'>ChannelRights</a></code>
            </td>
            <td><p>The channel rights for this connection.</p>
</td>
            <td>No default</td>
        </tr><tr id="ConnectToService.options">
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectToServiceOptions'>ConnectToServiceOptions</a></code>
            </td>
            <td><p>Ancillary options for this connection.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Empty {#Empty}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### EventPairHandle {#EventPairHandle}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=57)*

<p>A proxied eventpair.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EventPairHandle.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#EventPairRights'>EventPairRights</a></code>
            </td>
            <td><p>The handle rights that are given to this handle.</p>
</td>
            <td>No default</td>
        </tr><tr id="EventPairHandle.stream_ref">
            <td><code>stream_ref</code></td>
            <td>
                <code><a class='link' href='#StreamRef'>StreamRef</a></code>
            </td>
            <td><p>The Overnet proxy stream that was created to carry this eventpair.
No payloads will be sent over this stream, however transport and signal control messages
will be per the normal StreamControl/SignalUpdate protocols used for all handle types.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### LinkControlMessage {#LinkControlMessage}
*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=16)*

<p>Control message sent over a link.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LinkControlMessage.seq">
            <td><code>seq</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LinkControlMessage.payload">
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LinkControlPayload'>LinkControlPayload</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NodeId {#NodeId}
*Defined in [fuchsia.overnet.protocol/labels.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=14)*

<p>Address of a node on the overlay network.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NodeId.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OpenTransfer {#OpenTransfer}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=64)*

<p>Create a new stream, labelled <code>stream_id</code>, to finalize the transfer
labelled <code>transfer_key</code>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OpenTransfer.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>On which QUIC stream will this service connection be formed.</p>
</td>
            <td>No default</td>
        </tr><tr id="OpenTransfer.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>Transfer key tracking the transfer.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Route {#Route}
*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=41)*

<p>Update route visibility via a node.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Route.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Target node id that can be routed to via this peer.</p>
</td>
            <td>No default</td>
        </tr><tr id="Route.route_metrics">
            <td><code>route_metrics</code></td>
            <td>
                <code><a class='link' href='#RouteMetrics'>RouteMetrics</a></code>
            </td>
            <td><p>Metrics associated with this route.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SetRoute {#SetRoute}
*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=33)*

<p>Partial send of new routes.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetRoute.is_end">
            <td><code>is_end</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is this the last SetRoute frame in an update?</p>
</td>
            <td>No default</td>
        </tr><tr id="SetRoute.routes">
            <td><code>routes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Route'>Route</a>&gt;</code>
            </td>
            <td><p>Routes to add to the route map being sent.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SocketHandle {#SocketHandle}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=46)*

<p>A proxied socket.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SocketHandle.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#SocketRights'>SocketRights</a></code>
            </td>
            <td><p>The handle rights that are given to this handle.</p>
</td>
            <td>No default</td>
        </tr><tr id="SocketHandle.stream_ref">
            <td><code>stream_ref</code></td>
            <td>
                <code><a class='link' href='#StreamRef'>StreamRef</a></code>
            </td>
            <td><p>The Overnet proxy stream that was created to carry this socket.
The protocol over said stream will be a <code>ZirconSocket</code>.</p>
</td>
            <td>No default</td>
        </tr><tr id="SocketHandle.socket_type">
            <td><code>socket_type</code></td>
            <td>
                <code><a class='link' href='#SocketType'>SocketType</a></code>
            </td>
            <td><p>Socket options, per <code>zx_socket_create</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamId {#StreamId}
*Defined in [fuchsia.overnet.protocol/labels.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=9)*

<p>Identifies a single overnet stream between two processes on the Overnet
mesh.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamId.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TransferInitiator {#TransferInitiator}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=119)*

<p>Body for <a class='link' href='#StreamRef.transfer_initiator'>StreamRef.transfer_initiator</a>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TransferInitiator.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>The drain stream for this transfer. Buffered messages from the old
proxy end will be sent via this unidirectional QUIC stream and should
be processed <em>prior</em> to processing any messages from the new endpoint.</p>
</td>
            <td>No default</td>
        </tr><tr id="TransferInitiator.new_destination_node">
            <td><code>new_destination_node</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The peer node id for this proxy that we should reach out to.
Note that this <em>may</em> be the same node that receives this message.</p>
</td>
            <td>No default</td>
        </tr><tr id="TransferInitiator.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>A key to identify this transfer of ownership.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TransferWaiter {#TransferWaiter}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=132)*

<p>Body for <a class='link' href='#StreamRef.transfer_waiter'>StreamRef.transfer_waiter</a>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TransferWaiter.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>The drain stream for this transfer. Buffered messages from the old
proxy end will be sent via this unidirectional QUIC stream and should
be processed <em>prior</em> to processing any messages from the new endpoint.</p>
</td>
            <td>No default</td>
        </tr><tr id="TransferWaiter.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>A key to identify this transfer of ownership.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ZirconChannelMessage {#ZirconChannelMessage}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=10)*

<p>A single message proxied from a Zircon channel over an Overnet stream.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ZirconChannelMessage.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[65536]</code>
            </td>
            <td><p>Bytes part of the payload.</p>
</td>
            <td>No default</td>
        </tr><tr id="ZirconChannelMessage.handles">
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ZirconHandle'>ZirconHandle</a>&gt;[64]</code>
            </td>
            <td><p>Handles part of the payload.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Implementation {#Implementation}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=117)*

<p>The implementation of a node that's running.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Implementation.UNIT_TEST">
            <td><code>UNIT_TEST</code></td>
            <td><code>0</code></td>
            <td><p>Some unit test... shouldn't be seen in the wild.</p>
</td>
        </tr><tr id="Implementation.OVERNET_STACK">
            <td><code>OVERNET_STACK</code></td>
            <td><code>1</code></td>
            <td><p>The overnetstack daemon on Fuchsia.</p>
</td>
        </tr><tr id="Implementation.ASCENDD">
            <td><code>ASCENDD</code></td>
            <td><code>2</code></td>
            <td><p>The non-Fuchsia routing daemon Ascendd.</p>
</td>
        </tr><tr id="Implementation.HOIST_RUST_CRATE">
            <td><code>HOIST_RUST_CRATE</code></td>
            <td><code>3</code></td>
            <td><p>The <code>hoist</code> Rust crate embedding Overnet.</p>
</td>
        </tr><tr id="Implementation.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>4</code></td>
            <td><p>The <code>unknown</code> value reported when otherwise unconfigured.</p>
</td>
        </tr></table>

### OperatingSystem {#OperatingSystem}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=107)*

<p>The operating system running a node.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OperatingSystem.FUCHSIA">
            <td><code>FUCHSIA</code></td>
            <td><code>0</code></td>
            <td><p>Fuchsia</p>
</td>
        </tr><tr id="OperatingSystem.LINUX">
            <td><code>LINUX</code></td>
            <td><code>1</code></td>
            <td><p>Linux</p>
</td>
        </tr><tr id="OperatingSystem.MAC">
            <td><code>MAC</code></td>
            <td><code>2</code></td>
            <td><p>MacOS</p>
</td>
        </tr></table>

### SocketType {#SocketType}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=38)*

<p>The type of socket being communicated via <a class='link' href='#SocketHandle'>SocketHandle</a>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SocketType.DATAGRAM">
            <td><code>DATAGRAM</code></td>
            <td><code>0</code></td>
            <td><p>A datagram oriented socket.</p>
</td>
        </tr><tr id="SocketType.STREAM">
            <td><code>STREAM</code></td>
            <td><code>1</code></td>
            <td><p>A stream oriented socket.</p>
</td>
        </tr></table>



## **TABLES**

### AscenddLinkConfig {#AscenddLinkConfig}


*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=99)*

<p>An ascendd link configuration.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AscenddLinkConfig.path">
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path to the ascendd socket.</p>
</td>
        </tr><tr id="AscenddLinkConfig.connection_label">
            <td>2</td>
            <td><code>connection_label</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Connection label for this link.</p>
</td>
        </tr></table>

### ConfigRequest {#ConfigRequest}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=26)*

<p>Overall connection configuration request</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ConfigResponse {#ConfigResponse}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=31)*

<p>Overall connection configuration response - sent as the first response
message on the connection stream.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ConnectToServiceOptions {#ConnectToServiceOptions}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=59)*

<p>Options for service connection formation.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### LinkDiagnosticInfo {#LinkDiagnosticInfo}


*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=52)*

<p>Diagnostic data on a single link.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LinkDiagnosticInfo.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Source address.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.destination">
            <td>2</td>
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Destination address.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.source_local_id">
            <td>3</td>
            <td><code>source_local_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Source identifier for this link.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.received_packets">
            <td>4</td>
            <td><code>received_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of packets received.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.sent_packets">
            <td>5</td>
            <td><code>sent_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of packets sent.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.received_bytes">
            <td>6</td>
            <td><code>received_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes received.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.sent_bytes">
            <td>7</td>
            <td><code>sent_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes sent.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.round_trip_time_microseconds">
            <td>8</td>
            <td><code>round_trip_time_microseconds</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Round trip time for the connection in microseconds.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.pings_sent">
            <td>9</td>
            <td><code>pings_sent</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of ping requests sent.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.packets_forwarded">
            <td>10</td>
            <td><code>packets_forwarded</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of packets forwarded.</p>
</td>
        </tr><tr id="LinkDiagnosticInfo.config">
            <td>11</td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#LinkConfig'>LinkConfig</a></code>
            </td>
            <td><p>Type of link &amp; configuration data.</p>
</td>
        </tr></table>

### LinkIntroduction {#LinkIntroduction}


*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=57)*

<p>Introduction data for a link - basic configuration stuff will go here.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LinkIntroduction.you_are">
            <td>1</td>
            <td><code>you_are</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td><p>For IP based link protocols: the address of the receiver of this introduction, as observed
by the sender.</p>
</td>
        </tr></table>

### NodeDescription {#NodeDescription}


*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=131)*

<p>Diagnostic data on a single node.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NodeDescription.operating_system">
            <td>1</td>
            <td><code>operating_system</code></td>
            <td>
                <code><a class='link' href='#OperatingSystem'>OperatingSystem</a></code>
            </td>
            <td><p>A string saying something about what operating system this node is running on
Currently used: 'fuchsia', 'linux', 'mac'</p>
</td>
        </tr><tr id="NodeDescription.implementation">
            <td>2</td>
            <td><code>implementation</code></td>
            <td>
                <code><a class='link' href='#Implementation'>Implementation</a></code>
            </td>
            <td><p>A string saying something about the runtime environment of a node</p>
</td>
        </tr><tr id="NodeDescription.binary">
            <td>3</td>
            <td><code>binary</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The name of the binary containing Overnet</p>
</td>
        </tr><tr id="NodeDescription.hostname">
            <td>4</td>
            <td><code>hostname</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The hostname of the device running Overnet</p>
</td>
        </tr></table>

### PeerConnectionDiagnosticInfo {#PeerConnectionDiagnosticInfo}


*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=10)*

<p>Diagnostic data on a single peer connection.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PeerConnectionDiagnosticInfo.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Source address.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.destination">
            <td>2</td>
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Destination address.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.is_client">
            <td>3</td>
            <td><code>is_client</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether this connection is a client.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.is_established">
            <td>4</td>
            <td><code>is_established</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the connection established and ready to send traffic.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.received_packets">
            <td>5</td>
            <td><code>received_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of packets received.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.sent_packets">
            <td>6</td>
            <td><code>sent_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of packets sent.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.lost_packets">
            <td>7</td>
            <td><code>lost_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of packets lost.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.round_trip_time_microseconds">
            <td>8</td>
            <td><code>round_trip_time_microseconds</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Round trip time for the connection in microseconds.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.congestion_window_bytes">
            <td>9</td>
            <td><code>congestion_window_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Current congestion window in bytes.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.messages_sent">
            <td>10</td>
            <td><code>messages_sent</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of overnet messages sent.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.bytes_sent">
            <td>11</td>
            <td><code>bytes_sent</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes sent due to overnet messages.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.connect_to_service_sends">
            <td>12</td>
            <td><code>connect_to_service_sends</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of connect to service requests.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.connect_to_service_send_bytes">
            <td>13</td>
            <td><code>connect_to_service_send_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes sent due to connect to service requests.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.update_node_description_sends">
            <td>14</td>
            <td><code>update_node_description_sends</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of node description updates.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.update_node_description_send_bytes">
            <td>15</td>
            <td><code>update_node_description_send_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes sent due to node description updates.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.update_link_status_sends">
            <td>16</td>
            <td><code>update_link_status_sends</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of link status updates.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.update_link_status_send_bytes">
            <td>17</td>
            <td><code>update_link_status_send_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes sent due to link status updates.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.update_link_status_ack_sends">
            <td>18</td>
            <td><code>update_link_status_ack_sends</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of link status update acknowledgements sent.</p>
</td>
        </tr><tr id="PeerConnectionDiagnosticInfo.update_link_status_ack_send_bytes">
            <td>19</td>
            <td><code>update_link_status_ack_send_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes sent due to link status update acknowledgements.</p>
</td>
        </tr></table>

### PeerDescription {#PeerDescription}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=72)*

<p>Description of a single node.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PeerDescription.services">
            <td>1</td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The set of services published by this node.</p>
</td>
        </tr></table>

### ProbeResult {#ProbeResult}


*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=144)*

<p>Composition of results from Diagnostic/Probe.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ProbeResult.node_description">
            <td>1</td>
            <td><code>node_description</code></td>
            <td>
                <code><a class='link' href='#NodeDescription'>NodeDescription</a></code>
            </td>
            <td><p>Node description, obtained by probing ProbeSelector.NODE_DESCRIPTION</p>
</td>
        </tr><tr id="ProbeResult.peer_connections">
            <td>2</td>
            <td><code>peer_connections</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PeerConnectionDiagnosticInfo'>PeerConnectionDiagnosticInfo</a>&gt;</code>
            </td>
            <td><p>Peer connections list, obtained by probing ProbeSelector.PEER_CONNECTIONS</p>
</td>
        </tr><tr id="ProbeResult.links">
            <td>3</td>
            <td><code>links</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LinkDiagnosticInfo'>LinkDiagnosticInfo</a>&gt;</code>
            </td>
            <td><p>Link list, obtained by probing ProbeSelector.LINKS</p>
</td>
        </tr><tr id="ProbeResult.connecting_link_count">
            <td>4</td>
            <td><code>connecting_link_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of how many links are still negotiating, obtained by probing ProbeSelector.CONNECTING_LINK_COUNT</p>
</td>
        </tr></table>

### RouteMetrics {#RouteMetrics}


*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=49)*

<p>Metrics that may be used to determine the optimimum route for a packet.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RouteMetrics.intermediate_hops">
            <td>1</td>
            <td><code>intermediate_hops</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeId'>NodeId</a>&gt;</code>
            </td>
            <td><p>Intermediate proposed path to the destination (used for loop prevention).</p>
</td>
        </tr><tr id="RouteMetrics.round_trip_time_us">
            <td>2</td>
            <td><code>round_trip_time_us</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Round trip time to the destination and back (in microseconds).</p>
</td>
        </tr></table>

### SignalUpdate {#SignalUpdate}


*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=105)*

<p>Signal state updates.
Transported as a side channel for each handle type, these propagate some signal bits.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SignalUpdate.assert_signals">
            <td>1</td>
            <td><code>assert_signals</code></td>
            <td>
                <code><a class='link' href='#Signals'>Signals</a></code>
            </td>
            <td><p>Update some signals</p>
</td>
        </tr></table>



## **UNIONS**

### LinkConfig {#LinkConfig}
*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=78)*

<p>A description of the configuration of a given link.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LinkConfig.socket">
            <td><code>socket</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>A link configured via fuchsia.overnet.MeshController/AttachSocket - these are links
that are implemented externally to Overnet.</p>
</td>
        </tr><tr id="LinkConfig.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="LinkConfig.udp">
            <td><code>udp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6SocketAddress'>Ipv6SocketAddress</a></code>
            </td>
            <td><p>A link using overnetstack's UDP protocol.
The content of this config is the address of the peer.</p>
</td>
        </tr><tr id="LinkConfig.serial_server">
            <td><code>serial_server</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>A link using Overnet's serial protocol acting as a server.
The text is the canonicalized unparsed serial descriptor for this serial port.</p>
</td>
        </tr><tr id="LinkConfig.serial_client">
            <td><code>serial_client</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>A link using Overnet's serial protocol acting as a client.
The text is the canonicalized unparsed serial descriptor for this serial port.</p>
</td>
        </tr><tr id="LinkConfig.ascendd_server">
            <td><code>ascendd_server</code></td>
            <td>
                <code><a class='link' href='#AscenddLinkConfig'>AscenddLinkConfig</a></code>
            </td>
            <td><p>Ascendd server link. The text is the path to the ascendd socket.</p>
</td>
        </tr><tr id="LinkConfig.ascendd_client">
            <td><code>ascendd_client</code></td>
            <td>
                <code><a class='link' href='#AscenddLinkConfig'>AscenddLinkConfig</a></code>
            </td>
            <td><p>A host binary connecting to ascendd. Text is the path to the ascendd socket.</p>
</td>
        </tr></table>

### LinkControlFrame {#LinkControlFrame}
*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=10)*

<p>Control frame sent over a link.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LinkControlFrame.ack">
            <td><code>ack</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="LinkControlFrame.message">
            <td><code>message</code></td>
            <td>
                <code><a class='link' href='#LinkControlMessage'>LinkControlMessage</a></code>
            </td>
            <td></td>
        </tr></table>

### LinkControlPayload {#LinkControlPayload}
*Defined in [fuchsia.overnet.protocol/link_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/link_protocol.fidl;l=22)*

<p>Control message payload.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LinkControlPayload.introduction">
            <td><code>introduction</code></td>
            <td>
                <code><a class='link' href='#LinkIntroduction'>LinkIntroduction</a></code>
            </td>
            <td><p>Initial message.</p>
</td>
        </tr><tr id="LinkControlPayload.set_route">
            <td><code>set_route</code></td>
            <td>
                <code><a class='link' href='#SetRoute'>SetRoute</a></code>
            </td>
            <td><p>Configure some routes.
Since the complete routing table might be longer than can fit in one frame, it may take
multiple set_route messages to update a routing table. is_end will be set on the last frame
of a given update round to signify that the update is done.</p>
</td>
        </tr></table>

### PeerMessage {#PeerMessage}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=14)*

<p>Peer-to-peer protocol between two Overnet nodes.
Client QUIC connections send this xunion to servers over QUIC stream 0.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerMessage.connect_to_service">
            <td><code>connect_to_service</code></td>
            <td>
                <code><a class='link' href='#ConnectToService'>ConnectToService</a></code>
            </td>
            <td><p>Request to create a channel to a service exported by this peer.</p>
</td>
        </tr><tr id="PeerMessage.update_node_description">
            <td><code>update_node_description</code></td>
            <td>
                <code><a class='link' href='#PeerDescription'>PeerDescription</a></code>
            </td>
            <td><p>Update this peers description on the server.</p>
</td>
        </tr><tr id="PeerMessage.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="PeerMessage.open_transfer">
            <td><code>open_transfer</code></td>
            <td>
                <code><a class='link' href='#OpenTransfer'>OpenTransfer</a></code>
            </td>
            <td><p>Open a transfered stream.</p>
</td>
        </tr><tr id="PeerMessage.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### PeerReply {#PeerReply}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=36)*

<p>Reply messages for PeerMessage, where appropriate.
The ConfigResponse message must have been sent already.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerReply.update_link_status_ack">
            <td><code>update_link_status_ack</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Acknowledge an UpdateLinkStatus message</p>
</td>
        </tr><tr id="PeerReply.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### StreamControl {#StreamControl}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=80)*

<p>Stream control message: sent instead of usual stream frames if the frame
type is 1 (StreamControl).
TODO: consider defining the stream framing format in FIDL also.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamControl.begin_transfer">
            <td><code>begin_transfer</code></td>
            <td>
                <code><a class='link' href='#BeginTransfer'>BeginTransfer</a></code>
            </td>
            <td><p>A transfer is beginning: the sending node would like to transfer
control.</p>
</td>
        </tr><tr id="StreamControl.ack_transfer">
            <td><code>ack_transfer</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Acknowledge a begin_transfer - the sender has seen a previously sent
begin_transfer, and responded to it.
This should be the last message sent on a regular stream.</p>
</td>
        </tr><tr id="StreamControl.end_transfer">
            <td><code>end_transfer</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>End a transfer - signal that a drain stream has finished draining.
This should be the last message sent on a drain stream.</p>
</td>
        </tr><tr id="StreamControl.shutdown">
            <td><code>shutdown</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Shutdown the stream with some status.</p>
</td>
        </tr></table>

### StreamRef {#StreamRef}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=105)*

<p>A StreamRef identifies a new proxied stream, and details how that stream
will come to be on the receiving node.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamRef.creating">
            <td><code>creating</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>A new proxy is being created, and the other end of the proxy is on the
sending node. This is the simple case, and we just communicate the QUIC
stream ID that will be used to carry traffic.</p>
</td>
        </tr><tr id="StreamRef.transfer_initiator">
            <td><code>transfer_initiator</code></td>
            <td>
                <code><a class='link' href='#TransferInitiator'>TransferInitiator</a></code>
            </td>
            <td><p>An existing proxy is being transferred to this node. This node should
initiate communication with the peer.</p>
</td>
        </tr><tr id="StreamRef.transfer_waiter">
            <td><code>transfer_waiter</code></td>
            <td>
                <code><a class='link' href='#TransferWaiter'>TransferWaiter</a></code>
            </td>
            <td><p>An existing proxy is being transferred to this node. This node should
await contact from the peer.</p>
</td>
        </tr></table>

### ZirconHandle {#ZirconHandle}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=19)*

<p>A single handle to be proxied.
Not all Zircon types are supported.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ZirconHandle.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#ChannelHandle'>ChannelHandle</a></code>
            </td>
            <td><p>A proxied channel.</p>
</td>
        </tr><tr id="ZirconHandle.socket">
            <td><code>socket</code></td>
            <td>
                <code><a class='link' href='#SocketHandle'>SocketHandle</a></code>
            </td>
            <td><p>A proxied socket.</p>
</td>
        </tr><tr id="ZirconHandle.event_pair">
            <td><code>event_pair</code></td>
            <td>
                <code><a class='link' href='#EventPairHandle'>EventPairHandle</a></code>
            </td>
            <td><p>A proxied eventpair.</p>
</td>
        </tr></table>



## **BITS**

### ChannelRights {#ChannelRights}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=69)*

<p>Channel rights.
Overnet treats rights as per-object type, to reduce the space of things that can be communicated
over its wire format. Transfer rights are always assumed present.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelRights.READ">
            <td>READ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="ChannelRights.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td></td>
        </tr></table>

### EventPairRights {#EventPairRights}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=85)*

<p>EventPair rights.
Overnet treats rights as per-object type, to reduce the space of things that can be communicated
over its wire format. Transfer rights are always assumed present.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EventPairRights.DO_NOT_USE">
            <td>DO_NOT_USE</td>
            <td>2147483648</td>
            <td></td>
        </tr></table>

### ProbeSelector {#ProbeSelector}
Type: <code>uint64</code>

*Defined in [fuchsia.overnet.protocol/diagnostic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/diagnostic.fidl;l=156)*

<p>Selector bits for what to probe during Diagnostic/Probe.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ProbeSelector.NODE_DESCRIPTION">
            <td>NODE_DESCRIPTION</td>
            <td>1</td>
            <td><p>Request ProbeResult.node_description is present in the result</p>
</td>
        </tr><tr id="ProbeSelector.PEER_CONNECTIONS">
            <td>PEER_CONNECTIONS</td>
            <td>2</td>
            <td><p>Request ProbeResult.peer_connections is present in the result</p>
</td>
        </tr><tr id="ProbeSelector.LINKS">
            <td>LINKS</td>
            <td>4</td>
            <td><p>Request ProbeResult.links is present in the result</p>
</td>
        </tr><tr id="ProbeSelector.CONNECTING_LINK_COUNT">
            <td>CONNECTING_LINK_COUNT</td>
            <td>8</td>
            <td><p>Request ProbeResult.connecting_link_count is present in the result</p>
</td>
        </tr></table>

### Signals {#Signals}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=92)*

<p>Signals that can be propagated.
These are deliberately chosen to be different bits than defined in Zircon, to force mapping code
to exist, and minimize the chance that Zircon ABI accidentally becomes Overnet protocol.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Signals.USER_0">
            <td>USER_0</td>
            <td>1</td>
            <td></td>
        </tr><tr id="Signals.USER_1">
            <td>USER_1</td>
            <td>2</td>
            <td></td>
        </tr><tr id="Signals.USER_2">
            <td>USER_2</td>
            <td>4</td>
            <td></td>
        </tr><tr id="Signals.USER_3">
            <td>USER_3</td>
            <td>8</td>
            <td></td>
        </tr><tr id="Signals.USER_4">
            <td>USER_4</td>
            <td>16</td>
            <td></td>
        </tr><tr id="Signals.USER_5">
            <td>USER_5</td>
            <td>32</td>
            <td></td>
        </tr><tr id="Signals.USER_6">
            <td>USER_6</td>
            <td>64</td>
            <td></td>
        </tr><tr id="Signals.USER_7">
            <td>USER_7</td>
            <td>128</td>
            <td></td>
        </tr></table>

### SocketRights {#SocketRights}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=77)*

<p>Socket rights.
Overnet treats rights as per-object type, to reduce the space of things that can be communicated
over its wire format. Transfer rights are always assumed present.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SocketRights.READ">
            <td>READ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="SocketRights.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SERVICE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=10">MAX_SERVICE_NAME_LENGTH</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="TRANSFER_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=22">TRANSFER_KEY_LENGTH</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Length of a transfer key.</p>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LinkId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=19">LinkId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>Node-local link label.</p>
</td>
        </tr><tr id="TransferKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=27">TransferKey</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#TRANSFER_KEY_LENGTH'>TRANSFER_KEY_LENGTH</a></code>]</td>
            <td><p>A transfer key is used when moving a stream endpoint from one node to
another. It identifies a single transfer, should be unique (so, made from
random bytes), and should be discarded at the end of the transfer.</p>
</td>
        </tr></table>

