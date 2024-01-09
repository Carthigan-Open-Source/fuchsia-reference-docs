<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.overnet.protocol

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>



## **STRUCTS**

### BeginTransfer  {#BeginTransfer data-text="BeginTransfer"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=96)*
<p>Body for <a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#StreamControl.begin_transfer'>StreamControl.begin_transfer</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BeginTransfer.new_destination_node">
            <td><code>new_destination_node</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The new owner of this stream endpoint.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BeginTransfer.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>A key to identify this transfer of ownership.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelHandle  {#ChannelHandle data-text="ChannelHandle"}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=32)*
<p>A proxied channel.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ChannelHandle.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#ChannelRights'>ChannelRights</a></code>
            </td>
            <td><p>The handle rights that are given to this handle.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ChannelHandle.stream_ref">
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

### ConnectToService  {#ConnectToService data-text="ConnectToService"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=48)*
<p>Create a new stream, labelled <code>stream_id</code>, to communicate with the
advertised service <code>service_name</code>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ConnectToService.service_name">
            <td><code>service_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>Which service to connect to.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ConnectToService.stream_ref">
            <td><code>stream_ref</code></td>
            <td>
                <code><a class='link' href='#StreamRef'>StreamRef</a></code>
            </td>
            <td><p>On which QUIC stream will this service connection be formed.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ConnectToService.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#ChannelRights'>ChannelRights</a></code>
            </td>
            <td><p>The channel rights for this connection.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ConnectToService.options">
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectToServiceOptions'>ConnectToServiceOptions</a></code>
            </td>
            <td><p>Ancillary options for this connection.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=44)*

&lt;EMPTY&gt;

### EventPairHandle  {#EventPairHandle data-text="EventPairHandle"}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=60)*
<p>A proxied eventpair.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="EventPairHandle.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#EventPairRights'>EventPairRights</a></code>
            </td>
            <td><p>The handle rights that are given to this handle.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="EventPairHandle.stream_ref">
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

### NodeId  {#NodeId data-text="NodeId"}
*Defined in [fuchsia.overnet.protocol/labels.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=17)*
<p>Address of a node on the overlay network.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NodeId.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OpenTransfer  {#OpenTransfer data-text="OpenTransfer"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=64)*
<p>Create a new stream, labelled <code>stream_id</code>, to finalize the transfer
labelled <code>transfer_key</code>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="OpenTransfer.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>On which QUIC stream will this service connection be formed.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="OpenTransfer.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>Transfer key tracking the transfer.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SocketHandle  {#SocketHandle data-text="SocketHandle"}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=49)*
<p>A proxied socket.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SocketHandle.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#SocketRights'>SocketRights</a></code>
            </td>
            <td><p>The handle rights that are given to this handle.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SocketHandle.stream_ref">
            <td><code>stream_ref</code></td>
            <td>
                <code><a class='link' href='#StreamRef'>StreamRef</a></code>
            </td>
            <td><p>The Overnet proxy stream that was created to carry this socket.
The protocol over said stream will be a <code>ZirconSocket</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SocketHandle.socket_type">
            <td><code>socket_type</code></td>
            <td>
                <code><a class='link' href='#SocketType'>SocketType</a></code>
            </td>
            <td><p>Socket options, per <code>zx_socket_create</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamId  {#StreamId data-text="StreamId"}
*Defined in [fuchsia.overnet.protocol/labels.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=12)*
<p>Identifies a single overnet stream between two processes on the Overnet
mesh.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StreamId.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TransferInitiator  {#TransferInitiator data-text="TransferInitiator"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=119)*
<p>Body for <a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#StreamRef.transfer_initiator'>StreamRef.transfer_initiator</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TransferInitiator.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>The drain stream for this transfer. Buffered messages from the old
proxy end will be sent via this unidirectional QUIC stream and should
be processed <em>prior</em> to processing any messages from the new endpoint.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TransferInitiator.new_destination_node">
            <td><code>new_destination_node</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The peer node id for this proxy that we should reach out to.
Note that this <em>may</em> be the same node that receives this message.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TransferInitiator.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>A key to identify this transfer of ownership.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TransferWaiter  {#TransferWaiter data-text="TransferWaiter"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=132)*
<p>Body for <a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#StreamRef.transfer_waiter'>StreamRef.transfer_waiter</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TransferWaiter.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>The drain stream for this transfer. Buffered messages from the old
proxy end will be sent via this unidirectional QUIC stream and should
be processed <em>prior</em> to processing any messages from the new endpoint.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TransferWaiter.transfer_key">
            <td><code>transfer_key</code></td>
            <td>
                <code><a class='link' href='#TransferKey'>TransferKey</a></code>
            </td>
            <td><p>A key to identify this transfer of ownership.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ZirconChannelMessage  {#ZirconChannelMessage data-text="ZirconChannelMessage"}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=13)*
<p>A single message proxied from a Zircon channel over an Overnet stream.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ZirconChannelMessage.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[65536]</code>
            </td>
            <td><p>Bytes part of the payload.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ZirconChannelMessage.handles">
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

### SocketType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SocketType data-text="SocketType"}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=41)*
<p>The type of socket being communicated via <a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#SocketHandle'>SocketHandle</a>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SocketType.DATAGRAM">
<td><h3 id="SocketType.DATAGRAM" class="add-link hide-from-toc">DATAGRAM</h3></td>
            <td><code>0</code></td>
            <td><p>A datagram oriented socket.</p>
</td>
        </tr>
        <tr id="SocketType.STREAM">
<td><h3 id="SocketType.STREAM" class="add-link hide-from-toc">STREAM</h3></td>
            <td><code>1</code></td>
            <td><p>A stream oriented socket.</p>
</td>
        </tr>
</table>


## **TABLES**

### ConfigRequest  {#ConfigRequest data-text="ConfigRequest"}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=30)*
<p>Overall connection configuration request</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ConfigResponse  {#ConfigResponse data-text="ConfigResponse"}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=34)*
<p>Overall connection configuration response - sent as the first response
message on the connection stream.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ConnectToServiceOptions  {#ConnectToServiceOptions data-text="ConnectToServiceOptions"}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=60)*
<p>Options for service connection formation.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### PeerDescription  {#PeerDescription data-text="PeerDescription"}


*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=72)*
<p>Description of a single node.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerDescription.services">
<td><h3 id="PeerDescription.services" class="add-link hide-from-toc">1</h3></td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The set of services published by this node.</p>
</td>
        </tr>
</table>

### SignalUpdate  {#SignalUpdate data-text="SignalUpdate"}


*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=108)*
<p>Signal state updates.
Transported as a side channel for each handle type, these propagate some signal bits.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalUpdate.assert_signals">
<td><h3 id="SignalUpdate.assert_signals" class="add-link hide-from-toc">1</h3></td>
            <td><code>assert_signals</code></td>
            <td>
                <code><a class='link' href='#Signals'>Signals</a></code>
            </td>
            <td><p>Update some signals</p>
</td>
        </tr>
</table>


## **UNIONS**

### PeerMessage [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeerMessage data-text="PeerMessage"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=18)*
<p>Peer-to-peer protocol between two Overnet nodes.
Client QUIC connections send this xunion to servers over QUIC stream 0.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerMessage.connect_to_service">
<td><h3 id="PeerMessage.connect_to_service" class="add-link hide-from-toc">1</h3></td>
            <td><code>connect_to_service</code></td>
            <td>
                <code><a class='link' href='#ConnectToService'>ConnectToService</a></code>
            </td>
            <td><p>Request to create a channel to a service exported by this peer.</p>
</td>
        </tr>
        <tr id="PeerMessage.update_node_description">
<td><h3 id="PeerMessage.update_node_description" class="add-link hide-from-toc">2</h3></td>
            <td><code>update_node_description</code></td>
            <td>
                <code><a class='link' href='#PeerDescription'>PeerDescription</a></code>
            </td>
            <td><p>Update this peers description on the server.</p>
</td>
        </tr>
        <tr id="PeerMessage.">
<td><h3 id="PeerMessage." class="add-link hide-from-toc">3</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeerMessage.open_transfer">
<td><h3 id="PeerMessage.open_transfer" class="add-link hide-from-toc">4</h3></td>
            <td><code>open_transfer</code></td>
            <td>
                <code><a class='link' href='#OpenTransfer'>OpenTransfer</a></code>
            </td>
            <td><p>Open a transfered stream.</p>
</td>
        </tr>
        <tr id="PeerMessage.">
<td><h3 id="PeerMessage." class="add-link hide-from-toc">5</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
</table>

### PeerReply [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeerReply data-text="PeerReply"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=38)*
<p>Reply messages for PeerMessage, where appropriate.
The ConfigResponse message must have been sent already.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerReply.update_link_status_ack">
<td><h3 id="PeerReply.update_link_status_ack" class="add-link hide-from-toc">1</h3></td>
            <td><code>update_link_status_ack</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Acknowledge an UpdateLinkStatus message</p>
</td>
        </tr>
        <tr id="PeerReply.">
<td><h3 id="PeerReply." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
</table>

### StreamControl [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StreamControl data-text="StreamControl"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=80)*
<p>Stream control message: sent instead of usual stream frames if the frame
type is 1 (StreamControl).
TODO: consider defining the stream framing format in FIDL also.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamControl.begin_transfer">
<td><h3 id="StreamControl.begin_transfer" class="add-link hide-from-toc">1</h3></td>
            <td><code>begin_transfer</code></td>
            <td>
                <code><a class='link' href='#BeginTransfer'>BeginTransfer</a></code>
            </td>
            <td><p>A transfer is beginning: the sending node would like to transfer
control.</p>
</td>
        </tr>
        <tr id="StreamControl.ack_transfer">
<td><h3 id="StreamControl.ack_transfer" class="add-link hide-from-toc">2</h3></td>
            <td><code>ack_transfer</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Acknowledge a begin_transfer - the sender has seen a previously sent
begin_transfer, and responded to it.
This should be the last message sent on a regular stream.</p>
</td>
        </tr>
        <tr id="StreamControl.end_transfer">
<td><h3 id="StreamControl.end_transfer" class="add-link hide-from-toc">3</h3></td>
            <td><code>end_transfer</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>End a transfer - signal that a drain stream has finished draining.
This should be the last message sent on a drain stream.</p>
</td>
        </tr>
        <tr id="StreamControl.shutdown">
<td><h3 id="StreamControl.shutdown" class="add-link hide-from-toc">4</h3></td>
            <td><code>shutdown</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td><p>Shutdown the stream with some status.</p>
</td>
        </tr>
</table>

### StreamRef [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StreamRef data-text="StreamRef"}
*Defined in [fuchsia.overnet.protocol/peer_protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=105)*
<p>A StreamRef identifies a new proxied stream, and details how that stream
will come to be on the receiving node.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamRef.creating">
<td><h3 id="StreamRef.creating" class="add-link hide-from-toc">1</h3></td>
            <td><code>creating</code></td>
            <td>
                <code><a class='link' href='#StreamId'>StreamId</a></code>
            </td>
            <td><p>A new proxy is being created, and the other end of the proxy is on the
sending node. This is the simple case, and we just communicate the QUIC
stream ID that will be used to carry traffic.</p>
</td>
        </tr>
        <tr id="StreamRef.transfer_initiator">
<td><h3 id="StreamRef.transfer_initiator" class="add-link hide-from-toc">2</h3></td>
            <td><code>transfer_initiator</code></td>
            <td>
                <code><a class='link' href='#TransferInitiator'>TransferInitiator</a></code>
            </td>
            <td><p>An existing proxy is being transferred to this node. This node should
initiate communication with the peer.</p>
</td>
        </tr>
        <tr id="StreamRef.transfer_waiter">
<td><h3 id="StreamRef.transfer_waiter" class="add-link hide-from-toc">3</h3></td>
            <td><code>transfer_waiter</code></td>
            <td>
                <code><a class='link' href='#TransferWaiter'>TransferWaiter</a></code>
            </td>
            <td><p>An existing proxy is being transferred to this node. This node should
await contact from the peer.</p>
</td>
        </tr>
</table>

### ZirconHandle [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ZirconHandle data-text="ZirconHandle"}
*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=22)*
<p>A single handle to be proxied.
Not all Zircon types are supported.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ZirconHandle.channel">
<td><h3 id="ZirconHandle.channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#ChannelHandle'>ChannelHandle</a></code>
            </td>
            <td><p>A proxied channel.</p>
</td>
        </tr>
        <tr id="ZirconHandle.socket">
<td><h3 id="ZirconHandle.socket" class="add-link hide-from-toc">2</h3></td>
            <td><code>socket</code></td>
            <td>
                <code><a class='link' href='#SocketHandle'>SocketHandle</a></code>
            </td>
            <td><p>A proxied socket.</p>
</td>
        </tr>
        <tr id="ZirconHandle.event_pair">
<td><h3 id="ZirconHandle.event_pair" class="add-link hide-from-toc">3</h3></td>
            <td><code>event_pair</code></td>
            <td>
                <code><a class='link' href='#EventPairHandle'>EventPairHandle</a></code>
            </td>
            <td><p>A proxied eventpair.</p>
</td>
        </tr>
</table>


## **BITS**

### ChannelRights [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChannelRights data-text="ChannelRights"}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=72)*
<p>Channel rights.
Overnet treats rights as per-object type, to reduce the space of things that can be communicated
over its wire format. Transfer rights are always assumed present.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChannelRights.READ">
<td><h3 id="ChannelRights.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="ChannelRights.WRITE">
<td><h3 id="ChannelRights.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>2</td>
            <td></td>
        </tr>
</table>

### EventPairRights [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EventPairRights data-text="EventPairRights"}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=88)*
<p>EventPair rights.
Overnet treats rights as per-object type, to reduce the space of things that can be communicated
over its wire format. Transfer rights are always assumed present.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EventPairRights.DO_NOT_USE">
<td><h3 id="EventPairRights.DO_NOT_USE" class="add-link hide-from-toc">DO_NOT_USE</h3></td>
            <td>2147483648</td>
            <td></td>
        </tr>
</table>

### Signals [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Signals data-text="Signals"}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=95)*
<p>Signals that can be propagated.
These are deliberately chosen to be different bits than defined in Zircon, to force mapping code
to exist, and minimize the chance that Zircon ABI accidentally becomes Overnet protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Signals.USER_0">
<td><h3 id="Signals.USER_0" class="add-link hide-from-toc">USER_0</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_1">
<td><h3 id="Signals.USER_1" class="add-link hide-from-toc">USER_1</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_2">
<td><h3 id="Signals.USER_2" class="add-link hide-from-toc">USER_2</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_3">
<td><h3 id="Signals.USER_3" class="add-link hide-from-toc">USER_3</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_4">
<td><h3 id="Signals.USER_4" class="add-link hide-from-toc">USER_4</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_5">
<td><h3 id="Signals.USER_5" class="add-link hide-from-toc">USER_5</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_6">
<td><h3 id="Signals.USER_6" class="add-link hide-from-toc">USER_6</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="Signals.USER_7">
<td><h3 id="Signals.USER_7" class="add-link hide-from-toc">USER_7</h3></td>
            <td>128</td>
            <td></td>
        </tr>
</table>

### SocketRights [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SocketRights data-text="SocketRights"}
Type: <code>uint32</code>

*Defined in [fuchsia.overnet.protocol/zircon_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/zircon_proxy.fidl;l=80)*
<p>Socket rights.
Overnet treats rights as per-object type, to reduce the space of things that can be communicated
over its wire format. Transfer rights are always assumed present.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SocketRights.READ">
<td><h3 id="SocketRights.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="SocketRights.WRITE">
<td><h3 id="SocketRights.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>2</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_SERVICE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/peer_protocol.fidl;l=14">MAX_SERVICE_NAME_LENGTH</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="TRANSFER_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=22">TRANSFER_KEY_LENGTH</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Length of a transfer key.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TransferKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet.protocol/labels.fidl;l=27">TransferKey</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#TRANSFER_KEY_LENGTH'>TRANSFER_KEY_LENGTH</a></code>]</td>
            <td><p>A transfer key is used when moving a stream endpoint from one node to
another. It identifies a single transfer, should be unique (so, made from
random bytes), and should be discarded at the end of the transfer.</p>
</td>
        </tr>
</table>
