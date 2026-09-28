<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.bluetooth

<p>APIs for interacting with Bluetooth vendor and transport drivers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>


## **PROTOCOLS**

## Emulator {#Emulator}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=313)*
<p>Protocol used to emulate a Bluetooth controller that supports the standard Bluetooth HCI.
Represents the bt-emulator device protocol. A bt-emulator device is used for configuring and
publishing fake bt-hci devices.</p>


### AddBredrPeer {#Emulator.AddBredrPeer}

<p>Inserts a new BR/EDR peer device to be emulated by this controller. Once registered, the state
of the fake peer can be driven and observed using the <code>peer</code> handle.</p>
<p>A reply will be sent to acknowledge the creation of the fake peer. If a peer cannot be
initialized (e.g. due to a missing required field in <code>parameters</code> or for containing an
address that is already emulated) the <code>peer</code> handle will be closed and an error reply will
be sent.</p>
<p>The peer will appear in inquiry results and respond to requests according to its
configuration as long as the <code>peer</code> channel is open. The emulator stops emulating this peer
when the channel gets closed, which makes it no longer discoverable and not respond to any
requests.</p>



#### Request {#Emulator.AddBredrPeer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeerParameters'>PeerParameters</a></code>
            </td>
        </tr>
</table>


#### Response {#Emulator.AddBredrPeer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Emulator_AddBredrPeer_Result'>Emulator_AddBredrPeer_Result</a></code>
            </td>
        </tr>
</table>

### AddLowEnergyPeer {#Emulator.AddLowEnergyPeer}

<p>Inserts a new LE peer device to be emulated by this controller. Once registered, the state
of the fake peer can be driven and observed using the <code>peer</code> handle.</p>
<p>A reply will be sent to acknowledge the creation of the fake peer. If a peer cannot be
initialized (e.g. due to a missing required field in <code>parameters</code> or for containing an
address that is already emulated) the <code>peer</code> handle will be closed and an error reply will
be sent.</p>
<p>The peer will appear in advertising reports and respond to requests according to its
configuration as long as the <code>peer</code> channel is open. The emulator stops emulating this peer
when the channel gets closed, which makes it no longer discoverable and not respond to any
requests.</p>



#### Request {#Emulator.AddLowEnergyPeer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeerParameters'>PeerParameters</a></code>
            </td>
        </tr>
</table>


#### Response {#Emulator.AddLowEnergyPeer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Emulator_AddLowEnergyPeer_Result'>Emulator_AddLowEnergyPeer_Result</a></code>
            </td>
        </tr>
</table>

### Publish {#Emulator.Publish}

<p>Publish a bt-hci device using the provided <code>settings</code>. Each Emulator instance can only
manage a single bt-hci device. Returns Emulator.<code>HCI_ALREADY_PUBLISHED</code> if the device has
already been published.</p>



#### Request {#Emulator.Publish_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EmulatorSettings'>EmulatorSettings</a></code>
            </td>
        </tr>
</table>


#### Response {#Emulator.Publish_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Emulator_Publish_Result'>Emulator_Publish_Result</a></code>
            </td>
        </tr>
</table>

### WatchControllerParameters {#Emulator.WatchControllerParameters}

<p>Hanging get pattern for the controller parameter state will not resolve until the state has
changed from the last response.</p>



#### Request {#Emulator.WatchControllerParameters_Request}

&lt;EMPTY&gt;


#### Response {#Emulator.WatchControllerParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Emulator_WatchControllerParameters_Result'>Emulator_WatchControllerParameters_Result</a></code>
            </td>
        </tr>
</table>

### WatchLeScanStates {#Emulator.WatchLeScanStates}

<p>Returns a vector of the least to most recent states for the link layer LE scan procedure.
This method returns when there has been at least one state change since the last invocation
of this method by this client.</p>
<p>Multiple calls to this method can be outstanding at a given time. All calls will resolve in
a response as soon as there is a change to the scan state.</p>



#### Request {#Emulator.WatchLeScanStates_Request}

&lt;EMPTY&gt;


#### Response {#Emulator.WatchLeScanStates_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Emulator_WatchLeScanStates_Result'>Emulator_WatchLeScanStates_Result</a></code>
            </td>
        </tr>
</table>

### WatchLegacyAdvertisingStates {#Emulator.WatchLegacyAdvertisingStates}

<p>Returns a vector of the least to most recent states for the link layer LE legacy
advertising procedure. This method returns when there has been at least one state change
since the last invocation of this method by this client.</p>
<p>Multiple calls to this method can be outstanding at a given time. All calls will resolve in
a response as soon as there is a change to the scan state.</p>



#### Request {#Emulator.WatchLegacyAdvertisingStates_Request}

&lt;EMPTY&gt;


#### Response {#Emulator.WatchLegacyAdvertisingStates_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Emulator_WatchLegacyAdvertisingStates_Result'>Emulator_WatchLegacyAdvertisingStates_Result</a></code>
            </td>
        </tr>
</table>

## Hci {#Hci}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=131)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>


### ConfigureSco {#Hci.ConfigureSco}

<p>Configure the HCI for a SCO connection with the indicated parameters.
This must be called before sending/receiving data on the SCO channel.
Returns ZX_ERR_NOT_SUPPORTED if SCO is not supported by the current vendor or transport
driver.</p>



#### Request {#Hci.ConfigureSco_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>coding_format</code></td>
            <td>
                <code><a class='link' href='#ScoCodingFormat'>ScoCodingFormat</a></code>
            </td>
        </tr>
        <tr>
            <td><code>encoding</code></td>
            <td>
                <code><a class='link' href='#ScoEncoding'>ScoEncoding</a></code>
            </td>
        </tr>
        <tr>
            <td><code>sample_rate</code></td>
            <td>
                <code><a class='link' href='#ScoSampleRate'>ScoSampleRate</a></code>
            </td>
        </tr>
</table>


#### Response {#Hci.ConfigureSco_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_ConfigureSco_Result'>Hci_ConfigureSco_Result</a></code>
            </td>
        </tr>
</table>

### OpenAclDataChannel {#Hci.OpenAclDataChannel}

<p>Open the two-way HCI ACL data channel.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</p>



#### Request {#Hci.OpenAclDataChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Hci.OpenAclDataChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenAclDataChannel_Result'>Hci_OpenAclDataChannel_Result</a></code>
            </td>
        </tr>
</table>

### OpenCommandChannel {#Hci.OpenCommandChannel}

<p>Open the two-way HCI command channel for sending HCI commands and
receiving event packets.  Returns ZX_ERR_ALREADY_BOUND if the channel
is already open.</p>



#### Request {#Hci.OpenCommandChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Hci.OpenCommandChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenCommandChannel_Result'>Hci_OpenCommandChannel_Result</a></code>
            </td>
        </tr>
</table>

### OpenIsoDataChannel {#Hci.OpenIsoDataChannel}

<p>Opens a channel on the provided handle for sending and receiving isochronous data packets.
The zircon channel is closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.
Returns ZX_ERR_NOT_SUPPORTED if ISO is not supported by the current vendor or transport
driver.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</p>



#### Request {#Hci.OpenIsoDataChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Hci.OpenIsoDataChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenIsoDataChannel_Result'>Hci_OpenIsoDataChannel_Result</a></code>
            </td>
        </tr>
</table>

### OpenScoDataChannel {#Hci.OpenScoDataChannel}

<p>Opens a SCO channel on the provided handle. The zircon channel is
closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.
Returns ZX_ERR_NOT_SUPPORTED if SCO is not supported by the current vendor or transport
driver.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</p>



#### Request {#Hci.OpenScoDataChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Hci.OpenScoDataChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenScoDataChannel_Result'>Hci_OpenScoDataChannel_Result</a></code>
            </td>
        </tr>
</table>

### OpenSnoopChannel {#Hci.OpenSnoopChannel}

<p>Open an output-only channel for monitoring HCI traffic.
The format of each message is: [1-octet flags] [n-octet payload]
The flags octet is a bitfield with the following values defined:</p>
<ul>
<li>0x00: The payload represents a command packet sent from the host to the
controller.</li>
<li>0x01: The payload represents an event packet sent by the controller.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</li>
</ul>



#### Request {#Hci.OpenSnoopChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Hci.OpenSnoopChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenSnoopChannel_Result'>Hci_OpenSnoopChannel_Result</a></code>
            </td>
        </tr>
</table>

### ResetSco {#Hci.ResetSco}

<p>Releases resources held by an active SCO connection. Must be called
when a SCO connection is closed.
Returns ZX_ERR_NOT_SUPPORTED if SCO is not supported by the current vendor or transport
driver.</p>



#### Request {#Hci.ResetSco_Request}

&lt;EMPTY&gt;


#### Response {#Hci.ResetSco_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Hci_ResetSco_Result'>Hci_ResetSco_Result</a></code>
            </td>
        </tr>
</table>

## HciTransport {#HciTransport}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=103)*


### AckReceive {#HciTransport.AckReceive}




#### Request {#HciTransport.AckReceive_Request}

&lt;EMPTY&gt;


### ConfigureSco {#HciTransport.ConfigureSco}

<p>Establish a SCO connection. Only 1 SCO connection can be configured at a time.</p>



#### Request {#HciTransport.ConfigureSco_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HciTransportConfigureScoRequest'>HciTransportConfigureScoRequest</a></code>
            </td>
        </tr>
</table>


### OnReceive {#HciTransport.OnReceive}

<p>More than one packet event can be sent before acknowledged. Each packet must be
acknowledged with <code>AckReceive</code>. Servers should limit the number of pending acknowledgements
to avoid channel overflow. A maximum of 10 unacked packets is recommended. If a command or
SCO packet is received by the client, the client should close the protocol.</p>




#### Response {#HciTransport.OnReceive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ReceivedPacket'>ReceivedPacket</a></code>
            </td>
        </tr>
</table>

### Send {#HciTransport.Send}

<p>More than one Send can be pending simultaneously.
Prefer to limit the number of pending calls to avoid overflow.
A maximum of 10 pending calls is suggested.
If an event or SCO packet is received by the server, the server should close the protocol.</p>



#### Request {#HciTransport.Send_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SentPacket'>SentPacket</a></code>
            </td>
        </tr>
</table>


#### Response {#HciTransport.Send_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HciTransport_Send_Result'>HciTransport_Send_Result</a></code>
            </td>
        </tr>
</table>

## Peer {#Peer}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=256)*
<p>Protocol used to drive the state of a fake peer device.</p>


### AssignConnectionStatus {#Peer.AssignConnectionStatus}

<p>Assign a HCI <code>status</code> for the controller to generate in response to connection requests.
Applies to all successive HCI_Create_Connection and HCI_LE_Create_Connection commands. The
procedure is acknowledged with an empty response.</p>



#### Request {#Peer.AssignConnectionStatus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#HciError'>HciError</a></code>
            </td>
        </tr>
</table>


#### Response {#Peer.AssignConnectionStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peer_AssignConnectionStatus_Result'>Peer_AssignConnectionStatus_Result</a></code>
            </td>
        </tr>
</table>

### EmulateDisconnectionComplete {#Peer.EmulateDisconnectionComplete}

<p>Emulate disconnection. Does nothing if the peer is not connected.</p>



#### Request {#Peer.EmulateDisconnectionComplete_Request}

&lt;EMPTY&gt;


### EmulateLeConnectionComplete {#Peer.EmulateLeConnectionComplete}

<p>Emulates a LE connection event. Does nothing if the peer is already connected. The
<code>role</code> parameter determines the link layer connection role.</p>



#### Request {#Peer.EmulateLeConnectionComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ConnectionRole'>ConnectionRole</a></code>
            </td>
        </tr>
</table>


### SetDeviceClass {#Peer.SetDeviceClass}

<p>Sets the device class reported in the inquiry response for this peer during device
discovery. If the peer is not BR/EDR, the server will close with the <code>ZX_ERR_NOT_SUPPORTED</code>
epitaph.</p>



#### Request {#Peer.SetDeviceClass_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Peer.SetDeviceClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peer_SetDeviceClass_Result'>Peer_SetDeviceClass_Result</a></code>
            </td>
        </tr>
</table>

### SetLeAdvertisement {#Peer.SetLeAdvertisement}




#### Request {#Peer.SetLeAdvertisement_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeerSetLeAdvertisementRequest'>PeerSetLeAdvertisementRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Peer.SetLeAdvertisement_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peer_SetLeAdvertisement_Result'>Peer_SetLeAdvertisement_Result</a></code>
            </td>
        </tr>
</table>

### SetServiceDefinitions {#Peer.SetServiceDefinitions}

<p>Sets the peer's services that will be discoverable via Service Discovery Protocol. If the
peer is not BR/EDR, the server will close with the <code>ZX_ERR_NOT_SUPPORTED</code> epitaph.</p>



#### Request {#Peer.SetServiceDefinitions_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service_definitions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#ServiceDefinition'>ServiceDefinition</a>&gt;:32</code>
            </td>
        </tr>
</table>


#### Response {#Peer.SetServiceDefinitions_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peer_SetServiceDefinitions_Result'>Peer_SetServiceDefinitions_Result</a></code>
            </td>
        </tr>
</table>

### WatchConnectionStates {#Peer.WatchConnectionStates}

<p>Returns a vector of the least to most recent controller connection states.
This method returns when there has been a state change since the last invocation of this
method by this client.</p>
<p>Multiple calls to this method can be outstanding at a given time. All calls will resolve in
a response as soon as there is a change to the scan state.</p>



#### Request {#Peer.WatchConnectionStates_Request}

&lt;EMPTY&gt;


#### Response {#Peer.WatchConnectionStates_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peer_WatchConnectionStates_Result'>Peer_WatchConnectionStates_Result</a></code>
            </td>
        </tr>
</table>

## ScoConnection {#ScoConnection}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=61)*


### AckReceive {#ScoConnection.AckReceive}




#### Request {#ScoConnection.AckReceive_Request}

&lt;EMPTY&gt;


### OnReceive {#ScoConnection.OnReceive}

<p>More than one packet event can be sent before acknowledged. Each packet must be
acknowledged with <code>AckReceive</code>. Servers should limit the number of pending acknowledgements
to avoid channel overflow. A maximum of 10 unacked packets is recommended.</p>




#### Response {#ScoConnection.OnReceive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>packet</code></td>
            <td>
                <code>vector&lt;uint8&gt;:258</code>
            </td>
        </tr>
</table>

### Send {#ScoConnection.Send}

<p>More than one Send can be pending simultaneously.
Prefer to limit the number of pending calls to avoid overflow.
A maximum of 10 pending calls is suggested.</p>



#### Request {#ScoConnection.Send_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>packet</code></td>
            <td>
                <code>vector&lt;uint8&gt;:258</code>
            </td>
        </tr>
</table>


#### Response {#ScoConnection.Send_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScoConnection_Send_Result'>ScoConnection_Send_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#ScoConnection.Stop}

<p>The server will close the protocol when <code>Stop</code> is received. This is useful for
synchronization (e.g. before configuring another <code>ScoConnection</code>).</p>



#### Request {#ScoConnection.Stop_Request}

&lt;EMPTY&gt;


## Snoop {#Snoop}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=78)*


### AcknowledgePackets {#Snoop.AcknowledgePackets}

<p>Acknowledge packets have been received up to <code>sequence</code>.</p>



#### Request {#Snoop.AcknowledgePackets_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>sequence</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


### OnDroppedPackets {#Snoop.OnDroppedPackets}

<p>Sent by the server once after <code>AcknowledgePackets</code> is received if packets were dropped since
the last <code>OnObservePacket</code>.</p>




#### Response {#Snoop.OnDroppedPackets_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SnoopOnDroppedPacketsRequest'>SnoopOnDroppedPacketsRequest</a></code>
            </td>
        </tr>
</table>

### OnObservePacket {#Snoop.OnObservePacket}

<p>A packet has been transmitted/received. Some number of packets can be observed before the
server stalls. The server is allowed to drop packets if the client takes too long to
acknowledge packets.</p>




#### Response {#Snoop.OnObservePacket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SnoopOnObservePacketRequest'>SnoopOnObservePacketRequest</a></code>
            </td>
        </tr>
</table>

## Vendor {#Vendor}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=87)*
<p>The BtVendor protocol may be implemented by vendor drivers to support feature interrogation
and vendor command encoding.</p>


### EncodeCommand {#Vendor.EncodeCommand}

<p>Encode the vendor HCI command and return the encoded command.
See <code>VendorCommand</code> for possible commands and parameters.</p>
<ul>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> The command is not supported.</li>
<li>error <code>ZX_ERR_INVALID_ARGS</code> The parameters of the command are invalid.</li>
</ul>



#### Request {#Vendor.EncodeCommand_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#VendorCommand'>VendorCommand</a></code>
            </td>
        </tr>
</table>


#### Response {#Vendor.EncodeCommand_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vendor_EncodeCommand_Result'>Vendor_EncodeCommand_Result</a></code>
            </td>
        </tr>
</table>

### GetCrashParameters {#Vendor.GetCrashParameters}

<p>Returns parameters used by bt-snoop to record and file Bluetooth controller crash reports.
Core dump events will be redacted from snoop logs.
Returns NOT_SUPPORTED if crash dumps are not supported by this vendor.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>



#### Request {#Vendor.GetCrashParameters_Request}

&lt;EMPTY&gt;


#### Response {#Vendor.GetCrashParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vendor_GetCrashParameters_Result'>Vendor_GetCrashParameters_Result</a></code>
            </td>
        </tr>
</table>

### GetFeatures {#Vendor.GetFeatures}

<p>Returns the Vendor Features supported by this controller.</p>



#### Request {#Vendor.GetFeatures_Request}

&lt;EMPTY&gt;


#### Response {#Vendor.GetFeatures_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vendor_GetFeatures_Result'>Vendor_GetFeatures_Result</a></code>
            </td>
        </tr>
</table>

### OpenHci {#Vendor.OpenHci}

<p>No longer supported - use OpenHciTransport() instead
Open the HCI protocol to the controller.  This call may block until the
controller has been initialized.
Returns ALREADY_BOUND if another client has already connected.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>



#### Request {#Vendor.OpenHci_Request}

&lt;EMPTY&gt;


#### Response {#Vendor.OpenHci_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vendor_OpenHci_Result'>Vendor_OpenHci_Result</a></code>
            </td>
        </tr>
</table>

### OpenHciTransport {#Vendor.OpenHciTransport}

<p>Open the HciTransport protocol to the controller. This call may block until the
controller has been initialized.
Returns ALREADY_BOUND if another client has already connected.</p>



#### Request {#Vendor.OpenHciTransport_Request}

&lt;EMPTY&gt;


#### Response {#Vendor.OpenHciTransport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vendor_OpenHciTransport_Result'>Vendor_OpenHciTransport_Result</a></code>
            </td>
        </tr>
</table>

### OpenSnoop {#Vendor.OpenSnoop}

<p>Open the Snoop protocol to the transport driver.
Returns ALREADY_BOUND if another client has already connected.</p>



#### Request {#Vendor.OpenSnoop_Request}

&lt;EMPTY&gt;


#### Response {#Vendor.OpenSnoop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vendor_OpenSnoop_Result'>Vendor_OpenSnoop_Result</a></code>
            </td>
        </tr>
</table>

## VirtualController {#VirtualController}
*Defined in [fuchsia.hardware.bluetooth/virtual.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=11)*
<p>Used for spawning virtual Bluetooth devices.</p>


### CreateEmulator {#VirtualController.CreateEmulator}

<p>Creates a child device, and returns the name of the child created.</p>



#### Request {#VirtualController.CreateEmulator_Request}

&lt;EMPTY&gt;


#### Response {#VirtualController.CreateEmulator_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#VirtualController_CreateEmulator_Result'>VirtualController_CreateEmulator_Result</a></code>
            </td>
        </tr>
</table>

### CreateLoopbackDevice {#VirtualController.CreateLoopbackDevice}

<p>Creates a virtual Bluetooth serial device, speaking the BT HCI UART
protocol on the provided handle.
The zircon channel is closed in the event of an error.</p>



#### Request {#VirtualController.CreateLoopbackDevice_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#VirtualControllerCreateLoopbackDeviceRequest'>VirtualControllerCreateLoopbackDeviceRequest</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### Emulator_AddBredrPeer_Response  {#Emulator_AddBredrPeer_Response data-text="Emulator_AddBredrPeer_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=345)*

&lt;EMPTY&gt;

### Emulator_AddLowEnergyPeer_Response  {#Emulator_AddLowEnergyPeer_Response data-text="Emulator_AddLowEnergyPeer_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=331)*

&lt;EMPTY&gt;

### Emulator_Publish_Response  {#Emulator_Publish_Response data-text="Emulator_Publish_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=317)*

&lt;EMPTY&gt;

### Emulator_WatchLeScanStates_Response  {#Emulator_WatchLeScanStates_Response data-text="Emulator_WatchLeScanStates_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=358)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Emulator_WatchLeScanStates_Response.states">
            <td><code>states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LeScanState'>LeScanState</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Emulator_WatchLegacyAdvertisingStates_Response  {#Emulator_WatchLegacyAdvertisingStates_Response data-text="Emulator_WatchLegacyAdvertisingStates_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=369)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Emulator_WatchLegacyAdvertisingStates_Response.states">
            <td><code>states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LegacyAdvertisingState'>LegacyAdvertisingState</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HciTransport_Send_Response  {#HciTransport_Send_Response data-text="HciTransport_Send_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=108)*

&lt;EMPTY&gt;

### Hci_ConfigureSco_Response  {#Hci_ConfigureSco_Response data-text="Hci_ConfigureSco_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=164)*

&lt;EMPTY&gt;

### Hci_OpenAclDataChannel_Response  {#Hci_OpenAclDataChannel_Response data-text="Hci_OpenAclDataChannel_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=143)*

&lt;EMPTY&gt;

### Hci_OpenCommandChannel_Response  {#Hci_OpenCommandChannel_Response data-text="Hci_OpenCommandChannel_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=137)*

&lt;EMPTY&gt;

### Hci_OpenIsoDataChannel_Response  {#Hci_OpenIsoDataChannel_Response data-text="Hci_OpenIsoDataChannel_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=180)*

&lt;EMPTY&gt;

### Hci_OpenScoDataChannel_Response  {#Hci_OpenScoDataChannel_Response data-text="Hci_OpenScoDataChannel_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=154)*

&lt;EMPTY&gt;

### Hci_OpenSnoopChannel_Response  {#Hci_OpenSnoopChannel_Response data-text="Hci_OpenSnoopChannel_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=191)*

&lt;EMPTY&gt;

### Hci_ResetSco_Response  {#Hci_ResetSco_Response data-text="Hci_ResetSco_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=170)*

&lt;EMPTY&gt;

### Peer_AssignConnectionStatus_Response  {#Peer_AssignConnectionStatus_Response data-text="Peer_AssignConnectionStatus_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=262)*

&lt;EMPTY&gt;

### Peer_SetDeviceClass_Response  {#Peer_SetDeviceClass_Response data-text="Peer_SetDeviceClass_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=287)*

&lt;EMPTY&gt;

### Peer_SetLeAdvertisement_Response  {#Peer_SetLeAdvertisement_Response data-text="Peer_SetLeAdvertisement_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=306)*

&lt;EMPTY&gt;

### Peer_SetServiceDefinitions_Response  {#Peer_SetServiceDefinitions_Response data-text="Peer_SetServiceDefinitions_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=293)*

&lt;EMPTY&gt;

### Peer_WatchConnectionStates_Response  {#Peer_WatchConnectionStates_Response data-text="Peer_WatchConnectionStates_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=280)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Peer_WatchConnectionStates_Response.states">
            <td><code>states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ConnectionState'>ConnectionState</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ScoConnection_Send_Response  {#ScoConnection_Send_Response data-text="ScoConnection_Send_Response"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=65)*

&lt;EMPTY&gt;

### ScoPacket  {#ScoPacket data-text="ScoPacket"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=43)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ScoPacket.packet">
            <td><code>packet</code></td>
            <td>
                <code>vector&lt;uint8&gt;:258</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vendor_EncodeCommand_Response  {#Vendor_EncodeCommand_Response data-text="Vendor_EncodeCommand_Response"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=95)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vendor_EncodeCommand_Response.encoded">
            <td><code>encoded</code></td>
            <td>
                <code>vector&lt;uint8&gt;:16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vendor_OpenHciTransport_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vendor_OpenHciTransport_Response data-text="Vendor_OpenHciTransport_Response"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=111)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vendor_OpenHciTransport_Response.channel">
            <td><code>channel</code></td>
            <td>
                <code>client_end:<a class='link' href='#HciTransport'>HciTransport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vendor_OpenHci_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vendor_OpenHci_Response data-text="Vendor_OpenHci_Response"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=104)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vendor_OpenHci_Response.channel">
            <td><code>channel</code></td>
            <td>
                <code>client_end:<a class='link' href='#Hci'>Hci</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vendor_OpenSnoop_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vendor_OpenSnoop_Response data-text="Vendor_OpenSnoop_Response"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=118)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vendor_OpenSnoop_Response.channel">
            <td><code>channel</code></td>
            <td>
                <code>client_end:<a class='link' href='#Snoop'>Snoop</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VirtualController_CreateEmulator_Response  {#VirtualController_CreateEmulator_Response data-text="VirtualController_CreateEmulator_Response"}
*Defined in [fuchsia.hardware.bluetooth/virtual.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=13)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VirtualController_CreateEmulator_Response.name">
            <td><code>name</code></td>
            <td>
                <code>string:32?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### ConnectionState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionState data-text="ConnectionState"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=93)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectionState.CONNECTED">
<td><h3 id="ConnectionState.CONNECTED" class="add-link hide-from-toc">CONNECTED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ConnectionState.DISCONNECTED">
<td><h3 id="ConnectionState.DISCONNECTED" class="add-link hide-from-toc">DISCONNECTED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### EmulatorError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EmulatorError data-text="EmulatorError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=151)*
<p>Error codes that can be generated for emulator-wide configurations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EmulatorError.FAILED">
<td><h3 id="EmulatorError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="EmulatorError.HCI_ALREADY_PUBLISHED">
<td><h3 id="EmulatorError.HCI_ALREADY_PUBLISHED" class="add-link hide-from-toc">HCI_ALREADY_PUBLISHED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### EmulatorPeerError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EmulatorPeerError data-text="EmulatorPeerError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=157)*
<p>Error codes that are generated for functions that manipulate fake peers.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EmulatorPeerError.ADDRESS_REPEATED">
<td><h3 id="EmulatorPeerError.ADDRESS_REPEATED" class="add-link hide-from-toc">ADDRESS_REPEATED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="EmulatorPeerError.PARAMETERS_INVALID">
<td><h3 id="EmulatorPeerError.PARAMETERS_INVALID" class="add-link hide-from-toc">PARAMETERS_INVALID</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="EmulatorPeerError.NOT_FOUND">
<td><h3 id="EmulatorPeerError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### HciConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HciConfig data-text="HciConfig"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=110)*
<p>Pre-set HCI configurations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HciConfig.DUAL_MODE">
<td><h3 id="HciConfig.DUAL_MODE" class="add-link hide-from-toc">DUAL_MODE</h3></td>
            <td><code>1</code></td>
            <td><p>Support both BR/EDR and LE in LMP features.</p>
</td>
        </tr>
        <tr id="HciConfig.LE_ONLY">
<td><h3 id="HciConfig.LE_ONLY" class="add-link hide-from-toc">LE_ONLY</h3></td>
            <td><code>2</code></td>
            <td><p>Limits supported features and HCI commands to those that are required for LE only.</p>
</td>
        </tr>
</table>

### HciError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HciError data-text="HciError"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=18)*
<p>Defines the list of HCI protocol error codes that a Bluetooth controller can report. These
values are taken from Bluetooth Core Specification v5.4, Vol 2, Part D, Section 1.3</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HciError.SUCCESS">
<td><h3 id="HciError.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNKNOWN_COMMAND">
<td><h3 id="HciError.UNKNOWN_COMMAND" class="add-link hide-from-toc">UNKNOWN_COMMAND</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNKNOWN_CONNECTION_ID">
<td><h3 id="HciError.UNKNOWN_CONNECTION_ID" class="add-link hide-from-toc">UNKNOWN_CONNECTION_ID</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="HciError.HARDWARE_FAILURE">
<td><h3 id="HciError.HARDWARE_FAILURE" class="add-link hide-from-toc">HARDWARE_FAILURE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="HciError.PAGE_TIMEOUT">
<td><h3 id="HciError.PAGE_TIMEOUT" class="add-link hide-from-toc">PAGE_TIMEOUT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="HciError.AUTHENTICATION_FAILURE">
<td><h3 id="HciError.AUTHENTICATION_FAILURE" class="add-link hide-from-toc">AUTHENTICATION_FAILURE</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="HciError.PIN_OR_KEY_MISSING">
<td><h3 id="HciError.PIN_OR_KEY_MISSING" class="add-link hide-from-toc">PIN_OR_KEY_MISSING</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="HciError.MEMORY_CAPACITY_EXCEEDED">
<td><h3 id="HciError.MEMORY_CAPACITY_EXCEEDED" class="add-link hide-from-toc">MEMORY_CAPACITY_EXCEEDED</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_TIMEOUT">
<td><h3 id="HciError.CONNECTION_TIMEOUT" class="add-link hide-from-toc">CONNECTION_TIMEOUT</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_LIMIT_EXCEEDED">
<td><h3 id="HciError.CONNECTION_LIMIT_EXCEEDED" class="add-link hide-from-toc">CONNECTION_LIMIT_EXCEEDED</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="HciError.SYNCHRONOUS_CONNECTION_LIMIT_EXCEEDED">
<td><h3 id="HciError.SYNCHRONOUS_CONNECTION_LIMIT_EXCEEDED" class="add-link hide-from-toc">SYNCHRONOUS_CONNECTION_LIMIT_EXCEEDED</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_ALREADY_EXISTS">
<td><h3 id="HciError.CONNECTION_ALREADY_EXISTS" class="add-link hide-from-toc">CONNECTION_ALREADY_EXISTS</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="HciError.COMMAND_DISALLOWED">
<td><h3 id="HciError.COMMAND_DISALLOWED" class="add-link hide-from-toc">COMMAND_DISALLOWED</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_REJECTED_LIMITED_RESOURCES">
<td><h3 id="HciError.CONNECTION_REJECTED_LIMITED_RESOURCES" class="add-link hide-from-toc">CONNECTION_REJECTED_LIMITED_RESOURCES</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_REJECTED_SECURITY">
<td><h3 id="HciError.CONNECTION_REJECTED_SECURITY" class="add-link hide-from-toc">CONNECTION_REJECTED_SECURITY</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_REJECTED_BAD_BD_ADDR">
<td><h3 id="HciError.CONNECTION_REJECTED_BAD_BD_ADDR" class="add-link hide-from-toc">CONNECTION_REJECTED_BAD_BD_ADDR</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_ACCEPT_TIMEOUT_EXCEEDED">
<td><h3 id="HciError.CONNECTION_ACCEPT_TIMEOUT_EXCEEDED" class="add-link hide-from-toc">CONNECTION_ACCEPT_TIMEOUT_EXCEEDED</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNSUPPORTED_FEATURE_OR_PARAMETER">
<td><h3 id="HciError.UNSUPPORTED_FEATURE_OR_PARAMETER" class="add-link hide-from-toc">UNSUPPORTED_FEATURE_OR_PARAMETER</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="HciError.INVALID_HCICOMMAND_PARAMETERS">
<td><h3 id="HciError.INVALID_HCICOMMAND_PARAMETERS" class="add-link hide-from-toc">INVALID_HCICOMMAND_PARAMETERS</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="HciError.REMOTE_USER_TERMINATED_CONNECTION">
<td><h3 id="HciError.REMOTE_USER_TERMINATED_CONNECTION" class="add-link hide-from-toc">REMOTE_USER_TERMINATED_CONNECTION</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="HciError.REMOTE_DEVICE_TERMINATED_CONNECTION_LOW_RESOURCES">
<td><h3 id="HciError.REMOTE_DEVICE_TERMINATED_CONNECTION_LOW_RESOURCES" class="add-link hide-from-toc">REMOTE_DEVICE_TERMINATED_CONNECTION_LOW_RESOURCES</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="HciError.REMOTE_DEVICE_TERMINATED_CONNECTION_POWER_OFF">
<td><h3 id="HciError.REMOTE_DEVICE_TERMINATED_CONNECTION_POWER_OFF" class="add-link hide-from-toc">REMOTE_DEVICE_TERMINATED_CONNECTION_POWER_OFF</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_TERMINATED_BY_LOCAL_HOST">
<td><h3 id="HciError.CONNECTION_TERMINATED_BY_LOCAL_HOST" class="add-link hide-from-toc">CONNECTION_TERMINATED_BY_LOCAL_HOST</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="HciError.REPEATED_ATTEMPTS">
<td><h3 id="HciError.REPEATED_ATTEMPTS" class="add-link hide-from-toc">REPEATED_ATTEMPTS</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="HciError.PAIRING_NOT_ALLOWED">
<td><h3 id="HciError.PAIRING_NOT_ALLOWED" class="add-link hide-from-toc">PAIRING_NOT_ALLOWED</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNKNOWN_LMP_PDU">
<td><h3 id="HciError.UNKNOWN_LMP_PDU" class="add-link hide-from-toc">UNKNOWN_LMP_PDU</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNSUPPORTED_REMOTE_FEATURE">
<td><h3 id="HciError.UNSUPPORTED_REMOTE_FEATURE" class="add-link hide-from-toc">UNSUPPORTED_REMOTE_FEATURE</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="HciError.SCO_OFFSET_REJECTED">
<td><h3 id="HciError.SCO_OFFSET_REJECTED" class="add-link hide-from-toc">SCO_OFFSET_REJECTED</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="HciError.SCO_INTERVAL_REJECTED">
<td><h3 id="HciError.SCO_INTERVAL_REJECTED" class="add-link hide-from-toc">SCO_INTERVAL_REJECTED</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="HciError.SCO_AIR_MODE_REJECTED">
<td><h3 id="HciError.SCO_AIR_MODE_REJECTED" class="add-link hide-from-toc">SCO_AIR_MODE_REJECTED</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="HciError.INVALID_LMP_OR_LL_PARAMETERS">
<td><h3 id="HciError.INVALID_LMP_OR_LL_PARAMETERS" class="add-link hide-from-toc">INVALID_LMP_OR_LL_PARAMETERS</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNSPECIFIED_ERROR">
<td><h3 id="HciError.UNSPECIFIED_ERROR" class="add-link hide-from-toc">UNSPECIFIED_ERROR</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNSUPPORTED_LMP_OR_LL_PARAMETER_VALUE">
<td><h3 id="HciError.UNSUPPORTED_LMP_OR_LL_PARAMETER_VALUE" class="add-link hide-from-toc">UNSUPPORTED_LMP_OR_LL_PARAMETER_VALUE</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="HciError.ROLE_CHANGE_NOT_ALLOWED">
<td><h3 id="HciError.ROLE_CHANGE_NOT_ALLOWED" class="add-link hide-from-toc">ROLE_CHANGE_NOT_ALLOWED</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="HciError.LMP_OR_LL_RESPONSE_TIMEOUT">
<td><h3 id="HciError.LMP_OR_LL_RESPONSE_TIMEOUT" class="add-link hide-from-toc">LMP_OR_LL_RESPONSE_TIMEOUT</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="HciError.LMP_ERROR_TRANSACTION_COLLISION">
<td><h3 id="HciError.LMP_ERROR_TRANSACTION_COLLISION" class="add-link hide-from-toc">LMP_ERROR_TRANSACTION_COLLISION</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="HciError.LMP_PDU_NOT_ALLOWED">
<td><h3 id="HciError.LMP_PDU_NOT_ALLOWED" class="add-link hide-from-toc">LMP_PDU_NOT_ALLOWED</h3></td>
            <td><code>36</code></td>
            <td></td>
        </tr>
        <tr id="HciError.ENCRYPTION_MODE_NOT_ACCEPTABLE">
<td><h3 id="HciError.ENCRYPTION_MODE_NOT_ACCEPTABLE" class="add-link hide-from-toc">ENCRYPTION_MODE_NOT_ACCEPTABLE</h3></td>
            <td><code>37</code></td>
            <td></td>
        </tr>
        <tr id="HciError.LINK_KEY_CANNOT_BE_CHANGED">
<td><h3 id="HciError.LINK_KEY_CANNOT_BE_CHANGED" class="add-link hide-from-toc">LINK_KEY_CANNOT_BE_CHANGED</h3></td>
            <td><code>38</code></td>
            <td></td>
        </tr>
        <tr id="HciError.REQUESTED_QOS_NOT_SUPPORTED">
<td><h3 id="HciError.REQUESTED_QOS_NOT_SUPPORTED" class="add-link hide-from-toc">REQUESTED_QOS_NOT_SUPPORTED</h3></td>
            <td><code>39</code></td>
            <td></td>
        </tr>
        <tr id="HciError.INSTANT_PASSED">
<td><h3 id="HciError.INSTANT_PASSED" class="add-link hide-from-toc">INSTANT_PASSED</h3></td>
            <td><code>40</code></td>
            <td></td>
        </tr>
        <tr id="HciError.PAIRING_WITH_UNIT_KEY_NOT_SUPPORTED">
<td><h3 id="HciError.PAIRING_WITH_UNIT_KEY_NOT_SUPPORTED" class="add-link hide-from-toc">PAIRING_WITH_UNIT_KEY_NOT_SUPPORTED</h3></td>
            <td><code>41</code></td>
            <td></td>
        </tr>
        <tr id="HciError.DIFFERENT_TRANSACTION_COLLISION">
<td><h3 id="HciError.DIFFERENT_TRANSACTION_COLLISION" class="add-link hide-from-toc">DIFFERENT_TRANSACTION_COLLISION</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="HciError.RESERVED0">
<td><h3 id="HciError.RESERVED0" class="add-link hide-from-toc">RESERVED0</h3></td>
            <td><code>43</code></td>
            <td></td>
        </tr>
        <tr id="HciError.QOS_UNACCEPTABLE_PARAMETER">
<td><h3 id="HciError.QOS_UNACCEPTABLE_PARAMETER" class="add-link hide-from-toc">QOS_UNACCEPTABLE_PARAMETER</h3></td>
            <td><code>44</code></td>
            <td></td>
        </tr>
        <tr id="HciError.QOS_REJECTED">
<td><h3 id="HciError.QOS_REJECTED" class="add-link hide-from-toc">QOS_REJECTED</h3></td>
            <td><code>45</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CHANNEL_CLASSIFICATION_NOT_SUPPORTED">
<td><h3 id="HciError.CHANNEL_CLASSIFICATION_NOT_SUPPORTED" class="add-link hide-from-toc">CHANNEL_CLASSIFICATION_NOT_SUPPORTED</h3></td>
            <td><code>46</code></td>
            <td></td>
        </tr>
        <tr id="HciError.INSUFFICIENT_SECURITY">
<td><h3 id="HciError.INSUFFICIENT_SECURITY" class="add-link hide-from-toc">INSUFFICIENT_SECURITY</h3></td>
            <td><code>47</code></td>
            <td></td>
        </tr>
        <tr id="HciError.PARAMETER_OUT_OF_MANDATORY_RANGE">
<td><h3 id="HciError.PARAMETER_OUT_OF_MANDATORY_RANGE" class="add-link hide-from-toc">PARAMETER_OUT_OF_MANDATORY_RANGE</h3></td>
            <td><code>48</code></td>
            <td></td>
        </tr>
        <tr id="HciError.RESERVED1">
<td><h3 id="HciError.RESERVED1" class="add-link hide-from-toc">RESERVED1</h3></td>
            <td><code>49</code></td>
            <td></td>
        </tr>
        <tr id="HciError.ROLE_SWITCH_PENDING">
<td><h3 id="HciError.ROLE_SWITCH_PENDING" class="add-link hide-from-toc">ROLE_SWITCH_PENDING</h3></td>
            <td><code>50</code></td>
            <td></td>
        </tr>
        <tr id="HciError.RESERVED2">
<td><h3 id="HciError.RESERVED2" class="add-link hide-from-toc">RESERVED2</h3></td>
            <td><code>51</code></td>
            <td></td>
        </tr>
        <tr id="HciError.RESERVED_SLOT_VIOLATION">
<td><h3 id="HciError.RESERVED_SLOT_VIOLATION" class="add-link hide-from-toc">RESERVED_SLOT_VIOLATION</h3></td>
            <td><code>52</code></td>
            <td></td>
        </tr>
        <tr id="HciError.ROLE_SWITCH_FAILED">
<td><h3 id="HciError.ROLE_SWITCH_FAILED" class="add-link hide-from-toc">ROLE_SWITCH_FAILED</h3></td>
            <td><code>53</code></td>
            <td></td>
        </tr>
        <tr id="HciError.EXTENDED_INQUIRY_RESPONSE_TOO_LARGE">
<td><h3 id="HciError.EXTENDED_INQUIRY_RESPONSE_TOO_LARGE" class="add-link hide-from-toc">EXTENDED_INQUIRY_RESPONSE_TOO_LARGE</h3></td>
            <td><code>54</code></td>
            <td></td>
        </tr>
        <tr id="HciError.SECURE_SIMPLE_PAIRING_NOT_SUPPORTED_BY_HOST">
<td><h3 id="HciError.SECURE_SIMPLE_PAIRING_NOT_SUPPORTED_BY_HOST" class="add-link hide-from-toc">SECURE_SIMPLE_PAIRING_NOT_SUPPORTED_BY_HOST</h3></td>
            <td><code>55</code></td>
            <td></td>
        </tr>
        <tr id="HciError.HOST_BUSY_PAIRING">
<td><h3 id="HciError.HOST_BUSY_PAIRING" class="add-link hide-from-toc">HOST_BUSY_PAIRING</h3></td>
            <td><code>56</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_REJECTED_NO_SUITABLE_CHANNEL_FOUND">
<td><h3 id="HciError.CONNECTION_REJECTED_NO_SUITABLE_CHANNEL_FOUND" class="add-link hide-from-toc">CONNECTION_REJECTED_NO_SUITABLE_CHANNEL_FOUND</h3></td>
            <td><code>57</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONTROLLER_BUSY">
<td><h3 id="HciError.CONTROLLER_BUSY" class="add-link hide-from-toc">CONTROLLER_BUSY</h3></td>
            <td><code>58</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNACCEPTABLE_CONNECTION_PARAMETERS">
<td><h3 id="HciError.UNACCEPTABLE_CONNECTION_PARAMETERS" class="add-link hide-from-toc">UNACCEPTABLE_CONNECTION_PARAMETERS</h3></td>
            <td><code>59</code></td>
            <td></td>
        </tr>
        <tr id="HciError.DIRECTED_ADVERTISING_TIMEOUT">
<td><h3 id="HciError.DIRECTED_ADVERTISING_TIMEOUT" class="add-link hide-from-toc">DIRECTED_ADVERTISING_TIMEOUT</h3></td>
            <td><code>60</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_TERMINATED_MIC_FAILURE">
<td><h3 id="HciError.CONNECTION_TERMINATED_MIC_FAILURE" class="add-link hide-from-toc">CONNECTION_TERMINATED_MIC_FAILURE</h3></td>
            <td><code>61</code></td>
            <td></td>
        </tr>
        <tr id="HciError.CONNECTION_FAILED_TO_BE_ESTABLISHED">
<td><h3 id="HciError.CONNECTION_FAILED_TO_BE_ESTABLISHED" class="add-link hide-from-toc">CONNECTION_FAILED_TO_BE_ESTABLISHED</h3></td>
            <td><code>62</code></td>
            <td></td>
        </tr>
        <tr id="HciError.MAC_CONNECTION_FAILED">
<td><h3 id="HciError.MAC_CONNECTION_FAILED" class="add-link hide-from-toc">MAC_CONNECTION_FAILED</h3></td>
            <td><code>63</code></td>
            <td></td>
        </tr>
        <tr id="HciError.COARSE_CLOCK_ADJUSTMENT_REJECTED">
<td><h3 id="HciError.COARSE_CLOCK_ADJUSTMENT_REJECTED" class="add-link hide-from-toc">COARSE_CLOCK_ADJUSTMENT_REJECTED</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="HciError.TYPE0_SUBMAP_NOT_DEFINED">
<td><h3 id="HciError.TYPE0_SUBMAP_NOT_DEFINED" class="add-link hide-from-toc">TYPE0_SUBMAP_NOT_DEFINED</h3></td>
            <td><code>65</code></td>
            <td></td>
        </tr>
        <tr id="HciError.UNKNOWN_ADVERTISING_IDENTIFIER">
<td><h3 id="HciError.UNKNOWN_ADVERTISING_IDENTIFIER" class="add-link hide-from-toc">UNKNOWN_ADVERTISING_IDENTIFIER</h3></td>
            <td><code>66</code></td>
            <td></td>
        </tr>
        <tr id="HciError.LIMIT_REACHED">
<td><h3 id="HciError.LIMIT_REACHED" class="add-link hide-from-toc">LIMIT_REACHED</h3></td>
            <td><code>67</code></td>
            <td></td>
        </tr>
        <tr id="HciError.OPERATION_CANCELLED_BY_HOST">
<td><h3 id="HciError.OPERATION_CANCELLED_BY_HOST" class="add-link hide-from-toc">OPERATION_CANCELLED_BY_HOST</h3></td>
            <td><code>68</code></td>
            <td></td>
        </tr>
        <tr id="HciError.PACKET_TOO_LONG">
<td><h3 id="HciError.PACKET_TOO_LONG" class="add-link hide-from-toc">PACKET_TOO_LONG</h3></td>
            <td><code>69</code></td>
            <td></td>
        </tr>
        <tr id="HciError.TOO_LATE">
<td><h3 id="HciError.TOO_LATE" class="add-link hide-from-toc">TOO_LATE</h3></td>
            <td><code>70</code></td>
            <td></td>
        </tr>
        <tr id="HciError.TOO_EARLY">
<td><h3 id="HciError.TOO_EARLY" class="add-link hide-from-toc">TOO_EARLY</h3></td>
            <td><code>71</code></td>
            <td></td>
        </tr>
</table>

### LegacyAdvertisingType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LegacyAdvertisingType data-text="LegacyAdvertisingType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=215)*
<p>LE legacy advertising types from Bluetooth Core Specification v5.4, Vol 4, Part E, 7.8.5.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LegacyAdvertisingType.ADV_IND">
<td><h3 id="LegacyAdvertisingType.ADV_IND" class="add-link hide-from-toc">ADV_IND</h3></td>
            <td><code>0</code></td>
            <td><p>Connectable and scannable.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingType.ADV_DIRECT_IND">
<td><h3 id="LegacyAdvertisingType.ADV_DIRECT_IND" class="add-link hide-from-toc">ADV_DIRECT_IND</h3></td>
            <td><code>1</code></td>
            <td><p>Connectable, high-duty cycle, directed.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingType.ADV_SCAN_IND">
<td><h3 id="LegacyAdvertisingType.ADV_SCAN_IND" class="add-link hide-from-toc">ADV_SCAN_IND</h3></td>
            <td><code>2</code></td>
            <td><p>Scannable, undirected.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingType.ADV_NONCONN_IND">
<td><h3 id="LegacyAdvertisingType.ADV_NONCONN_IND" class="add-link hide-from-toc">ADV_NONCONN_IND</h3></td>
            <td><code>3</code></td>
            <td><p>Non-connectable, undirected</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingType.SCAN_RSP">
<td><h3 id="LegacyAdvertisingType.SCAN_RSP" class="add-link hide-from-toc">SCAN_RSP</h3></td>
            <td><code>4</code></td>
            <td><p>Scan response</p>
</td>
        </tr>
</table>

### PacketDirection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PacketDirection data-text="PacketDirection"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=56)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PacketDirection.HOST_TO_CONTROLLER">
<td><h3 id="PacketDirection.HOST_TO_CONTROLLER" class="add-link hide-from-toc">HOST_TO_CONTROLLER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="PacketDirection.CONTROLLER_TO_HOST">
<td><h3 id="PacketDirection.CONTROLLER_TO_HOST" class="add-link hide-from-toc">CONTROLLER_TO_HOST</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### ScoCodingFormat [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScoCodingFormat data-text="ScoCodingFormat"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=8)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScoCodingFormat.CVSD">
<td><h3 id="ScoCodingFormat.CVSD" class="add-link hide-from-toc">CVSD</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ScoCodingFormat.MSBC">
<td><h3 id="ScoCodingFormat.MSBC" class="add-link hide-from-toc">MSBC</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### ScoEncoding [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScoEncoding data-text="ScoEncoding"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=13)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScoEncoding.BITS_8">
<td><h3 id="ScoEncoding.BITS_8" class="add-link hide-from-toc">BITS_8</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ScoEncoding.BITS_16">
<td><h3 id="ScoEncoding.BITS_16" class="add-link hide-from-toc">BITS_16</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### ScoSampleRate [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScoSampleRate data-text="ScoSampleRate"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=18)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScoSampleRate.KHZ_8">
<td><h3 id="ScoSampleRate.KHZ_8" class="add-link hide-from-toc">KHZ_8</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ScoSampleRate.KHZ_16">
<td><h3 id="ScoSampleRate.KHZ_16" class="add-link hide-from-toc">KHZ_16</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### VendorAclDirection [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VendorAclDirection data-text="VendorAclDirection"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=47)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VendorAclDirection.SOURCE">
<td><h3 id="VendorAclDirection.SOURCE" class="add-link hide-from-toc">SOURCE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VendorAclDirection.SINK">
<td><h3 id="VendorAclDirection.SINK" class="add-link hide-from-toc">SINK</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### VendorAclPriority [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VendorAclPriority data-text="VendorAclPriority"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=42)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VendorAclPriority.NORMAL">
<td><h3 id="VendorAclPriority.NORMAL" class="add-link hide-from-toc">NORMAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VendorAclPriority.HIGH">
<td><h3 id="VendorAclPriority.HIGH" class="add-link hide-from-toc">HIGH</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### AclBufferSettings  {#AclBufferSettings data-text="AclBufferSettings"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=119)*
<p>The HCI ACL data flow-control parameters.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AclBufferSettings.data_packet_length">
<td><h3 id="AclBufferSettings.data_packet_length" class="add-link hide-from-toc">1</h3></td>
            <td><code>data_packet_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>ACL frame MTU in bytes.</p>
</td>
        </tr>
        <tr id="AclBufferSettings.total_num_data_packets">
<td><h3 id="AclBufferSettings.total_num_data_packets" class="add-link hide-from-toc">2</h3></td>
            <td><code>total_num_data_packets</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The maximum number of ACL frames that the controller can buffer.</p>
</td>
        </tr>
</table>

### AdvertisingData  {#AdvertisingData data-text="AdvertisingData"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=163)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdvertisingData.data">
<td><h3 id="AdvertisingData.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:31</code>
            </td>
            <td></td>
        </tr>
</table>

### AndroidVendorSupport  {#AndroidVendorSupport data-text="AndroidVendorSupport"}


*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=15)*
<p>Indicates support for Android Vendor Extensions
If empty, Android HCI Extensions are supported but the version is unspecified.
The version should be detected using the LE Get Vendor Capabilities Command.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AndroidVendorSupport.major_version">
<td><h3 id="AndroidVendorSupport.major_version" class="add-link hide-from-toc">1</h3></td>
            <td><code>major_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="AndroidVendorSupport.minor_version">
<td><h3 id="AndroidVendorSupport.minor_version" class="add-link hide-from-toc">2</h3></td>
            <td><code>minor_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
</table>

### AudioOffloadSettings  {#AudioOffloadSettings data-text="AudioOffloadSettings"}


*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=23)*
<p>Various settings for audio offload data paths, which vary by controller
manufacturer and firmware version.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioOffloadSettings.sco_offload_index">
<td><h3 id="AudioOffloadSettings.sco_offload_index" class="add-link hide-from-toc">1</h3></td>
            <td><code>sco_offload_index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The index to use when SCO OFFLOAD DataPath is requested.</p>
</td>
        </tr>
</table>

### ControllerParameters  {#ControllerParameters data-text="ControllerParameters"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=182)*
<p>Contains Bluetooth controller &amp; baseband parameters that are writable by the host but don't
fall under a particular procedural category (as are those defined below).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerParameters.local_name">
<td><h3 id="ControllerParameters.local_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>local_name</code></td>
            <td>
                <code>string:248</code>
            </td>
            <td><p>The local name used for the Link Layer name discovery procedure. This parameter only applies
for the BR/EDR transport. In LE, the local name is provided as an advertising parameter and
via GATT.</p>
</td>
        </tr>
        <tr id="ControllerParameters.device_class">
<td><h3 id="ControllerParameters.device_class" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceClass'>DeviceClass</a></code>
            </td>
            <td><p>The local "Class of Device" used during the BR/EDR inquiry procedure.</p>
</td>
        </tr>
</table>

### EmulatorSettings  {#EmulatorSettings data-text="EmulatorSettings"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=128)*
<p>Controller settings used by the emulator.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EmulatorSettings.address">
<td><h3 id="EmulatorSettings.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The <code>BD_ADDR</code> (BR/EDR) or LE Public Device Address. Defaults to "00:00:00:00:00:00".</p>
</td>
        </tr>
        <tr id="EmulatorSettings.hci_config">
<td><h3 id="EmulatorSettings.hci_config" class="add-link hide-from-toc">2</h3></td>
            <td><code>hci_config</code></td>
            <td>
                <code><a class='link' href='#HciConfig'>HciConfig</a></code>
            </td>
            <td><p>Supported HCI command configuration. Defaults to "<code>DUAL_MODE</code>".</p>
</td>
        </tr>
        <tr id="EmulatorSettings.extended_advertising">
<td><h3 id="EmulatorSettings.extended_advertising" class="add-link hide-from-toc">3</h3></td>
            <td><code>extended_advertising</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the 5.0 extended advertising features are supported. Defaults to "false".</p>
</td>
        </tr>
        <tr id="EmulatorSettings.acl_buffer_settings">
<td><h3 id="EmulatorSettings.acl_buffer_settings" class="add-link hide-from-toc">4</h3></td>
            <td><code>acl_buffer_settings</code></td>
            <td>
                <code><a class='link' href='#AclBufferSettings'>AclBufferSettings</a></code>
            </td>
            <td><p>The ACL-U data buffer settings. Defaults to
data_packet_length: 1024
total_num_data_packets: 5
IF <code>hci_config</code> is set to <code>DUAL_MODE</code>. Defaults to null otherwise.</p>
</td>
        </tr>
        <tr id="EmulatorSettings.le_acl_buffer_settings">
<td><h3 id="EmulatorSettings.le_acl_buffer_settings" class="add-link hide-from-toc">5</h3></td>
            <td><code>le_acl_buffer_settings</code></td>
            <td>
                <code><a class='link' href='#AclBufferSettings'>AclBufferSettings</a></code>
            </td>
            <td><p>The LE-U ACL data buffer settings. Defaults to
data_packet_length: 251
total_num_data_packets: 5</p>
</td>
        </tr>
</table>

### HciTransportConfigureScoRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HciTransportConfigureScoRequest data-text="HciTransportConfigureScoRequest"}


*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=118)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HciTransportConfigureScoRequest.coding_format">
<td><h3 id="HciTransportConfigureScoRequest.coding_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>coding_format</code></td>
            <td>
                <code><a class='link' href='#ScoCodingFormat'>ScoCodingFormat</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="HciTransportConfigureScoRequest.encoding">
<td><h3 id="HciTransportConfigureScoRequest.encoding" class="add-link hide-from-toc">2</h3></td>
            <td><code>encoding</code></td>
            <td>
                <code><a class='link' href='#ScoEncoding'>ScoEncoding</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="HciTransportConfigureScoRequest.sample_rate">
<td><h3 id="HciTransportConfigureScoRequest.sample_rate" class="add-link hide-from-toc">3</h3></td>
            <td><code>sample_rate</code></td>
            <td>
                <code><a class='link' href='#ScoSampleRate'>ScoSampleRate</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="HciTransportConfigureScoRequest.connection">
<td><h3 id="HciTransportConfigureScoRequest.connection" class="add-link hide-from-toc">4</h3></td>
            <td><code>connection</code></td>
            <td>
                <code>server_end:<a class='link' href='#ScoConnection'>ScoConnection</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### LeScanState  {#LeScanState data-text="LeScanState"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=193)*
<p>Represents the LE scan state. The fields are present if scan parameters have been configured.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LeScanState.enabled">
<td><h3 id="LeScanState.enabled" class="add-link hide-from-toc">1</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if a scan is enabled.</p>
</td>
        </tr>
        <tr id="LeScanState.active">
<td><h3 id="LeScanState.active" class="add-link hide-from-toc">2</h3></td>
            <td><code>active</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if an active scan is enabled. Otherwise the scan is passive.</p>
</td>
        </tr>
        <tr id="LeScanState.interval">
<td><h3 id="LeScanState.interval" class="add-link hide-from-toc">3</h3></td>
            <td><code>interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The scan interval and window parameters. These are defined in Bluetooth controller
"timeslices" where 1 slice = 0.625 ms. Valid values range from 0x4 (2.5 ms) to 0x4000 (10.24
ms).</p>
</td>
        </tr>
        <tr id="LeScanState.window">
<td><h3 id="LeScanState.window" class="add-link hide-from-toc">4</h3></td>
            <td><code>window</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="LeScanState.filter_duplicates">
<td><h3 id="LeScanState.filter_duplicates" class="add-link hide-from-toc">5</h3></td>
            <td><code>filter_duplicates</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if duplicate filtering has been enabled.</p>
</td>
        </tr>
        <tr id="LeScanState.address_type">
<td><h3 id="LeScanState.address_type" class="add-link hide-from-toc">6</h3></td>
            <td><code>address_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#AddressType'>AddressType</a></code>
            </td>
            <td><p>The type of local device address used.</p>
</td>
        </tr>
</table>

### LegacyAdvertisingState  {#LegacyAdvertisingState data-text="LegacyAdvertisingState"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=233)*
<p>Controller parameters for legacy advertising.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LegacyAdvertisingState.enabled">
<td><h3 id="LegacyAdvertisingState.enabled" class="add-link hide-from-toc">1</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if advertising has been enabled using the HCI_LE_Set_Advertising_Enable command.
This field is always present.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingState.type">
<td><h3 id="LegacyAdvertisingState.type" class="add-link hide-from-toc">2</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#LegacyAdvertisingType'>LegacyAdvertisingType</a></code>
            </td>
            <td><p>The most recently configured advertising type. This field is always present. Defaults to
<a class='link' href='../fuchsia.hardware.bluetooth/'>fuchsia.hardware.bluetooth</a>/<a class='link' href='../fuchsia.hardware.bluetooth/#LegacyAdvertisingType.ADV_IND'>LegacyAdvertisingType.ADV_IND</a>.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingState.address_type">
<td><h3 id="LegacyAdvertisingState.address_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>address_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#AddressType'>AddressType</a></code>
            </td>
            <td><p>The LE address type being used for advertising. This field is always present. Defaults to
<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#AddressType.PUBLIC'>AddressType.PUBLIC</a>.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingState.interval_min">
<td><h3 id="LegacyAdvertisingState.interval_min" class="add-link hide-from-toc">4</h3></td>
            <td><code>interval_min</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The host-specified advertising interval range parameters. Present only if configured.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingState.interval_max">
<td><h3 id="LegacyAdvertisingState.interval_max" class="add-link hide-from-toc">5</h3></td>
            <td><code>interval_max</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="LegacyAdvertisingState.advertising_data">
<td><h3 id="LegacyAdvertisingState.advertising_data" class="add-link hide-from-toc">6</h3></td>
            <td><code>advertising_data</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td><p>Any configured advertising and scan response data. Present only if either field is non-zero.</p>
</td>
        </tr>
        <tr id="LegacyAdvertisingState.scan_response">
<td><h3 id="LegacyAdvertisingState.scan_response" class="add-link hide-from-toc">7</h3></td>
            <td><code>scan_response</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PeerParameters [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PeerParameters data-text="PeerParameters"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=168)*
<p>Parameters used to emulate a peer's behavior over the BR/EDR/Low Energy transport.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerParameters.address">
<td><h3 id="PeerParameters.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The public BR/EDR BD_ADDR address of a peer. This field is mandatory.</p>
</td>
        </tr>
        <tr id="PeerParameters.connectable">
<td><h3 id="PeerParameters.connectable" class="add-link hide-from-toc">2</h3></td>
            <td><code>connectable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When present and true, the peer will send connectable advertisements and accept connection
requests. The peer will ignore connection requests if not connectable.</p>
</td>
        </tr>
        <tr id="PeerParameters.channel">
<td><h3 id="PeerParameters.channel" class="add-link hide-from-toc">3</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Peer'>Peer</a></code>
            </td>
            <td><p>Server end of channel bound to Peer protocol.</p>
</td>
        </tr>
</table>

### PeerSetLeAdvertisementRequest  {#PeerSetLeAdvertisementRequest data-text="PeerSetLeAdvertisementRequest"}


*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=295)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerSetLeAdvertisementRequest.le_address">
<td><h3 id="PeerSetLeAdvertisementRequest.le_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>le_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The LE address of the peer.</p>
</td>
        </tr>
        <tr id="PeerSetLeAdvertisementRequest.advertisement">
<td><h3 id="PeerSetLeAdvertisementRequest.advertisement" class="add-link hide-from-toc">2</h3></td>
            <td><code>advertisement</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td><p>The advertising data contents. If not present, the advertising data sent by this peer
will be empty.</p>
</td>
        </tr>
        <tr id="PeerSetLeAdvertisementRequest.scan_response">
<td><h3 id="PeerSetLeAdvertisementRequest.scan_response" class="add-link hide-from-toc">3</h3></td>
            <td><code>scan_response</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td><p>The scan response data contents. When present, the fake controller will generate
scannable advertising packets and scan response events.</p>
</td>
        </tr>
</table>

### SnoopOnDroppedPacketsRequest  {#SnoopOnDroppedPacketsRequest data-text="SnoopOnDroppedPacketsRequest"}


*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=97)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SnoopOnDroppedPacketsRequest.sent">
<td><h3 id="SnoopOnDroppedPacketsRequest.sent" class="add-link hide-from-toc">1</h3></td>
            <td><code>sent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopOnDroppedPacketsRequest.received">
<td><h3 id="SnoopOnDroppedPacketsRequest.received" class="add-link hide-from-toc">2</h3></td>
            <td><code>received</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>

### SnoopOnObservePacketRequest  {#SnoopOnObservePacketRequest data-text="SnoopOnObservePacketRequest"}


*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=82)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SnoopOnObservePacketRequest.sequence">
<td><h3 id="SnoopOnObservePacketRequest.sequence" class="add-link hide-from-toc">1</h3></td>
            <td><code>sequence</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Monotonically increasing packet count. Used for flow control in conjunction with
<code>OnAcknowledgePackets</code>.</p>
</td>
        </tr>
        <tr id="SnoopOnObservePacketRequest.direction">
<td><h3 id="SnoopOnObservePacketRequest.direction" class="add-link hide-from-toc">2</h3></td>
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#PacketDirection'>PacketDirection</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopOnObservePacketRequest.packet">
<td><h3 id="SnoopOnObservePacketRequest.packet" class="add-link hide-from-toc">3</h3></td>
            <td><code>packet</code></td>
            <td>
                <code><a class='link' href='#SnoopPacket'>SnoopPacket</a></code>
            </td>
            <td></td>
        </tr>
</table>

### VendorCrashParameters  {#VendorCrashParameters data-text="VendorCrashParameters"}


*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=70)*
<p>Parameters for filing controller crash reports.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VendorCrashParameters.crash_events">
<td><h3 id="VendorCrashParameters.crash_events" class="add-link hide-from-toc">1</h3></td>
            <td><code>crash_events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VendorCrashEventPrefix'>VendorCrashEventPrefix</a>&gt;</code>
            </td>
            <td><p>The prefixes of the vendor event payloads to match. For example, this could
be the subevent code. If the prefix is empty, all vendor debug events will be
treated as crash events.
Required. At least one prefix must be specified.</p>
</td>
        </tr>
        <tr id="VendorCrashParameters.program_name">
<td><h3 id="VendorCrashParameters.program_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>program_name</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The program name to use in the crash report.
Required.</p>
</td>
        </tr>
        <tr id="VendorCrashParameters.crash_signature">
<td><h3 id="VendorCrashParameters.crash_signature" class="add-link hide-from-toc">3</h3></td>
            <td><code>crash_signature</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>The signature to use in the crash report.
Must match [a-z][a-z-]&#42; i.e. only lowercase letters and hyphens.
Required.</p>
</td>
        </tr>
</table>

### VendorFeatures  {#VendorFeatures data-text="VendorFeatures"}


*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=29)*
<p>Table of features supported by the vendor.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VendorFeatures.acl_priority_command">
<td><h3 id="VendorFeatures.acl_priority_command" class="add-link hide-from-toc">1</h3></td>
            <td><code>acl_priority_command</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Supports the SetAclPriority command
If missing, the command is not supported.</p>
</td>
        </tr>
        <tr id="VendorFeatures.android_vendor_extensions">
<td><h3 id="VendorFeatures.android_vendor_extensions" class="add-link hide-from-toc">2</h3></td>
            <td><code>android_vendor_extensions</code></td>
            <td>
                <code><a class='link' href='#AndroidVendorSupport'>AndroidVendorSupport</a></code>
            </td>
            <td><p>Supports Android Vendor Extensions
If missing, Android Vendor Extensions are not supported.</p>
</td>
        </tr>
        <tr id="VendorFeatures.audio_offload_settings">
<td><h3 id="VendorFeatures.audio_offload_settings" class="add-link hide-from-toc">3</h3></td>
            <td><code>audio_offload_settings</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadSettings'>AudioOffloadSettings</a></code>
            </td>
            <td><p>Specify some alternative settings for audio offload paths.
If missing, use the reasonable defaults or configured settings.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
</table>

### VendorSetAclPriorityParams  {#VendorSetAclPriorityParams data-text="VendorSetAclPriorityParams"}


*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=52)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VendorSetAclPriorityParams.connection_handle">
<td><h3 id="VendorSetAclPriorityParams.connection_handle" class="add-link hide-from-toc">1</h3></td>
            <td><code>connection_handle</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The ACL connection handle which is requested to be prioritized.</p>
</td>
        </tr>
        <tr id="VendorSetAclPriorityParams.priority">
<td><h3 id="VendorSetAclPriorityParams.priority" class="add-link hide-from-toc">2</h3></td>
            <td><code>priority</code></td>
            <td>
                <code><a class='link' href='#VendorAclPriority'>VendorAclPriority</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="VendorSetAclPriorityParams.direction">
<td><h3 id="VendorSetAclPriorityParams.direction" class="add-link hide-from-toc">3</h3></td>
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#VendorAclDirection'>VendorAclDirection</a></code>
            </td>
            <td><p>The direction data should be prioritized in. May not be supported by all
vendors. Ignored when priority is normal.</p>
</td>
        </tr>
</table>

### VirtualControllerCreateLoopbackDeviceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VirtualControllerCreateLoopbackDeviceRequest data-text="VirtualControllerCreateLoopbackDeviceRequest"}


*Defined in [fuchsia.hardware.bluetooth/virtual.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=20)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VirtualControllerCreateLoopbackDeviceRequest.uart_channel">
<td><h3 id="VirtualControllerCreateLoopbackDeviceRequest.uart_channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>uart_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Emulator_AddBredrPeer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Emulator_AddBredrPeer_Result data-text="Emulator_AddBredrPeer_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=345)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Emulator_AddBredrPeer_Result.response">
<td><h3 id="Emulator_AddBredrPeer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Emulator_AddBredrPeer_Response'>Emulator_AddBredrPeer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_AddBredrPeer_Result.err">
<td><h3 id="Emulator_AddBredrPeer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EmulatorPeerError'>EmulatorPeerError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_AddBredrPeer_Result.framework_err">
<td><h3 id="Emulator_AddBredrPeer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Emulator_AddLowEnergyPeer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Emulator_AddLowEnergyPeer_Result data-text="Emulator_AddLowEnergyPeer_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=331)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Emulator_AddLowEnergyPeer_Result.response">
<td><h3 id="Emulator_AddLowEnergyPeer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Emulator_AddLowEnergyPeer_Response'>Emulator_AddLowEnergyPeer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_AddLowEnergyPeer_Result.err">
<td><h3 id="Emulator_AddLowEnergyPeer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EmulatorPeerError'>EmulatorPeerError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_AddLowEnergyPeer_Result.framework_err">
<td><h3 id="Emulator_AddLowEnergyPeer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Emulator_Publish_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Emulator_Publish_Result data-text="Emulator_Publish_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=317)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Emulator_Publish_Result.response">
<td><h3 id="Emulator_Publish_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Emulator_Publish_Response'>Emulator_Publish_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_Publish_Result.err">
<td><h3 id="Emulator_Publish_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EmulatorError'>EmulatorError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_Publish_Result.framework_err">
<td><h3 id="Emulator_Publish_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Emulator_WatchControllerParameters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Emulator_WatchControllerParameters_Result data-text="Emulator_WatchControllerParameters_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=349)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Emulator_WatchControllerParameters_Result.response">
<td><h3 id="Emulator_WatchControllerParameters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ControllerParameters'>ControllerParameters</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_WatchControllerParameters_Result.framework_err">
<td><h3 id="Emulator_WatchControllerParameters_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Emulator_WatchLeScanStates_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Emulator_WatchLeScanStates_Result data-text="Emulator_WatchLeScanStates_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=358)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Emulator_WatchLeScanStates_Result.response">
<td><h3 id="Emulator_WatchLeScanStates_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Emulator_WatchLeScanStates_Response'>Emulator_WatchLeScanStates_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_WatchLeScanStates_Result.framework_err">
<td><h3 id="Emulator_WatchLeScanStates_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Emulator_WatchLegacyAdvertisingStates_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Emulator_WatchLegacyAdvertisingStates_Result data-text="Emulator_WatchLegacyAdvertisingStates_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=369)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Emulator_WatchLegacyAdvertisingStates_Result.response">
<td><h3 id="Emulator_WatchLegacyAdvertisingStates_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Emulator_WatchLegacyAdvertisingStates_Response'>Emulator_WatchLegacyAdvertisingStates_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Emulator_WatchLegacyAdvertisingStates_Result.framework_err">
<td><h3 id="Emulator_WatchLegacyAdvertisingStates_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### HciTransport_Send_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#HciTransport_Send_Result data-text="HciTransport_Send_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=108)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HciTransport_Send_Result.response">
<td><h3 id="HciTransport_Send_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HciTransport_Send_Response'>HciTransport_Send_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HciTransport_Send_Result.framework_err">
<td><h3 id="HciTransport_Send_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_ConfigureSco_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_ConfigureSco_Result data-text="Hci_ConfigureSco_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=164)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_ConfigureSco_Result.response">
<td><h3 id="Hci_ConfigureSco_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_ConfigureSco_Response'>Hci_ConfigureSco_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_ConfigureSco_Result.err">
<td><h3 id="Hci_ConfigureSco_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_ConfigureSco_Result.framework_err">
<td><h3 id="Hci_ConfigureSco_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_OpenAclDataChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_OpenAclDataChannel_Result data-text="Hci_OpenAclDataChannel_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=143)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_OpenAclDataChannel_Result.response">
<td><h3 id="Hci_OpenAclDataChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenAclDataChannel_Response'>Hci_OpenAclDataChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenAclDataChannel_Result.err">
<td><h3 id="Hci_OpenAclDataChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenAclDataChannel_Result.framework_err">
<td><h3 id="Hci_OpenAclDataChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_OpenCommandChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_OpenCommandChannel_Result data-text="Hci_OpenCommandChannel_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=137)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_OpenCommandChannel_Result.response">
<td><h3 id="Hci_OpenCommandChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenCommandChannel_Response'>Hci_OpenCommandChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenCommandChannel_Result.err">
<td><h3 id="Hci_OpenCommandChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenCommandChannel_Result.framework_err">
<td><h3 id="Hci_OpenCommandChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_OpenIsoDataChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_OpenIsoDataChannel_Result data-text="Hci_OpenIsoDataChannel_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=180)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_OpenIsoDataChannel_Result.response">
<td><h3 id="Hci_OpenIsoDataChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenIsoDataChannel_Response'>Hci_OpenIsoDataChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenIsoDataChannel_Result.err">
<td><h3 id="Hci_OpenIsoDataChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenIsoDataChannel_Result.framework_err">
<td><h3 id="Hci_OpenIsoDataChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_OpenScoDataChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_OpenScoDataChannel_Result data-text="Hci_OpenScoDataChannel_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=154)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_OpenScoDataChannel_Result.response">
<td><h3 id="Hci_OpenScoDataChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenScoDataChannel_Response'>Hci_OpenScoDataChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenScoDataChannel_Result.err">
<td><h3 id="Hci_OpenScoDataChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenScoDataChannel_Result.framework_err">
<td><h3 id="Hci_OpenScoDataChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_OpenSnoopChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_OpenSnoopChannel_Result data-text="Hci_OpenSnoopChannel_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=191)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_OpenSnoopChannel_Result.response">
<td><h3 id="Hci_OpenSnoopChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_OpenSnoopChannel_Response'>Hci_OpenSnoopChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenSnoopChannel_Result.err">
<td><h3 id="Hci_OpenSnoopChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_OpenSnoopChannel_Result.framework_err">
<td><h3 id="Hci_OpenSnoopChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Hci_ResetSco_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Hci_ResetSco_Result data-text="Hci_ResetSco_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=170)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Hci_ResetSco_Result.response">
<td><h3 id="Hci_ResetSco_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hci_ResetSco_Response'>Hci_ResetSco_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_ResetSco_Result.err">
<td><h3 id="Hci_ResetSco_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Hci_ResetSco_Result.framework_err">
<td><h3 id="Hci_ResetSco_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Peer_AssignConnectionStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peer_AssignConnectionStatus_Result data-text="Peer_AssignConnectionStatus_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=262)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peer_AssignConnectionStatus_Result.response">
<td><h3 id="Peer_AssignConnectionStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peer_AssignConnectionStatus_Response'>Peer_AssignConnectionStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peer_AssignConnectionStatus_Result.framework_err">
<td><h3 id="Peer_AssignConnectionStatus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Peer_SetDeviceClass_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peer_SetDeviceClass_Result data-text="Peer_SetDeviceClass_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=287)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peer_SetDeviceClass_Result.response">
<td><h3 id="Peer_SetDeviceClass_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peer_SetDeviceClass_Response'>Peer_SetDeviceClass_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peer_SetDeviceClass_Result.framework_err">
<td><h3 id="Peer_SetDeviceClass_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Peer_SetLeAdvertisement_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peer_SetLeAdvertisement_Result data-text="Peer_SetLeAdvertisement_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=306)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peer_SetLeAdvertisement_Result.response">
<td><h3 id="Peer_SetLeAdvertisement_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peer_SetLeAdvertisement_Response'>Peer_SetLeAdvertisement_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peer_SetLeAdvertisement_Result.err">
<td><h3 id="Peer_SetLeAdvertisement_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EmulatorPeerError'>EmulatorPeerError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peer_SetLeAdvertisement_Result.framework_err">
<td><h3 id="Peer_SetLeAdvertisement_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Peer_SetServiceDefinitions_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peer_SetServiceDefinitions_Result data-text="Peer_SetServiceDefinitions_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=293)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peer_SetServiceDefinitions_Result.response">
<td><h3 id="Peer_SetServiceDefinitions_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peer_SetServiceDefinitions_Response'>Peer_SetServiceDefinitions_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peer_SetServiceDefinitions_Result.framework_err">
<td><h3 id="Peer_SetServiceDefinitions_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Peer_WatchConnectionStates_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peer_WatchConnectionStates_Result data-text="Peer_WatchConnectionStates_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=280)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peer_WatchConnectionStates_Result.response">
<td><h3 id="Peer_WatchConnectionStates_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peer_WatchConnectionStates_Response'>Peer_WatchConnectionStates_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peer_WatchConnectionStates_Result.framework_err">
<td><h3 id="Peer_WatchConnectionStates_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ReceivedPacket [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ReceivedPacket data-text="ReceivedPacket"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=30)*
<p>Packet received by the host from the controller.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ReceivedPacket.event">
<td><h3 id="ReceivedPacket.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>vector&lt;uint8&gt;:257</code>
            </td>
            <td></td>
        </tr>
        <tr id="ReceivedPacket.acl">
<td><h3 id="ReceivedPacket.acl" class="add-link hide-from-toc">2</h3></td>
            <td><code>acl</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65539</code>
            </td>
            <td></td>
        </tr>
        <tr id="ReceivedPacket.iso">
<td><h3 id="ReceivedPacket.iso" class="add-link hide-from-toc">3</h3></td>
            <td><code>iso</code></td>
            <td>
                <code>vector&lt;uint8&gt;:16387</code>
            </td>
            <td></td>
        </tr>
</table>

### ScoConnection_Send_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ScoConnection_Send_Result data-text="ScoConnection_Send_Result"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=65)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnection_Send_Result.response">
<td><h3 id="ScoConnection_Send_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ScoConnection_Send_Response'>ScoConnection_Send_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScoConnection_Send_Result.framework_err">
<td><h3 id="ScoConnection_Send_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SentPacket [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SentPacket data-text="SentPacket"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=37)*
<p>Packet sent by the host to the controller.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SentPacket.command">
<td><h3 id="SentPacket.command" class="add-link hide-from-toc">1</h3></td>
            <td><code>command</code></td>
            <td>
                <code>vector&lt;uint8&gt;:258</code>
            </td>
            <td></td>
        </tr>
        <tr id="SentPacket.acl">
<td><h3 id="SentPacket.acl" class="add-link hide-from-toc">2</h3></td>
            <td><code>acl</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65539</code>
            </td>
            <td></td>
        </tr>
        <tr id="SentPacket.iso">
<td><h3 id="SentPacket.iso" class="add-link hide-from-toc">3</h3></td>
            <td><code>iso</code></td>
            <td>
                <code>vector&lt;uint8&gt;:16387</code>
            </td>
            <td></td>
        </tr>
</table>

### SnoopPacket [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SnoopPacket data-text="SnoopPacket"}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=47)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SnoopPacket.event">
<td><h3 id="SnoopPacket.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>vector&lt;uint8&gt;:257</code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.command">
<td><h3 id="SnoopPacket.command" class="add-link hide-from-toc">2</h3></td>
            <td><code>command</code></td>
            <td>
                <code>vector&lt;uint8&gt;:258</code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.acl">
<td><h3 id="SnoopPacket.acl" class="add-link hide-from-toc">3</h3></td>
            <td><code>acl</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65539</code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.sco">
<td><h3 id="SnoopPacket.sco" class="add-link hide-from-toc">4</h3></td>
            <td><code>sco</code></td>
            <td>
                <code>vector&lt;uint8&gt;:258</code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.iso">
<td><h3 id="SnoopPacket.iso" class="add-link hide-from-toc">5</h3></td>
            <td><code>iso</code></td>
            <td>
                <code>vector&lt;uint8&gt;:16387</code>
            </td>
            <td></td>
        </tr>
</table>

### VendorCommand [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#VendorCommand data-text="VendorCommand"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=61)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="VendorCommand.set_acl_priority">
<td><h3 id="VendorCommand.set_acl_priority" class="add-link hide-from-toc">1</h3></td>
            <td><code>set_acl_priority</code></td>
            <td>
                <code><a class='link' href='#VendorSetAclPriorityParams'>VendorSetAclPriorityParams</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Vendor_EncodeCommand_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vendor_EncodeCommand_Result data-text="Vendor_EncodeCommand_Result"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=95)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vendor_EncodeCommand_Result.response">
<td><h3 id="Vendor_EncodeCommand_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vendor_EncodeCommand_Response'>Vendor_EncodeCommand_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_EncodeCommand_Result.err">
<td><h3 id="Vendor_EncodeCommand_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_EncodeCommand_Result.framework_err">
<td><h3 id="Vendor_EncodeCommand_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vendor_GetCrashParameters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vendor_GetCrashParameters_Result data-text="Vendor_GetCrashParameters_Result"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=126)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vendor_GetCrashParameters_Result.response">
<td><h3 id="Vendor_GetCrashParameters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VendorCrashParameters'>VendorCrashParameters</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_GetCrashParameters_Result.err">
<td><h3 id="Vendor_GetCrashParameters_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_GetCrashParameters_Result.framework_err">
<td><h3 id="Vendor_GetCrashParameters_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vendor_GetFeatures_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vendor_GetFeatures_Result data-text="Vendor_GetFeatures_Result"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vendor_GetFeatures_Result.response">
<td><h3 id="Vendor_GetFeatures_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VendorFeatures'>VendorFeatures</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_GetFeatures_Result.framework_err">
<td><h3 id="Vendor_GetFeatures_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vendor_OpenHciTransport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vendor_OpenHciTransport_Result data-text="Vendor_OpenHciTransport_Result"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=111)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vendor_OpenHciTransport_Result.response">
<td><h3 id="Vendor_OpenHciTransport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vendor_OpenHciTransport_Response'>Vendor_OpenHciTransport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_OpenHciTransport_Result.err">
<td><h3 id="Vendor_OpenHciTransport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_OpenHciTransport_Result.framework_err">
<td><h3 id="Vendor_OpenHciTransport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vendor_OpenHci_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vendor_OpenHci_Result data-text="Vendor_OpenHci_Result"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=104)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vendor_OpenHci_Result.response">
<td><h3 id="Vendor_OpenHci_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vendor_OpenHci_Response'>Vendor_OpenHci_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_OpenHci_Result.err">
<td><h3 id="Vendor_OpenHci_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_OpenHci_Result.framework_err">
<td><h3 id="Vendor_OpenHci_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vendor_OpenSnoop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vendor_OpenSnoop_Result data-text="Vendor_OpenSnoop_Result"}
*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=118)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vendor_OpenSnoop_Result.response">
<td><h3 id="Vendor_OpenSnoop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vendor_OpenSnoop_Response'>Vendor_OpenSnoop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_OpenSnoop_Result.err">
<td><h3 id="Vendor_OpenSnoop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vendor_OpenSnoop_Result.framework_err">
<td><h3 id="Vendor_OpenSnoop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### VirtualController_CreateEmulator_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#VirtualController_CreateEmulator_Result data-text="VirtualController_CreateEmulator_Result"}
*Defined in [fuchsia.hardware.bluetooth/virtual.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=13)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="VirtualController_CreateEmulator_Result.response">
<td><h3 id="VirtualController_CreateEmulator_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VirtualController_CreateEmulator_Response'>VirtualController_CreateEmulator_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="VirtualController_CreateEmulator_Result.err">
<td><h3 id="VirtualController_CreateEmulator_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="VirtualController_CreateEmulator_Result.framework_err">
<td><h3 id="VirtualController_CreateEmulator_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="ACL_PACKET_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=25">ACL_PACKET_MAX</a></td>
                <td>
                    <code>65539</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="BT_VENDOR_MAX_COMMAND_BUFFER_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=10">BT_VENDOR_MAX_COMMAND_BUFFER_LEN</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum buffer length an encoded command might require.
Update when adding new commands that might require a larger buffer.</p>
</td>
        </tr>
        <tr id="COMMAND_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=24">COMMAND_MAX</a></td>
                <td>
                    <code>258</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="EVENT_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=23">EVENT_MAX</a></td>
                <td>
                    <code>257</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="ISO_PACKET_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=26">ISO_PACKET_MAX</a></td>
                <td>
                    <code>16387</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="MAX_LEGACY_ADVERTISING_DATA_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=104">MAX_LEGACY_ADVERTISING_DATA_LENGTH</a></td>
                <td>
                    <code>31</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Advertising data MTUs for legacy (4.x) and extended (5.x) advertising PDU types
(see Core Specification v5.4, Vol 4, Part E, Sections 7.3.11 &amp; 7.8.54).</p>
</td>
        </tr>
        <tr id="MAX_LOCAL_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=100">MAX_LOCAL_NAME_LENGTH</a></td>
                <td>
                    <code>248</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum size (in bytes) of a local name assigned using the HCI_Write_Local_Name command
(see Core Specification v5.4, Vol 4, Part E, 7.3.11).</p>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=8">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PEER_SERVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=107">MAX_PEER_SERVICES</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Maximum service records that can be advertised at once.</p>
</td>
        </tr>
        <tr id="SCO_PACKET_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=27">SCO_PACKET_MAX</a></td>
                <td>
                    <code>258</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VendorCrashEventPrefix">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=66">VendorCrashEventPrefix</a></td>
            <td>
                <code>vector</code>[<code>8</code>]</td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### EmulatorService {#EmulatorService data-text="EmulatorService"}

*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=375)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=376">device</a></td>
            <td>
                <code>fuchsia.hardware.bluetooth/Emulator</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### HciService {#HciService data-text="HciService"}

*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=195)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="hci">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=197">hci</a></td>
            <td>
                <code>fuchsia.hardware.bluetooth/Hci</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="hci_transport">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=199">hci_transport</a></td>
            <td>
                <code>fuchsia.hardware.bluetooth/HciTransport</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="snoop">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=200">snoop</a></td>
            <td>
                <code>fuchsia.hardware.bluetooth/Snoop</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.bluetooth/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=130)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="vendor">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/vendor.fidl;l=131">vendor</a></td>
            <td>
                <code>fuchsia.hardware.bluetooth/Vendor</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### VirtualControllerService {#VirtualControllerService data-text="VirtualControllerService"}

*Defined in [fuchsia.hardware.bluetooth/virtual.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=26)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/virtual.fidl;l=27">device</a></td>
            <td>
                <code>fuchsia.hardware.bluetooth/VirtualController</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
