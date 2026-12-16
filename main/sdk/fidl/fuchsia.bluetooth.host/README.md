<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth.host

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>


## **PROTOCOLS**

## BondingDelegate {#BondingDelegate}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=50)*


### RestoreBonds {#BondingDelegate.RestoreBonds}

<p>Restores existing bonded devices to the host. An authenticated session will be established
for future connections using the provided bonding data.</p>
<p>If bonding data for the LE transport is available, then the host will establish a connection
if the peer directs connectable advertisements to us.</p>
<p>If any of the entries in <code>bonds</code> could not be restored, then they will be returned in
<code>errors</code>. This can happen for entries that are malformed and for peers that are already
known to the bt-host. An empty <code>errors</code> list indicates that all bonds were successfully
restored.</p>



#### Request {#BondingDelegate.RestoreBonds_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>bonds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BondingData'>BondingData</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#BondingDelegate.RestoreBonds_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BondingDelegate_RestoreBonds_Result'>BondingDelegate_RestoreBonds_Result</a></code>
            </td>
        </tr>
</table>

### WatchBonds {#BondingDelegate.WatchBonds}

<p>Get the next bonding update. The request will hang until the next update.</p>



#### Request {#BondingDelegate.WatchBonds_Request}

&lt;EMPTY&gt;


#### Response {#BondingDelegate.WatchBonds_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BondingDelegate_WatchBonds_Result'>BondingDelegate_WatchBonds_Result</a></code>
            </td>
        </tr>
</table>

## DiscoverySession {#DiscoverySession}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=42)*
<p>A token protocol representing discovery being enabled.</p>


### Stop {#DiscoverySession.Stop}

<p>Closes this DiscoverySession on the server end, ending discovery if this is the last open
DiscoverySession. This can be used to synchronize the closure on both ends of the protocol.
If synchronization is not required, the DiscoverySession protocol can simply be closed
instead.</p>



#### Request {#DiscoverySession.Stop_Request}

&lt;EMPTY&gt;


## Host {#Host}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=90)*
<p>Interface for interacting with a Bluetooth host device (bt-host)</p>


### Connect {#Host.Connect}

<p>Establish a BR/EDR and/or LE connection to the peer with identifier <code>id</code>:</p>
<ul>
<li>
<p>If the peer is known to support the BR/EDR transport then a logical link over that
transport will be established to the device. If the connection attempt is successful,
local services registered using "RequestProfile()" will be available to the peer.
Traditional services discovered on the peer will be notified to local services
asynchronously.</p>
</li>
<li>
<p>If the peer is known to support the LE transport then a logical link over that
transport will be established to the device. If the connection attempt is successful,
GATT services in the local database (populated via a gatt2.Server from
RequestProtocol()) will become available to the peer. Similarly, remote GATT services
that are discovered on the peer will become available to holders of a gatt2.Client
capability and to device drivers that can bind to the bt-gatt-svc class of devices.</p>
</li>
</ul>
<p>The result of the procedure will be communicated via <code>status</code>. If the remote device
supports both BR/EDR and LE transports and a link cannot be established over both, then an
error Status will be returned and neither transport will be connected.</p>



#### Request {#Host.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
</table>


#### Response {#Host.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_Connect_Result'>Host_Connect_Result</a></code>
            </td>
        </tr>
</table>

### Disconnect {#Host.Disconnect}

<p>Terminate all connections (BR/EDR or LE) to the remote peer with identifier <code>id</code>.</p>
<ul>
<li>request <code>id</code> The identifier of the peer to disconnect.</li>
</ul>
<ul>
<li>response <code>status</code> Contains an error if either LE or BR/EDR transport fails to disconnect.
Contains success when both transports are successfully disconnected or
if the peer is already disconnected.</li>
</ul>



#### Request {#Host.Disconnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
</table>


#### Response {#Host.Disconnect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_Disconnect_Result'>Host_Disconnect_Result</a></code>
            </td>
        </tr>
</table>

### EnableBackgroundScan {#Host.EnableBackgroundScan}

<p>Enable or disable a passive LE background scan. When enabled, the bt-host
device will continuously perform a passive LE scan in the background when
no device discovery sessions are active and accept connection requests from
bonded peripherals.</p>



#### Request {#Host.EnableBackgroundScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


### EnablePrivacy {#Host.EnablePrivacy}

<p>Enable or disable the LE privacy feature. When enabled, the bt-host device will use a
private device address in all LE procedures. When disabled, the public identity address will
be used instead (which is the default).</p>



#### Request {#Host.EnablePrivacy_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


### Forget {#Host.Forget}

<p>Deletes a peer from the Bluetooth host. If the peer is connected, it will be disconnected.
<code>device_id</code> will no longer refer to any peer, even if a device with the same address is
discovered again.</p>
<p>Returns success after no peer exists that's identified by <code>device_id</code> (even if it didn't
exist before Forget), failure if the peer specified by <code>device_id</code> could not be
disconnected or deleted and still exists.</p>



#### Request {#Host.Forget_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
</table>


#### Response {#Host.Forget_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_Forget_Result'>Host_Forget_Result</a></code>
            </td>
        </tr>
</table>

### Pair {#Host.Pair}

<p>Initiates pairing to the peer with the supplied <code>id</code> and <code>options</code>. Returns an error if no
connected peer with <code>id</code> is found or the pairing procedure fails.</p>
<p>If <code>options</code> specifies a higher security level than the current pairing, this method
attempts to raise the security level. Otherwise this method has no effect and returns
success.</p>
<p>NOTE: This is intended to satisfy test scenarios that require pairing procedures to be
initiated without relying on service access. In normal operation, Bluetooth security is
enforced during service access.</p>



#### Request {#Host.Pair_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#PairingOptions'>PairingOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Host.Pair_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_Pair_Result'>Host_Pair_Result</a></code>
            </td>
        </tr>
</table>

### RequestProtocol {#Host.RequestProtocol}

<p>Fulfills a given protocol request. bt-host will start processing FIDL messages. If the
request cannot be fulfilled, the bt-host device will close its end of the given channel.</p>



#### Request {#Host.RequestProtocol_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProtocolRequest'>ProtocolRequest</a></code>
            </td>
        </tr>
</table>


### SetBondingDelegate {#Host.SetBondingDelegate}

<p>Set a BondingDelegate protocol that will be notified of new and removed bonds that need to
be persisted. If a delegate is already set, the new <code>delegate</code> will be closed with
ALREADY_BOUND</p>



#### Request {#Host.SetBondingDelegate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>delegate</code></td>
            <td>
                <code>server_end:<a class='link' href='#BondingDelegate'>BondingDelegate</a></code>
            </td>
        </tr>
</table>


### SetBrEdrSecurityMode {#Host.SetBrEdrSecurityMode}

<p>Set the GAP BR/EDR Security Mode of the host. bt-host only supports encrypted,
connection-based security modes, i.e. Mode 4 and Secure Connections Only mode. If the
security mode is set to Secure Connections Only, any existing encrypted connections which
do not meet the security requirements of Secure Connections Only mode will be disconnected.</p>



#### Request {#Host.SetBrEdrSecurityMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>bredr_security_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BrEdrSecurityMode'>BrEdrSecurityMode</a></code>
            </td>
        </tr>
</table>


### SetConnectable {#Host.SetConnectable}

<p>Sets whether this host should be connectable.</p>



#### Request {#Host.SetConnectable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Host.SetConnectable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_SetConnectable_Result'>Host_SetConnectable_Result</a></code>
            </td>
        </tr>
</table>

### SetDeviceClass {#Host.SetDeviceClass}

<p>Sets the device class for this host device.</p>



#### Request {#Host.SetDeviceClass_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceClass'>DeviceClass</a></code>
            </td>
        </tr>
</table>


#### Response {#Host.SetDeviceClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_SetDeviceClass_Result'>Host_SetDeviceClass_Result</a></code>
            </td>
        </tr>
</table>

### SetDiscoverable {#Host.SetDiscoverable}

<p>Sets whether this host should be discoverable.</p>



#### Request {#Host.SetDiscoverable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Host.SetDiscoverable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_SetDiscoverable_Result'>Host_SetDiscoverable_Result</a></code>
            </td>
        </tr>
</table>

### SetLeSecurityMode {#Host.SetLeSecurityMode}

<p>Set the GAP LE Security Mode of the host. bt-host only supports encrypted, connection-based
security modes, i.e. Mode 1 and Secure Connections Only mode. If the security mode is set
to Secure Connections Only, any existing encrypted connections which do not meet the
security requirements of Secure Connections Only mode will be disconnected.</p>



#### Request {#Host.SetLeSecurityMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>le_security_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#LeSecurityMode'>LeSecurityMode</a></code>
            </td>
        </tr>
</table>


### SetLocalData {#Host.SetLocalData}

<p>Assigns local data to this host.</p>



#### Request {#Host.SetLocalData_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#HostData'>HostData</a></code>
            </td>
        </tr>
</table>


### SetLocalName {#Host.SetLocalName}

<p>Sets the local name for this host device.</p>



#### Request {#Host.SetLocalName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>local_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
        </tr>
</table>


#### Response {#Host.SetLocalName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_SetLocalName_Result'>Host_SetLocalName_Result</a></code>
            </td>
        </tr>
</table>

### SetPairingDelegate {#Host.SetPairingDelegate}

<p>Assigns the pairing delegate that will respond to authentication challenges using the given
I/O capabilities. Calling this method cancels any on-going pairing procedure started
using a previous delegate. Pairing requests will be rejected if no PairingDelegate has been
assigned.</p>



#### Request {#Host.SetPairingDelegate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#InputCapability'>InputCapability</a></code>
            </td>
        </tr>
        <tr>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#OutputCapability'>OutputCapability</a></code>
            </td>
        </tr>
        <tr>
            <td><code>delegate</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#PairingDelegate'>PairingDelegate</a></code>
            </td>
        </tr>
</table>


### SetPeerWatcher {#Host.SetPeerWatcher}

<p>Sets a PeerWatcher protocol that will be notified of changes to peers.
Only 1 PeerWatcher can be configured at a time.</p>



#### Request {#Host.SetPeerWatcher_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#PeerWatcher'>PeerWatcher</a></code>
            </td>
        </tr>
</table>


### Shutdown {#Host.Shutdown}

<p>Shuts down the host, ending all active Bluetooth procedures:</p>
<ul>
<li>All FIDL interface handles associated with this host are closed and all
connections initiated via FIDL clients are severed.</li>
<li>All scan, discovery, and advertising procedures are stopped.</li>
<li>Bonded devices are cleared and removed from the auto-connect lists.</li>
<li>Auto-connected peripherals are disconnected.</li>
</ul>
<p>This effectively resets the host to its initial state and the host remains
available for future requests.</p>
<p>The Host will continue to send OnDeviceUpdated events as procedures get
terminated.</p>
<p>The Host protocol will close when shutdown is complete.</p>



#### Request {#Host.Shutdown_Request}

&lt;EMPTY&gt;


### StartDiscovery {#Host.StartDiscovery}

<p>Initiates a general discovery procedure for BR/EDR and LE devices. On success, discovered
peers can be monitored using the <a class='link' href='../fuchsia.bluetooth.host/'>fuchsia.bluetooth.host</a>/<a class='link' href='../fuchsia.bluetooth.host/#Host.WatchPeers'>Host.WatchPeers</a> method. On Error,
an epitaph will be returned from <code>token</code>. If the device does not support BR/EDR, only LE
discovery will be performed.</p>
<p>On the LE transport, only general-discoverable and connectable peripherals will be reported.</p>
<p>Discovery will continue until all discovery sessions are closed.</p>
<ul>
<li>request <code>token</code> The DiscoverySession protocol that must be held open as long as
discovery should be enabled. Closing it will stop discovery if no other sessions
are open.</li>
</ul>



#### Request {#Host.StartDiscovery_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HostStartDiscoveryRequest'>HostStartDiscoveryRequest</a></code>
            </td>
        </tr>
</table>


### WatchState {#Host.WatchState}

<p>Returns information about the Bluetooth host subsystem and controller managed by this Host
instance. If there has been no change to the state since the last call to this method, the
response will be deferred until there is a change.</p>
<p>The returned <code>info</code> structure will be populated with the current state of the bt-host
device. However the <code>active</code> parameter will never be populated. This field is managed
by a higher layer.</p>



#### Request {#Host.WatchState_Request}

&lt;EMPTY&gt;


#### Response {#Host.WatchState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Host_WatchState_Result'>Host_WatchState_Result</a></code>
            </td>
        </tr>
</table>

## PeerWatcher {#PeerWatcher}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=76)*


### GetNext {#PeerWatcher.GetNext}

<p>Get the next peer update. The request will hang until the next update.</p>



#### Request {#PeerWatcher.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#PeerWatcher.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeerWatcher_GetNext_Result'>PeerWatcher_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## Receiver {#Receiver}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=18)*
<p>Receives a bt-host by protocol for use in the Bluetooth Host Subsystem</p>


### AddHost {#Receiver.AddHost}

<p>Adds a new bt-host. If <code>request</code> cannot be handled, it should be closed.</p>



#### Request {#Receiver.AddHost_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>client_end:<a class='link' href='#Host'>Host</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### BondingDelegate_RestoreBonds_Response  {#BondingDelegate_RestoreBonds_Response data-text="BondingDelegate_RestoreBonds_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=63)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BondingDelegate_RestoreBonds_Response.errors">
            <td><code>errors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BondingData'>BondingData</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Host_Connect_Response  {#Host_Connect_Response data-text="Host_Connect_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=190)*

&lt;EMPTY&gt;

### Host_Disconnect_Response  {#Host_Disconnect_Response data-text="Host_Disconnect_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=200)*

&lt;EMPTY&gt;

### Host_Forget_Response  {#Host_Forget_Response data-text="Host_Forget_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=226)*

&lt;EMPTY&gt;

### Host_Pair_Response  {#Host_Pair_Response data-text="Host_Pair_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=215)*

&lt;EMPTY&gt;

### Host_SetConnectable_Response  {#Host_SetConnectable_Response data-text="Host_SetConnectable_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=163)*

&lt;EMPTY&gt;

### Host_SetDeviceClass_Response  {#Host_SetDeviceClass_Response data-text="Host_SetDeviceClass_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=141)*

&lt;EMPTY&gt;

### Host_SetDiscoverable_Response  {#Host_SetDiscoverable_Response data-text="Host_SetDiscoverable_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=168)*

&lt;EMPTY&gt;

### Host_SetLocalName_Response  {#Host_SetLocalName_Response data-text="Host_SetLocalName_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=136)*

&lt;EMPTY&gt;

### Host_WatchState_Response  {#Host_WatchState_Response data-text="Host_WatchState_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=119)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Host_WatchState_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#HostInfo'>HostInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### HostStartDiscoveryRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HostStartDiscoveryRequest data-text="HostStartDiscoveryRequest"}


*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=155)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HostStartDiscoveryRequest.token">
<td><h3 id="HostStartDiscoveryRequest.token" class="add-link hide-from-toc">1</h3></td>
            <td><code>token</code></td>
            <td>
                <code>server_end:<a class='link' href='#DiscoverySession'>DiscoverySession</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### BondingDelegate_RestoreBonds_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BondingDelegate_RestoreBonds_Result data-text="BondingDelegate_RestoreBonds_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=63)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BondingDelegate_RestoreBonds_Result.response">
<td><h3 id="BondingDelegate_RestoreBonds_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BondingDelegate_RestoreBonds_Response'>BondingDelegate_RestoreBonds_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BondingDelegate_RestoreBonds_Result.framework_err">
<td><h3 id="BondingDelegate_RestoreBonds_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BondingDelegate_WatchBonds_Response [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BondingDelegate_WatchBonds_Response data-text="BondingDelegate_WatchBonds_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=68)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BondingDelegate_WatchBonds_Response.updated">
<td><h3 id="BondingDelegate_WatchBonds_Response.updated" class="add-link hide-from-toc">1</h3></td>
            <td><code>updated</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BondingData'>BondingData</a></code>
            </td>
            <td><p>Notifies when bonding data for a peer has been added/updated.</p>
</td>
        </tr>
        <tr id="BondingDelegate_WatchBonds_Response.removed">
<td><h3 id="BondingDelegate_WatchBonds_Response.removed" class="add-link hide-from-toc">2</h3></td>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Notifies when a bond is removed due to authentication failures.</p>
</td>
        </tr>
</table>

### BondingDelegate_WatchBonds_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BondingDelegate_WatchBonds_Result data-text="BondingDelegate_WatchBonds_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=68)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BondingDelegate_WatchBonds_Result.response">
<td><h3 id="BondingDelegate_WatchBonds_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BondingDelegate_WatchBonds_Response'>BondingDelegate_WatchBonds_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BondingDelegate_WatchBonds_Result.framework_err">
<td><h3 id="BondingDelegate_WatchBonds_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_Connect_Result data-text="Host_Connect_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=190)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_Connect_Result.response">
<td><h3 id="Host_Connect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Connect_Response'>Host_Connect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Connect_Result.err">
<td><h3 id="Host_Connect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Connect_Result.framework_err">
<td><h3 id="Host_Connect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_Disconnect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_Disconnect_Result data-text="Host_Disconnect_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=200)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_Disconnect_Result.response">
<td><h3 id="Host_Disconnect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Disconnect_Response'>Host_Disconnect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Disconnect_Result.err">
<td><h3 id="Host_Disconnect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Disconnect_Result.framework_err">
<td><h3 id="Host_Disconnect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_Forget_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_Forget_Result data-text="Host_Forget_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=226)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_Forget_Result.response">
<td><h3 id="Host_Forget_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Forget_Response'>Host_Forget_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Forget_Result.err">
<td><h3 id="Host_Forget_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Forget_Result.framework_err">
<td><h3 id="Host_Forget_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_Pair_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_Pair_Result data-text="Host_Pair_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=215)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_Pair_Result.response">
<td><h3 id="Host_Pair_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Pair_Response'>Host_Pair_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Pair_Result.err">
<td><h3 id="Host_Pair_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_Pair_Result.framework_err">
<td><h3 id="Host_Pair_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_SetConnectable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_SetConnectable_Result data-text="Host_SetConnectable_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=163)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_SetConnectable_Result.response">
<td><h3 id="Host_SetConnectable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetConnectable_Response'>Host_SetConnectable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetConnectable_Result.err">
<td><h3 id="Host_SetConnectable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetConnectable_Result.framework_err">
<td><h3 id="Host_SetConnectable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_SetDeviceClass_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_SetDeviceClass_Result data-text="Host_SetDeviceClass_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=141)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_SetDeviceClass_Result.response">
<td><h3 id="Host_SetDeviceClass_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetDeviceClass_Response'>Host_SetDeviceClass_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetDeviceClass_Result.err">
<td><h3 id="Host_SetDeviceClass_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetDeviceClass_Result.framework_err">
<td><h3 id="Host_SetDeviceClass_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_SetDiscoverable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_SetDiscoverable_Result data-text="Host_SetDiscoverable_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=168)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_SetDiscoverable_Result.response">
<td><h3 id="Host_SetDiscoverable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetDiscoverable_Response'>Host_SetDiscoverable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetDiscoverable_Result.err">
<td><h3 id="Host_SetDiscoverable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetDiscoverable_Result.framework_err">
<td><h3 id="Host_SetDiscoverable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_SetLocalName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_SetLocalName_Result data-text="Host_SetLocalName_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=136)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_SetLocalName_Result.response">
<td><h3 id="Host_SetLocalName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetLocalName_Response'>Host_SetLocalName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetLocalName_Result.err">
<td><h3 id="Host_SetLocalName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_SetLocalName_Result.framework_err">
<td><h3 id="Host_SetLocalName_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Host_WatchState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Host_WatchState_Result data-text="Host_WatchState_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=119)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Host_WatchState_Result.response">
<td><h3 id="Host_WatchState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_WatchState_Response'>Host_WatchState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Host_WatchState_Result.framework_err">
<td><h3 id="Host_WatchState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PeerWatcher_GetNext_Response [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeerWatcher_GetNext_Response data-text="PeerWatcher_GetNext_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=78)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerWatcher_GetNext_Response.updated">
<td><h3 id="PeerWatcher_GetNext_Response.updated" class="add-link hide-from-toc">1</h3></td>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Peer'>Peer</a>&gt;</code>
            </td>
            <td><p>Peers are added and updated as new information is obtained during discovery, connection
establishment, and bonding procedures.</p>
</td>
        </tr>
        <tr id="PeerWatcher_GetNext_Response.removed">
<td><h3 id="PeerWatcher_GetNext_Response.removed" class="add-link hide-from-toc">2</h3></td>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;</code>
            </td>
            <td><p>Peers are removed either:
a. explicitly via <a class='link' href='../fuchsia.bluetooth.host.Host/'>fuchsia.bluetooth.host.Host</a>/<a class='link' href='../fuchsia.bluetooth.host.Host/#Forget'>Forget</a>, or
b. bt-host has not seen the peer recently and the peer is not bonded or connected</p>
</td>
        </tr>
</table>

### PeerWatcher_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeerWatcher_GetNext_Result data-text="PeerWatcher_GetNext_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=78)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerWatcher_GetNext_Result.response">
<td><h3 id="PeerWatcher_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerWatcher_GetNext_Response'>PeerWatcher_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeerWatcher_GetNext_Result.framework_err">
<td><h3 id="PeerWatcher_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ProtocolRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProtocolRequest data-text="ProtocolRequest"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.host/host.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProtocolRequest.central">
<td><h3 id="ProtocolRequest.central" class="add-link hide-from-toc">1</h3></td>
            <td><code>central</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central'>Central</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProtocolRequest.peripheral">
<td><h3 id="ProtocolRequest.peripheral" class="add-link hide-from-toc">2</h3></td>
            <td><code>peripheral</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral'>Peripheral</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProtocolRequest.gatt_server">
<td><h3 id="ProtocolRequest.gatt_server" class="add-link hide-from-toc">3</h3></td>
            <td><code>gatt_server</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.gatt/'>fuchsia.bluetooth.gatt</a>/<a class='link' href='../fuchsia.bluetooth.gatt/#Server'>Server</a></code>
            </td>
            <td><h1>Deprecation</h1>
<p>Use <code>gatt2_server</code> (<a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#Server'>Server</a>) instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>
</td>
        </tr>
        <tr id="ProtocolRequest.gatt2_server">
<td><h3 id="ProtocolRequest.gatt2_server" class="add-link hide-from-toc">4</h3></td>
            <td><code>gatt2_server</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#Server'>Server</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProtocolRequest.profile">
<td><h3 id="ProtocolRequest.profile" class="add-link hide-from-toc">5</h3></td>
            <td><code>profile</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#Profile'>Profile</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProtocolRequest.privileged_peripheral">
<td><h3 id="ProtocolRequest.privileged_peripheral" class="add-link hide-from-toc">6</h3></td>
            <td><code>privileged_peripheral</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#PrivilegedPeripheral'>PrivilegedPeripheral</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="ProtocolRequest.test_gatt_server">
<td><h3 id="ProtocolRequest.test_gatt_server" class="add-link hide-from-toc">7</h3></td>
            <td><code>test_gatt_server</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.test/'>fuchsia.bluetooth.test</a>/<a class='link' href='../fuchsia.bluetooth.test/#Gatt'>Gatt</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
</table>



