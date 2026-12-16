<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth.le

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## AdvertisedPeripheral {#AdvertisedPeripheral}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=136)*
<p>Protocol that is valid for the duration of advertising. The caller can close
the protocol to stop advertising. If the system internally stops advertising
for any reason, the protocol will be closed to communicate this to the
client.</p>


### OnConnected {#AdvertisedPeripheral.OnConnected}

<p>Called when a remote LE central connects to this peripheral when
connectable advertising is enabled via
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral.Advertise'>Peripheral.Advertise</a>. When this call is made,
the system has paused advertising, and will not continue until it
receives a response.</p>
<p>The returned <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> protocol can be used to
interact with the peer. It also represents a peripheral's ownership over
the connection: the client can drop the protocol to request a
disconnection. Similarly, the protocol is closed by the system to
indicate that the connection to the peer has been lost.</p>
<ul>
<li>request <code>peer</code> Information about the central that initiated the
connection.</li>
<li>request <code>connection</code> Represents the connection.</li>
</ul>
<ul>
<li>response An empty response should be sent to acknowledge the
connection and resume advertising (for flow control).</li>
</ul>



#### Request {#AdvertisedPeripheral.OnConnected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='#Peer'>Peer</a></code>
            </td>
        </tr>
        <tr>
            <td><code>connection</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connection'>Connection</a></code>
            </td>
        </tr>
</table>


#### Response {#AdvertisedPeripheral.OnConnected_Response}

&lt;EMPTY&gt;

## AdvertisingHandle {#AdvertisingHandle}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=130)*
<p>Capability that is valid for the duration of advertising. The caller can close the handle to
stop advertising. If the system internally stops advertising for any reason, the handle will be
closed to communicate this to the client.</p>


## Central {#Central}
*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=100)*


### Connect {#Central.Connect}

<p>Connect to the peer with the given identifier.</p>
<p>The requested <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> represents the
client's interest on the LE connection to the peer. Closing the channel
removes interest, but may not result in disconnection if another client
holds a valid <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> to the same peer.</p>
<p>The <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> <code>handle</code> will be closed by the
system if the connection to the peer is lost or an error occurs.</p>
<p>The following epitaphs may be sent by the server on error:</p>
<ul>
<li>
<p><code>INVALID_ARGS</code>: Some of the parameters are invalid.</p>
</li>
<li>
<p><code>ALREADY_BOUND</code>: A Connection to the peer already exists for this Central. The existing
Connection should be used.</p>
</li>
<li>
<p><code>NOT_CONNECTED</code>: A connection could not be established.</p>
</li>
<li>
<p><code>CONNECTION_RESET</code>: The peer disconnected.</p>
</li>
<li>
<p>request <code>id</code> Identifier of the peer to initiate a connection to.</p>
</li>
<li>
<p>request <code>options</code> Options used to configure the connection.</p>
</li>
<li>
<p>request <code>handle</code> Handle that remains valid for the duration of this
connection.</p>
</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#Central.Connect_Request}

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
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>server_end:<a class='link' href='#Connection'>Connection</a></code>
            </td>
        </tr>
</table>


### ConnectPeripheral {#Central.ConnectPeripheral}

<p>Creates a connection to the peripheral device with the given identifier.
Returns the status of the operation in <code>status</code>.</p>
<p>On success, <code>gatt_client</code> will be bound and can be used for GATT client
role procedures. On failure, <code>gatt_client</code> will be closed and <code>status</code> will
indicate an error.</p>
<h1>Deprecation</h1>
<p>Use <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central.Connect'>Central.Connect</a> instead, and request a
<a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#Client'>Client</a> via
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection.RequestGattClient'>Connection.RequestGattClient</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>



#### Request {#Central.ConnectPeripheral_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>gatt_client</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.gatt/'>fuchsia.bluetooth.gatt</a>/<a class='link' href='../fuchsia.bluetooth.gatt/#Client'>Client</a></code>
            </td>
        </tr>
</table>


#### Response {#Central.ConnectPeripheral_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### CreateConnectedIsochronousGroup {#Central.CreateConnectedIsochronousGroup}

<p>Create a new Connected Iosochronous Group (CIG) with the specified parameters. This
operation is only valid when operating in the Central role for a connection.</p>
<p>If the Central channel is closed before the CIG is explicitly removed, the group will
be removed and disconnected.</p>
<p>On failure, returns an error code, see <code>CreateCigError</code>. On success, returns a unique
id allocated by the host.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#Central.CreateConnectedIsochronousGroup_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CentralCreateConnectedIsochronousGroupRequest'>CentralCreateConnectedIsochronousGroupRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Central.CreateConnectedIsochronousGroup_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Central_CreateConnectedIsochronousGroup_Result'>Central_CreateConnectedIsochronousGroup_Result</a></code>
            </td>
        </tr>
</table>

### DisconnectPeripheral {#Central.DisconnectPeripheral}

<p>Disconnects this Central's connection to the peripheral with the given identifier.</p>
<h1>Deprecation</h1>
<p>Only applies to connections created with <code>ConnectPeripheral</code>. Use
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central.Connect'>Central.Connect</a> and close the
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> handle to disconnect.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>



#### Request {#Central.DisconnectPeripheral_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
</table>


#### Response {#Central.DisconnectPeripheral_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### GetPeripheral {#Central.GetPeripheral}

<p><strong>This method is not implemented by the Fuchsia core stack- TODO(https://fxbug.dev/42087303)</strong></p>
<p>Returns information about a single peripheral that is known to the system from previous scan,
connection, and/or bonding procedures based on its unique identifier. Returns null if
<code>identifier</code> is not recognized.</p>
<p><b>DEPRECATED </b></p>


#### Request {#Central.GetPeripheral_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
</table>


#### Response {#Central.GetPeripheral_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peripheral</code></td>
            <td>
                <code><a class='link' href='#RemoteDevice'>RemoteDevice</a>?</code>
            </td>
        </tr>
</table>

### GetPeripherals {#Central.GetPeripherals}

<p>Returns the list of peripherals that are known to the system from previous scan, connection,
and/or bonding procedures. The results can be filtered based on service UUIDs that are known to
be present on the peripheral.</p>
<p>This method only returns peripherals (i.e. connectable devices).</p>
<p><b>DEPRECATED </b></p>


#### Request {#Central.GetPeripherals_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a>&gt;?</code>
            </td>
        </tr>
</table>


#### Response {#Central.GetPeripherals_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peripherals</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RemoteDevice'>RemoteDevice</a>&gt;</code>
            </td>
        </tr>
</table>

### ListenL2cap {#Central.ListenL2cap}

<p>Register a listener for incoming channels. The registry will assign a
PSM value that is unique for the local device, as well as open a
<a class='link' href='#ChannelListener'>ChannelListener</a> for accepting incoming channels. In the unlikely
event that all PSMs have been assigned, this call will fail with
<code>ZX_ERR_NO_RESOURCES</code>.</p>
<p>Note that the method of service discovery or advertising is defined by
the service or protocol, so it is the responsibility of the caller to
communicate the assigned PSM to any clients.</p>



#### Request {#Central.ListenL2cap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistryListenL2capRequest'>ChannelListenerRegistryListenL2capRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Central.ListenL2cap_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistry_ListenL2cap_Result'>ChannelListenerRegistry_ListenL2cap_Result</a></code>
            </td>
        </tr>
</table>

### OnDeviceDiscovered {#Central.OnDeviceDiscovered}

<p>Called for each peripheral/broadcaster that is discovered during a scan session. <code>rssi</code>
contains the received signal strength of the advertising packet that generated this event, if
available.</p>
<p><b>DEPRECATED </b></p>



#### Response {#Central.OnDeviceDiscovered_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#RemoteDevice'>RemoteDevice</a></code>
            </td>
        </tr>
</table>

### OnPeripheralDisconnected {#Central.OnPeripheralDisconnected}

<p>Called when this Central's connection to a peripheral with the given identifier is terminated.</p>
<h1>Deprecation</h1>
<p>Only sent for connections created with <code>ConnectPeripheral</code>. Use
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central.Connect'>Central.Connect</a> and watch for the
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> handle to close instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: NEXT</span></div>




#### Response {#Central.OnPeripheralDisconnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
</table>

### OnScanStateChanged {#Central.OnScanStateChanged}

<p>Called when the scan state changes, e.g. when a scan session terminates due to a call to
Central.StopScan() or another unexpected condition.</p>
<p><b>DEPRECATED </b></p>



#### Response {#Central.OnScanStateChanged_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>scanning</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### Scan {#Central.Scan}

<p>Scans for nearby LE peripherals and broadcasters. If the scan cannot be
initiated, then <code>result_watcher</code> will be closed with an epitaph.</p>
<p>A Central client is allowed to have only one active scan at a time.
Accordingly, only one Scan request can be outstanding at a time.
Additional calls to Scan will fail.</p>
<p>The lifetime of the scan session is tied to the <code>result_watcher</code>
protocol provided. The scan will be stopped if the channel is closed.</p>
<p>Once a scan is started, the <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#ScanResultWatcher'>ScanResultWatcher</a>
can be used to watch for scan results.</p>
<ul>
<li>request <code>options</code> Options used to configure the scan session.</li>
<li>request <code>result_watcher</code> Protocol that remains valid for the duration
of this scan session.</li>
</ul>
<ul>
<li>response An empty response will be sent to acknowledge the scan has
stopped.</li>
</ul>
<p>The following epitaphs may be sent by the server on error:</p>
<ul>
<li>error <code>ALREADY_EXISTS</code>: A scan is already in progress. Each <code>Central</code>
protocol is only allowed 1 active scan.</li>
<li>error <code>INVALID_ARGS</code>: Some of the scan <code>options</code> are invalid. See the
<code>ScanOptions</code> documentation.</li>
<li>error <code>INTERNAL</code>: An internal error occurred and a scan could not be
started.</li>
</ul>



#### Request {#Central.Scan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ScanOptions'>ScanOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>result_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ScanResultWatcher'>ScanResultWatcher</a></code>
            </td>
        </tr>
</table>


#### Response {#Central.Scan_Response}

&lt;EMPTY&gt;

### StartScan {#Central.StartScan}

<p>Initiates a scan session for nearby peripherals and broadcasters. Discovered devices will be
reported via CentralDelegate.OnDeviceDiscovered(). If a scan session is already in progress,
<code>filter</code> will replace the existing session's filter.</p>
<p>If <code>filter</code> is null or empty (i.e. none of its fields has been populated) then the delegate
will be notified for all discoverable devices that are found. This is not recommended; clients
should generally filter results by at least one of <code>filter.service_uuids</code>,
<code>filter.service_data</code>, and/or <code>filter.manufacturer_identifier</code>.</p>
<p><b>DEPRECATED </b>- Use Scan instead</p>


#### Request {#Central.StartScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#ScanFilter'>ScanFilter</a>?</code>
            </td>
        </tr>
</table>


#### Response {#Central.StartScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### StopScan {#Central.StopScan}

<p>Terminate a previously started scan session.</p>
<p><b>DEPRECATED </b></p>


#### Request {#Central.StopScan_Request}

&lt;EMPTY&gt;


### SyncToPeriodicAdvertising {#Central.SyncToPeriodicAdvertising}

<p>Synchronize to a periodic advertising train. Reports will be delivered via the
<code>PeriodicAdvertisingSync</code> protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>



#### Request {#Central.SyncToPeriodicAdvertising_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CentralSyncToPeriodicAdvertisingRequest'>CentralSyncToPeriodicAdvertisingRequest</a></code>
            </td>
        </tr>
</table>


## ChannelListener {#ChannelListener}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=54)*
<p>Represents a service or protocol that accepts incoming channel requests.
Incoming channel requests for the associated PSM will be connected via this
protocol. Closing this protocol will also cease accepting any incoming
channel requests, but existing established channels will not be affected.
Additionally, once this protocol is closed the implementation is free to
reuse the PSM that was previously assigned for this instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>


### Accept {#ChannelListener.Accept}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span></div>



#### Request {#ChannelListener.Accept_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Channel'>Channel</a></code>
            </td>
        </tr>
</table>


#### Response {#ChannelListener.Accept_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListener_Accept_Result'>ChannelListener_Accept_Result</a></code>
            </td>
        </tr>
</table>

### Connected {#ChannelListener.Connected}

<p>Called for each successful incoming channel connection.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>



#### Request {#ChannelListener.Connected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerConnectedRequest'>ChannelListenerConnectedRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ChannelListener.Connected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListener_Connected_Result'>ChannelListener_Connected_Result</a></code>
            </td>
        </tr>
</table>

## ChannelListenerRegistry {#ChannelListenerRegistry}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=81)*
<p>Represents the ability to register and accept incoming connections on
connection oriented channels.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>


### ListenL2cap {#ChannelListenerRegistry.ListenL2cap}

<p>Register a listener for incoming channels. The registry will assign a
PSM value that is unique for the local device, as well as open a
<a class='link' href='#ChannelListener'>ChannelListener</a> for accepting incoming channels. In the unlikely
event that all PSMs have been assigned, this call will fail with
<code>ZX_ERR_NO_RESOURCES</code>.</p>
<p>Note that the method of service discovery or advertising is defined by
the service or protocol, so it is the responsibility of the caller to
communicate the assigned PSM to any clients.</p>



#### Request {#ChannelListenerRegistry.ListenL2cap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistryListenL2capRequest'>ChannelListenerRegistryListenL2capRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ChannelListenerRegistry.ListenL2cap_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistry_ListenL2cap_Result'>ChannelListenerRegistry_ListenL2cap_Result</a></code>
            </td>
        </tr>
</table>

## ChannelOffloadExt {#ChannelOffloadExt}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=30)*
<p>Protocol extension for a <code>bt.Channel</code>. This is typically provided by or to
privileged clients alongside a <code>bt.Channel</code>. This protocol can be closed
before or after StartOffload has returned with no effect.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>


### StartOffload {#ChannelOffloadExt.StartOffload}

<p>StartOffload MUST be called before Channel.Receive(). The offloaded
channel will have 0 RX credits given to the peer to prevent the peer
from sending data until the offload processor is ready. This method may
be called a maximum of one time.</p>
<p>The following errors may be returned:</p>
<ul>
<li>error <code>BAD_STATE</code> : Channel.Receive() has already been called or
StartOffload() has already been called.</li>
<li>error <code>INTERNAL</code>: An internal error occurred and the channel could not be offloaded.</li>
</ul>



#### Request {#ChannelOffloadExt.StartOffload_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelOffloadExtStartOffloadRequest'>ChannelOffloadExtStartOffloadRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ChannelOffloadExt.StartOffload_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelOffloadExt_StartOffload_Result'>ChannelOffloadExt_StartOffload_Result</a></code>
            </td>
        </tr>
</table>

## CodecDelay {#CodecDelay}
*Defined in [fuchsia.bluetooth.le/codec_delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/codec_delay.fidl;l=13)*
<p>This protocol allows us to retrieve controller local delay values. It is not intended to be
used stand-alone, but to be composed into protocols that need access to this information.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>


### GetCodecLocalDelayRange {#CodecDelay.GetCodecLocalDelayRange}

<p>Retrieve the range of controller delay for the codec specified with the provided stream
attributes.</p>
<p>On success, returns the minimum and maximum allowed delay.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if reading the delay is not supported.
Returns ZX_ERR_INTERNAL for all other failures.</p>



#### Request {#CodecDelay.GetCodecLocalDelayRange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CodecDelayGetCodecLocalDelayRangeRequest'>CodecDelayGetCodecLocalDelayRangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#CodecDelay.GetCodecLocalDelayRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CodecDelay_GetCodecLocalDelayRange_Result'>CodecDelay_GetCodecLocalDelayRange_Result</a></code>
            </td>
        </tr>
</table>

## ConnectedIsochronousGroup {#ConnectedIsochronousGroup}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=309)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>


### EstablishStreams {#ConnectedIsochronousGroup.EstablishStreams}

<p>Connect one or more Isochronous streams. Each CIS is established with the peer specified
in the parameters. On successful initiation of the operation, an OnEstablished() event will
be sent on the IsochronousStream.</p>
<p>Only one <code>EstablishStreams</code> call may be active at a time. Calling <code>EstablishStreams</code> while
another is pending will result in the channel being closed with <code>ZX_ERR_BAD_STATE</code>.</p>
<p>On error, no CISes are established and an appropriate <code>EstablishStreamsError</code> code will be
returned.</p>
<p>Otherwise, this call returns once each CIS specified has connected.</p>



#### Request {#ConnectedIsochronousGroup.EstablishStreams_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectedIsochronousGroupEstablishStreamsRequest'>ConnectedIsochronousGroupEstablishStreamsRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ConnectedIsochronousGroup.EstablishStreams_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectedIsochronousGroup_EstablishStreams_Result'>ConnectedIsochronousGroup_EstablishStreams_Result</a></code>
            </td>
        </tr>
</table>

### Remove {#ConnectedIsochronousGroup.Remove}

<p>Remove this CIG. Associated streams will be closed. This protocol will be closed after
all of the associated streams have closed and the group has been removed.</p>



#### Request {#ConnectedIsochronousGroup.Remove_Request}

&lt;EMPTY&gt;


## Connection {#Connection}
*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=134)*
<p>Protocol that represents the connection to a peer. This can be used to interact with GATT
services and establish L2CAP channels.</p>
<p>This lifetime of this capability is tied to that of the LE connection it represents. Closing the
channel results in a disconnection if no other clients hold a Connection to the same peer.</p>


### AcceptCis {#Connection.AcceptCis}

<p>Accept a future CIS request from the peer with the specified CIG/CIS values. All
CIS requests that have not explicitly been allowed will be rejected.</p>
<p>The provided IsochronousStream will be used for future notification of established
connections.</p>
<p>The host may wait for multiple incoming connections simultaneously, although each
must have a combination of CIG/CIS values that is unique to this connection.</p>
<p>If we are not operating in the peripheral role in this connection, connection_stream
will be closed with a ZX_ERR_NOT_SUPPORTED epitaph.</p>
<p>If we are already waiting for another connection with the same combination of CIG/CIS
values, connection_stream will be closed with a ZX_ERR_INVALID_ARGS epitaph.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#Connection.AcceptCis_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionAcceptCisRequest'>ConnectionAcceptCisRequest</a></code>
            </td>
        </tr>
</table>


### AcceptPeriodicAdvertisingSyncTransfer {#Connection.AcceptPeriodicAdvertisingSyncTransfer}

<p>Accept the next Periodic Advertising Sync Transfer from the peer. A response will be sent
when the host is ready to accept the transfer. Only one request can be pending at a time.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>



#### Request {#Connection.AcceptPeriodicAdvertisingSyncTransfer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionAcceptPeriodicAdvertisingSyncTransferRequest'>ConnectionAcceptPeriodicAdvertisingSyncTransferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Connection.AcceptPeriodicAdvertisingSyncTransfer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Connection_AcceptPeriodicAdvertisingSyncTransfer_Result'>Connection_AcceptPeriodicAdvertisingSyncTransfer_Result</a></code>
            </td>
        </tr>
</table>

### ConnectL2cap {#Connection.ConnectL2cap}

<p>Connect to an L2CAP LE connection-oriented channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#Connection.ConnectL2cap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionConnectL2capRequest'>ConnectionConnectL2capRequest</a></code>
            </td>
        </tr>
</table>


### GetCodecLocalDelayRange {#Connection.GetCodecLocalDelayRange}

<p>Retrieve the range of controller delay for the codec specified with the provided stream
attributes.</p>
<p>On success, returns the minimum and maximum allowed delay.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if reading the delay is not supported.
Returns ZX_ERR_INTERNAL for all other failures.</p>



#### Request {#Connection.GetCodecLocalDelayRange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CodecDelayGetCodecLocalDelayRangeRequest'>CodecDelayGetCodecLocalDelayRangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Connection.GetCodecLocalDelayRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CodecDelay_GetCodecLocalDelayRange_Result'>CodecDelay_GetCodecLocalDelayRange_Result</a></code>
            </td>
        </tr>
</table>

### RequestGattClient {#Connection.RequestGattClient}

<p>The following epitaphs may be sent by the server on error:</p>
<ul>
<li><code>ZX_ERR_ALREADY_BOUND</code>: A Client server has already been bound in this Connection
protocol. The existing Client should be used.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#Connection.RequestGattClient_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#Client'>Client</a></code>
            </td>
        </tr>
</table>


### TransferPeriodicAdvertisingSync {#Connection.TransferPeriodicAdvertisingSync}

<p>Send synchronization information for a periodic advertising train identified by <code>sync_id</code> to
the connected peer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>



#### Request {#Connection.TransferPeriodicAdvertisingSync_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionTransferPeriodicAdvertisingSyncRequest'>ConnectionTransferPeriodicAdvertisingSyncRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Connection.TransferPeriodicAdvertisingSync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Connection_TransferPeriodicAdvertisingSync_Result'>Connection_TransferPeriodicAdvertisingSync_Result</a></code>
            </td>
        </tr>
</table>

## IsochronousStream {#IsochronousStream}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=220)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>


### OnEstablished {#IsochronousStream.OnEstablished}

<p>Provide notification when a CIS is established, as initiated by a Central
(from ConnectedIsochronousGroup/EstablishStreams), or a Peripheral
(from Connection/AcceptCis).</p>




#### Response {#IsochronousStream.OnEstablished_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#IsochronousStreamOnEstablishedRequest'>IsochronousStreamOnEstablishedRequest</a></code>
            </td>
        </tr>
</table>

### Read {#IsochronousStream.Read}

<p>Receive data from an output (controller =&gt; host) ISO stream that has been established and
set up. Designed to be used with a hanging get pattern.</p>
<p>Can be invoked before the ISO data stream has been established and set up, but will not
return until after it has been set up and data has been received.</p>



#### Request {#IsochronousStream.Read_Request}

&lt;EMPTY&gt;


#### Response {#IsochronousStream.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#IsochronousStream_Read_Result'>IsochronousStream_Read_Result</a></code>
            </td>
        </tr>
</table>

### SetupDataPath {#IsochronousStream.SetupDataPath}

<p>Create an isochronous data path with the specified parameters. Only in-band (HCI) ISO
transport is currently supported.</p>
<p>Returns ZX_ERR_ALREADY_EXISTS if a ISO stream has already been created for this
direction.</p>
<p>Returns ZX_ERR_BAD_STATE if issued on a peripheral before a CIS request has been
accepted.</p>
<p>Returns ZX_ERR_INVALID_ARGS if the codec arguments are invalid or outside of the
controller's supported range.</p>



#### Request {#IsochronousStream.SetupDataPath_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#IsochronousStreamSetupDataPathRequest'>IsochronousStreamSetupDataPathRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#IsochronousStream.SetupDataPath_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#IsochronousStream_SetupDataPath_Result'>IsochronousStream_SetupDataPath_Result</a></code>
            </td>
        </tr>
</table>

### Write {#IsochronousStream.Write}

<p>Send data to an established ISO stream (host =&gt; controller).</p>
<p>Returns ZX_ERR_INTERNAL for any errors encountered.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#IsochronousStream.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#IsochronousStreamWriteRequest'>IsochronousStreamWriteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#IsochronousStream.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#IsochronousStream_Write_Result'>IsochronousStream_Write_Result</a></code>
            </td>
        </tr>
</table>

## PeriodicAdvertisingSync {#PeriodicAdvertisingSync}
*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=65)*
<p>Closed by the server when the sync fails to be established or is lost.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>


### Cancel {#PeriodicAdvertisingSync.Cancel}

<p>The server will end the synchronization and then close the protocol.
Synchronization will not be cancelled if other clients are synchronized to the same Periodic
Advertisement.
Synchronization can also be cancelled by closing the protocol on the client end.</p>



#### Request {#PeriodicAdvertisingSync.Cancel_Request}

&lt;EMPTY&gt;


### OnError {#PeriodicAdvertisingSync.OnError}

<p>Sent either when synchronization fails to be established or when synchronization is lost (after <code>OnEstablished</code>).
The protocol will close after sending this event.</p>




#### Response {#PeriodicAdvertisingSync.OnError_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncError'>PeriodicAdvertisingSyncError</a></code>
            </td>
        </tr>
</table>

### OnEstablished {#PeriodicAdvertisingSync.OnEstablished}

<p>Sent once when the sync is established.</p>




#### Response {#PeriodicAdvertisingSync.OnEstablished_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncOnEstablishedRequest'>PeriodicAdvertisingSyncOnEstablishedRequest</a></code>
            </td>
        </tr>
</table>

### SyncToSubevents {#PeriodicAdvertisingSync.SyncToSubevents}

<p>Synchronize to subevents of this periodic advertisement.</p>
<ul>
<li>error FAILED: The synchronization failed.</li>
</ul>



#### Request {#PeriodicAdvertisingSync.SyncToSubevents_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncSyncToSubeventsRequest'>PeriodicAdvertisingSyncSyncToSubeventsRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PeriodicAdvertisingSync.SyncToSubevents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSync_SyncToSubevents_Result'>PeriodicAdvertisingSync_SyncToSubevents_Result</a></code>
            </td>
        </tr>
</table>

### WatchAdvertisingReport {#PeriodicAdvertisingSync.WatchAdvertisingReport}

<p>Returns the next advertising report(s). Hangs until the next advertisement is received.
Only one call may be pending at a time.</p>



#### Request {#PeriodicAdvertisingSync.WatchAdvertisingReport_Request}

&lt;EMPTY&gt;


#### Response {#PeriodicAdvertisingSync.WatchAdvertisingReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSync_WatchAdvertisingReport_Result'>PeriodicAdvertisingSync_WatchAdvertisingReport_Result</a></code>
            </td>
        </tr>
</table>

## Peripheral {#Peripheral}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=161)*


### Advertise {#Peripheral.Advertise}

<p>Start advertising continuously as a LE peripheral. If advertising cannot
be initiated then <code>advertised_peripheral</code> will be closed and an error
will be returned.</p>
<p>This method may be called any number of times. To reconfigure an
advertisement, first close the original advertisement and then initiate
a new advertisement after an empty response is returned.</p>
<p>If the client closes its end of the
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisedPeripheral'>AdvertisedPeripheral</a> channel,
advertising will be stopped. If the handle is closed before the request
is fulfilled, advertising may be briefly enabled before it is
terminated. AdvertisedPeripheral lifetime is bounded by the lifetime of
the Peripheral protocol.</p>
<ul>
<li>request <code>parameters</code> Parameters used while configuring the advertising
instance.</li>
<li>request <code>advertised_peripheral</code> Protocol that remains valid for the
duration of this advertising session.</li>
</ul>
<ul>
<li>response An empty response will be sent when the advertisement is
successfully stopped (due to release of the <code>advertised_peripheral</code>
protocol). To prevent overlapping similar advertisements and transient
errors with limited advertising resources, waiting for a response is
recommended before calling <code>Advertise</code> again.</li>
</ul>
<ul>
<li>error If an error occurs, <code>advertised_peripheral</code> will be closed and a
<code>PeripheralError</code> will be returned.</li>
</ul>



#### Request {#Peripheral.Advertise_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#AdvertisingParameters'>AdvertisingParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>advertised_peripheral</code></td>
            <td>
                <code>client_end:<a class='link' href='#AdvertisedPeripheral'>AdvertisedPeripheral</a></code>
            </td>
        </tr>
</table>


#### Response {#Peripheral.Advertise_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peripheral_Advertise_Result'>Peripheral_Advertise_Result</a></code>
            </td>
        </tr>
</table>

### ListenL2cap {#Peripheral.ListenL2cap}

<p>Register a listener for incoming channels. The registry will assign a
PSM value that is unique for the local device, as well as open a
<a class='link' href='#ChannelListener'>ChannelListener</a> for accepting incoming channels. In the unlikely
event that all PSMs have been assigned, this call will fail with
<code>ZX_ERR_NO_RESOURCES</code>.</p>
<p>Note that the method of service discovery or advertising is defined by
the service or protocol, so it is the responsibility of the caller to
communicate the assigned PSM to any clients.</p>



#### Request {#Peripheral.ListenL2cap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistryListenL2capRequest'>ChannelListenerRegistryListenL2capRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Peripheral.ListenL2cap_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistry_ListenL2cap_Result'>ChannelListenerRegistry_ListenL2cap_Result</a></code>
            </td>
        </tr>
</table>

### OnPeerConnected {#Peripheral.OnPeerConnected}

<p>Event delivered when a remote LE central initiates a connection to this Peripheral when
connectable advertising is enabled via
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral.StartAdvertising'>Peripheral.StartAdvertising</a>.</p>
<p>The returned <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> handle can be used to interact with the
peer. It also represents a peripheral's ownership over the connection: the client can drop
the handle to request a disconnection. Similarly, the handle is closed by the system to
indicate that the connection to the peer has been lost.</p>
<ul>
<li>request <code>peer</code> Information about the central that initiated the connection.</li>
<li>request <code>connection</code> Represents the connection.</li>
</ul>
<p><b>DEPRECATED </b>- Use AdvertisedPeripheral.OnConnected instead</p>



#### Response {#Peripheral.OnPeerConnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='#Peer'>Peer</a></code>
            </td>
        </tr>
        <tr>
            <td><code>connection</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connection'>Connection</a></code>
            </td>
        </tr>
</table>

### StartAdvertising {#Peripheral.StartAdvertising}

<p>Start advertising as a LE peripheral. An empty response is sent to indicate when advertising
has successfully initiated. If advertising cannot be initiated, then the response will
contain a <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#PeripheralError'>PeripheralError</a>.</p>
<p>This method can get called any number of times and successive calls can be made to
reconfigure the advertising parameters. However only the most recent
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingHandle'>AdvertisingHandle</a> will remain valid.</p>
<p>An instance of <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral'>Peripheral</a> can only have one active advertisement at
a time. Clients must obtain multiple Peripheral instances for multiple simultaneous
advertisements.</p>
<p>If the client closes its end of the <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingHandle'>AdvertisingHandle</a> channel,
advertising will be stopped. If the handle is closed before the request is fulfilled,
advertising will be briefly enabled before it is terminated.</p>
<ul>
<li>request <code>parameters</code> Parameters used while configuring the advertising instance.</li>
<li>request <code>handle</code> Handle that remains valid for the duration of this advertising session.</li>
</ul>
<ul>
<li>error Returns a <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#PeripheralError'>PeripheralError</a> if advertising cannot be
initiated. In this case the <code>handle</code> will be closed.</li>
</ul>
<p><b>DEPRECATED </b></p>


#### Request {#Peripheral.StartAdvertising_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#AdvertisingParameters'>AdvertisingParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>server_end:<a class='link' href='#AdvertisingHandle'>AdvertisingHandle</a></code>
            </td>
        </tr>
</table>


#### Response {#Peripheral.StartAdvertising_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peripheral_StartAdvertising_Result'>Peripheral_StartAdvertising_Result</a></code>
            </td>
        </tr>
</table>

## PrivilegedCentral {#PrivilegedCentral}
*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=317)*
<p>Privileged version of the Central protocol, providing advanced features
like socket offload. This protocol should only be routed to trusted and
system components due to sensitive information and capabilities it composes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>


### Connect {#PrivilegedCentral.Connect}

<p>Connect to the peer with the given identifier.</p>
<p>The requested <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> represents the
client's interest on the LE connection to the peer. Closing the channel
removes interest, but may not result in disconnection if another client
holds a valid <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> to the same peer.</p>
<p>The <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> <code>handle</code> will be closed by the
system if the connection to the peer is lost or an error occurs.</p>
<p>The following epitaphs may be sent by the server on error:</p>
<ul>
<li>
<p><code>INVALID_ARGS</code>: Some of the parameters are invalid.</p>
</li>
<li>
<p><code>ALREADY_BOUND</code>: A Connection to the peer already exists for this Central. The existing
Connection should be used.</p>
</li>
<li>
<p><code>NOT_CONNECTED</code>: A connection could not be established.</p>
</li>
<li>
<p><code>CONNECTION_RESET</code>: The peer disconnected.</p>
</li>
<li>
<p>request <code>id</code> Identifier of the peer to initiate a connection to.</p>
</li>
<li>
<p>request <code>options</code> Options used to configure the connection.</p>
</li>
<li>
<p>request <code>handle</code> Handle that remains valid for the duration of this
connection.</p>
</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#PrivilegedCentral.Connect_Request}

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
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>server_end:<a class='link' href='#Connection'>Connection</a></code>
            </td>
        </tr>
</table>


### ConnectPeripheral {#PrivilegedCentral.ConnectPeripheral}

<p>Creates a connection to the peripheral device with the given identifier.
Returns the status of the operation in <code>status</code>.</p>
<p>On success, <code>gatt_client</code> will be bound and can be used for GATT client
role procedures. On failure, <code>gatt_client</code> will be closed and <code>status</code> will
indicate an error.</p>
<h1>Deprecation</h1>
<p>Use <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central.Connect'>Central.Connect</a> instead, and request a
<a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#Client'>Client</a> via
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection.RequestGattClient'>Connection.RequestGattClient</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>



#### Request {#PrivilegedCentral.ConnectPeripheral_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>gatt_client</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth.gatt/'>fuchsia.bluetooth.gatt</a>/<a class='link' href='../fuchsia.bluetooth.gatt/#Client'>Client</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.ConnectPeripheral_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### CreateConnectedIsochronousGroup {#PrivilegedCentral.CreateConnectedIsochronousGroup}

<p>Create a new Connected Iosochronous Group (CIG) with the specified parameters. This
operation is only valid when operating in the Central role for a connection.</p>
<p>If the Central channel is closed before the CIG is explicitly removed, the group will
be removed and disconnected.</p>
<p>On failure, returns an error code, see <code>CreateCigError</code>. On success, returns a unique
id allocated by the host.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#PrivilegedCentral.CreateConnectedIsochronousGroup_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CentralCreateConnectedIsochronousGroupRequest'>CentralCreateConnectedIsochronousGroupRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.CreateConnectedIsochronousGroup_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Central_CreateConnectedIsochronousGroup_Result'>Central_CreateConnectedIsochronousGroup_Result</a></code>
            </td>
        </tr>
</table>

### DisconnectPeripheral {#PrivilegedCentral.DisconnectPeripheral}

<p>Disconnects this Central's connection to the peripheral with the given identifier.</p>
<h1>Deprecation</h1>
<p>Only applies to connections created with <code>ConnectPeripheral</code>. Use
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central.Connect'>Central.Connect</a> and close the
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> handle to disconnect.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>



#### Request {#PrivilegedCentral.DisconnectPeripheral_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.DisconnectPeripheral_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### GetPeripheral {#PrivilegedCentral.GetPeripheral}

<p><strong>This method is not implemented by the Fuchsia core stack- TODO(https://fxbug.dev/42087303)</strong></p>
<p>Returns information about a single peripheral that is known to the system from previous scan,
connection, and/or bonding procedures based on its unique identifier. Returns null if
<code>identifier</code> is not recognized.</p>
<p><b>DEPRECATED </b></p>


#### Request {#PrivilegedCentral.GetPeripheral_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.GetPeripheral_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peripheral</code></td>
            <td>
                <code><a class='link' href='#RemoteDevice'>RemoteDevice</a>?</code>
            </td>
        </tr>
</table>

### GetPeripherals {#PrivilegedCentral.GetPeripherals}

<p>Returns the list of peripherals that are known to the system from previous scan, connection,
and/or bonding procedures. The results can be filtered based on service UUIDs that are known to
be present on the peripheral.</p>
<p>This method only returns peripherals (i.e. connectable devices).</p>
<p><b>DEPRECATED </b></p>


#### Request {#PrivilegedCentral.GetPeripherals_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a>&gt;?</code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.GetPeripherals_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peripherals</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RemoteDevice'>RemoteDevice</a>&gt;</code>
            </td>
        </tr>
</table>

### ListenL2cap {#PrivilegedCentral.ListenL2cap}

<p>Register a listener for incoming channels. The registry will assign a
PSM value that is unique for the local device, as well as open a
<a class='link' href='#ChannelListener'>ChannelListener</a> for accepting incoming channels. In the unlikely
event that all PSMs have been assigned, this call will fail with
<code>ZX_ERR_NO_RESOURCES</code>.</p>
<p>Note that the method of service discovery or advertising is defined by
the service or protocol, so it is the responsibility of the caller to
communicate the assigned PSM to any clients.</p>



#### Request {#PrivilegedCentral.ListenL2cap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistryListenL2capRequest'>ChannelListenerRegistryListenL2capRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.ListenL2cap_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistry_ListenL2cap_Result'>ChannelListenerRegistry_ListenL2cap_Result</a></code>
            </td>
        </tr>
</table>

### OnDeviceDiscovered {#PrivilegedCentral.OnDeviceDiscovered}

<p>Called for each peripheral/broadcaster that is discovered during a scan session. <code>rssi</code>
contains the received signal strength of the advertising packet that generated this event, if
available.</p>
<p><b>DEPRECATED </b></p>



#### Response {#PrivilegedCentral.OnDeviceDiscovered_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#RemoteDevice'>RemoteDevice</a></code>
            </td>
        </tr>
</table>

### OnPeripheralDisconnected {#PrivilegedCentral.OnPeripheralDisconnected}

<p>Called when this Central's connection to a peripheral with the given identifier is terminated.</p>
<h1>Deprecation</h1>
<p>Only sent for connections created with <code>ConnectPeripheral</code>. Use
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central.Connect'>Central.Connect</a> and watch for the
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> handle to close instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: NEXT</span></div>




#### Response {#PrivilegedCentral.OnPeripheralDisconnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr>
</table>

### OnScanStateChanged {#PrivilegedCentral.OnScanStateChanged}

<p>Called when the scan state changes, e.g. when a scan session terminates due to a call to
Central.StopScan() or another unexpected condition.</p>
<p><b>DEPRECATED </b></p>



#### Response {#PrivilegedCentral.OnScanStateChanged_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>scanning</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### Scan {#PrivilegedCentral.Scan}

<p>Scans for nearby LE peripherals and broadcasters. If the scan cannot be
initiated, then <code>result_watcher</code> will be closed with an epitaph.</p>
<p>A Central client is allowed to have only one active scan at a time.
Accordingly, only one Scan request can be outstanding at a time.
Additional calls to Scan will fail.</p>
<p>The lifetime of the scan session is tied to the <code>result_watcher</code>
protocol provided. The scan will be stopped if the channel is closed.</p>
<p>Once a scan is started, the <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#ScanResultWatcher'>ScanResultWatcher</a>
can be used to watch for scan results.</p>
<ul>
<li>request <code>options</code> Options used to configure the scan session.</li>
<li>request <code>result_watcher</code> Protocol that remains valid for the duration
of this scan session.</li>
</ul>
<ul>
<li>response An empty response will be sent to acknowledge the scan has
stopped.</li>
</ul>
<p>The following epitaphs may be sent by the server on error:</p>
<ul>
<li>error <code>ALREADY_EXISTS</code>: A scan is already in progress. Each <code>Central</code>
protocol is only allowed 1 active scan.</li>
<li>error <code>INVALID_ARGS</code>: Some of the scan <code>options</code> are invalid. See the
<code>ScanOptions</code> documentation.</li>
<li>error <code>INTERNAL</code>: An internal error occurred and a scan could not be
started.</li>
</ul>



#### Request {#PrivilegedCentral.Scan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ScanOptions'>ScanOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>result_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ScanResultWatcher'>ScanResultWatcher</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.Scan_Response}

&lt;EMPTY&gt;

### StartScan {#PrivilegedCentral.StartScan}

<p>Initiates a scan session for nearby peripherals and broadcasters. Discovered devices will be
reported via CentralDelegate.OnDeviceDiscovered(). If a scan session is already in progress,
<code>filter</code> will replace the existing session's filter.</p>
<p>If <code>filter</code> is null or empty (i.e. none of its fields has been populated) then the delegate
will be notified for all discoverable devices that are found. This is not recommended; clients
should generally filter results by at least one of <code>filter.service_uuids</code>,
<code>filter.service_data</code>, and/or <code>filter.manufacturer_identifier</code>.</p>
<p><b>DEPRECATED </b>- Use Scan instead</p>


#### Request {#PrivilegedCentral.StartScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#ScanFilter'>ScanFilter</a>?</code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedCentral.StartScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### StopScan {#PrivilegedCentral.StopScan}

<p>Terminate a previously started scan session.</p>
<p><b>DEPRECATED </b></p>


#### Request {#PrivilegedCentral.StopScan_Request}

&lt;EMPTY&gt;


### SyncToPeriodicAdvertising {#PrivilegedCentral.SyncToPeriodicAdvertising}

<p>Synchronize to a periodic advertising train. Reports will be delivered via the
<code>PeriodicAdvertisingSync</code> protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>



#### Request {#PrivilegedCentral.SyncToPeriodicAdvertising_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CentralSyncToPeriodicAdvertisingRequest'>CentralSyncToPeriodicAdvertisingRequest</a></code>
            </td>
        </tr>
</table>


## PrivilegedPeripheral {#PrivilegedPeripheral}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=251)*
<p>Privileged version of the Peripheral protocol.
This protocol should only be routed to trusted and system components. Using this protocol will
enable the client to break normal privacy restrictions which could leak information about the
location or owner of the device.</p>
<p>Use cases which reveal information are noted in documentation and marked as only available
through PrivilegedPeripheral, and are an error if used through Peripheral.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>


### Advertise {#PrivilegedPeripheral.Advertise}

<p>Start advertising continuously as a LE peripheral. If advertising cannot
be initiated then <code>advertised_peripheral</code> will be closed and an error
will be returned.</p>
<p>This method may be called any number of times. To reconfigure an
advertisement, first close the original advertisement and then initiate
a new advertisement after an empty response is returned.</p>
<p>If the client closes its end of the
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisedPeripheral'>AdvertisedPeripheral</a> channel,
advertising will be stopped. If the handle is closed before the request
is fulfilled, advertising may be briefly enabled before it is
terminated. AdvertisedPeripheral lifetime is bounded by the lifetime of
the Peripheral protocol.</p>
<ul>
<li>request <code>parameters</code> Parameters used while configuring the advertising
instance.</li>
<li>request <code>advertised_peripheral</code> Protocol that remains valid for the
duration of this advertising session.</li>
</ul>
<ul>
<li>response An empty response will be sent when the advertisement is
successfully stopped (due to release of the <code>advertised_peripheral</code>
protocol). To prevent overlapping similar advertisements and transient
errors with limited advertising resources, waiting for a response is
recommended before calling <code>Advertise</code> again.</li>
</ul>
<ul>
<li>error If an error occurs, <code>advertised_peripheral</code> will be closed and a
<code>PeripheralError</code> will be returned.</li>
</ul>



#### Request {#PrivilegedPeripheral.Advertise_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#AdvertisingParameters'>AdvertisingParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>advertised_peripheral</code></td>
            <td>
                <code>client_end:<a class='link' href='#AdvertisedPeripheral'>AdvertisedPeripheral</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedPeripheral.Advertise_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peripheral_Advertise_Result'>Peripheral_Advertise_Result</a></code>
            </td>
        </tr>
</table>

### ListenL2cap {#PrivilegedPeripheral.ListenL2cap}

<p>Register a listener for incoming channels. The registry will assign a
PSM value that is unique for the local device, as well as open a
<a class='link' href='#ChannelListener'>ChannelListener</a> for accepting incoming channels. In the unlikely
event that all PSMs have been assigned, this call will fail with
<code>ZX_ERR_NO_RESOURCES</code>.</p>
<p>Note that the method of service discovery or advertising is defined by
the service or protocol, so it is the responsibility of the caller to
communicate the assigned PSM to any clients.</p>



#### Request {#PrivilegedPeripheral.ListenL2cap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistryListenL2capRequest'>ChannelListenerRegistryListenL2capRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedPeripheral.ListenL2cap_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistry_ListenL2cap_Result'>ChannelListenerRegistry_ListenL2cap_Result</a></code>
            </td>
        </tr>
</table>

### OnPeerConnected {#PrivilegedPeripheral.OnPeerConnected}

<p>Event delivered when a remote LE central initiates a connection to this Peripheral when
connectable advertising is enabled via
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral.StartAdvertising'>Peripheral.StartAdvertising</a>.</p>
<p>The returned <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Connection'>Connection</a> handle can be used to interact with the
peer. It also represents a peripheral's ownership over the connection: the client can drop
the handle to request a disconnection. Similarly, the handle is closed by the system to
indicate that the connection to the peer has been lost.</p>
<ul>
<li>request <code>peer</code> Information about the central that initiated the connection.</li>
<li>request <code>connection</code> Represents the connection.</li>
</ul>
<p><b>DEPRECATED </b>- Use AdvertisedPeripheral.OnConnected instead</p>



#### Response {#PrivilegedPeripheral.OnPeerConnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='#Peer'>Peer</a></code>
            </td>
        </tr>
        <tr>
            <td><code>connection</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connection'>Connection</a></code>
            </td>
        </tr>
</table>

### StartAdvertising {#PrivilegedPeripheral.StartAdvertising}

<p>Start advertising as a LE peripheral. An empty response is sent to indicate when advertising
has successfully initiated. If advertising cannot be initiated, then the response will
contain a <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#PeripheralError'>PeripheralError</a>.</p>
<p>This method can get called any number of times and successive calls can be made to
reconfigure the advertising parameters. However only the most recent
<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingHandle'>AdvertisingHandle</a> will remain valid.</p>
<p>An instance of <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral'>Peripheral</a> can only have one active advertisement at
a time. Clients must obtain multiple Peripheral instances for multiple simultaneous
advertisements.</p>
<p>If the client closes its end of the <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingHandle'>AdvertisingHandle</a> channel,
advertising will be stopped. If the handle is closed before the request is fulfilled,
advertising will be briefly enabled before it is terminated.</p>
<ul>
<li>request <code>parameters</code> Parameters used while configuring the advertising instance.</li>
<li>request <code>handle</code> Handle that remains valid for the duration of this advertising session.</li>
</ul>
<ul>
<li>error Returns a <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#PeripheralError'>PeripheralError</a> if advertising cannot be
initiated. In this case the <code>handle</code> will be closed.</li>
</ul>
<p><b>DEPRECATED </b></p>


#### Request {#PrivilegedPeripheral.StartAdvertising_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#AdvertisingParameters'>AdvertisingParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>server_end:<a class='link' href='#AdvertisingHandle'>AdvertisingHandle</a></code>
            </td>
        </tr>
</table>


#### Response {#PrivilegedPeripheral.StartAdvertising_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Peripheral_StartAdvertising_Result'>Peripheral_StartAdvertising_Result</a></code>
            </td>
        </tr>
</table>

## ScanResultWatcher {#ScanResultWatcher}
*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=84)*
<p>Represents an active scan procedure. This protocol remains valid for the
duration of a scan and can be used to obtain scan results. The client can
close the protocol to stop scanning. If a scan is stopped by the system, the
protocol will be closed with the epitaph <code>CANCELED</code> to communicate this to
the client.</p>


### Watch {#ScanResultWatcher.Watch}

<p>Returns a list of all LE peers that satisfy the filters indicated in
<code>ScanOptions</code>. The first response(s) will return matching discovered
peers immediately. Subsequent calls receive a response only when peers
have been scanned or updated since the last call. If a second call to
<code>Watch</code> is erronously sent while one call is already pending, the scan
will be canceled and the protocol will be closed.</p>
<ul>
<li>response <code>updated</code> Peers that were added or updated since the last
call to Watch().</li>
</ul>



#### Request {#ScanResultWatcher.Watch_Request}

&lt;EMPTY&gt;


#### Response {#ScanResultWatcher.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Peer'>Peer</a>&gt;</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### AdvertisingDataDeprecated  {#AdvertisingDataDeprecated data-text="AdvertisingDataDeprecated"}
*Defined in [fuchsia.bluetooth.le/types_deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/types_deprecated.fidl;l=22)*
<p>Represents advertising and scan response data advertised by a broadcaster or peripheral.</p>
<p><b>DEPRECATED </b>- Use AdvertisingData instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AdvertisingDataDeprecated.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>Name of the device.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.tx_power_level">
            <td><code>tx_power_level</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Int8'>Int8</a>?</code>
            </td>
            <td><p>The radio transmission power level reported in the advertisement.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.appearance">
            <td><code>appearance</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UInt16'>UInt16</a>?</code>
            </td>
            <td><p>The appearance reported in the advertisemet.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.service_uuids">
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a>&gt;?</code>
            </td>
            <td><p>List of service UUIDs reported in the advertisement.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.service_data">
            <td><code>service_data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceDataEntry'>ServiceDataEntry</a>&gt;?</code>
            </td>
            <td><p>Service data included in the advertisement.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.manufacturer_specific_data">
            <td><code>manufacturer_specific_data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ManufacturerSpecificDataEntry'>ManufacturerSpecificDataEntry</a>&gt;?</code>
            </td>
            <td><p>Manufacturer specific data entries.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.solicited_service_uuids">
            <td><code>solicited_service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a>&gt;?</code>
            </td>
            <td><p>Service UUIDs that were solicited in the advertisement. Peripherals can invite centrals that
expose certain services to connect to them using service solicitation.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AdvertisingDataDeprecated.uris">
            <td><code>uris</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td><p>URIs included in the advertising packet.
These are full URIs (they are encoded/decoded automatically)</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelListener_Accept_Response  {#ChannelListener_Accept_Response data-text="ChannelListener_Accept_Response"}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=58)*

&lt;EMPTY&gt;

### ChannelListener_Connected_Response  {#ChannelListener_Connected_Response data-text="ChannelListener_Connected_Response"}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=69)*

&lt;EMPTY&gt;

### ConnectedIsochronousGroup_EstablishStreams_Response  {#ConnectedIsochronousGroup_EstablishStreams_Response data-text="ConnectedIsochronousGroup_EstablishStreams_Response"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=324)*

&lt;EMPTY&gt;

### Connection_AcceptPeriodicAdvertisingSyncTransfer_Response  {#Connection_AcceptPeriodicAdvertisingSyncTransfer_Response data-text="Connection_AcceptPeriodicAdvertisingSyncTransfer_Response"}
*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=216)*

&lt;EMPTY&gt;

### Connection_TransferPeriodicAdvertisingSync_Response  {#Connection_TransferPeriodicAdvertisingSync_Response data-text="Connection_TransferPeriodicAdvertisingSync_Response"}
*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=205)*

&lt;EMPTY&gt;

### IsochronousStream_SetupDataPath_Response  {#IsochronousStream_SetupDataPath_Response data-text="IsochronousStream_SetupDataPath_Response"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=258)*

&lt;EMPTY&gt;

### IsochronousStream_Write_Response  {#IsochronousStream_Write_Response data-text="IsochronousStream_Write_Response"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=290)*

&lt;EMPTY&gt;

### ManufacturerData  {#ManufacturerData data-text="ManufacturerData"}
*Defined in [fuchsia.bluetooth.le/advertising_data.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=35)*
<p>Entry in the <code>manufacturer_data</code> field of a <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingData'>AdvertisingData</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ManufacturerData.company_id">
            <td><code>company_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ManufacturerData.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:252</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ManufacturerSpecificDataEntry  {#ManufacturerSpecificDataEntry data-text="ManufacturerSpecificDataEntry"}
*Defined in [fuchsia.bluetooth.le/types_deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/types_deprecated.fidl;l=15)*
<p><b>DEPRECATED </b>- Use ManufacturerData instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ManufacturerSpecificDataEntry.company_id">
            <td><code>company_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ManufacturerSpecificDataEntry.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PeriodicAdvertisingSyncId  {#PeriodicAdvertisingSyncId data-text="PeriodicAdvertisingSyncId"}
*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=14)*
<p>64-bit unique value used by the system to identify a PeriodicAdvertisingSync.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PeriodicAdvertisingSyncId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PeriodicAdvertisingSync_SyncToSubevents_Response  {#PeriodicAdvertisingSync_SyncToSubevents_Response data-text="PeriodicAdvertisingSync_SyncToSubevents_Response"}
*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=101)*

&lt;EMPTY&gt;

### Peripheral_Advertise_Response  {#Peripheral_Advertise_Response data-text="Peripheral_Advertise_Response"}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=196)*

&lt;EMPTY&gt;

### Peripheral_StartAdvertising_Response  {#Peripheral_StartAdvertising_Response data-text="Peripheral_StartAdvertising_Response"}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=222)*

&lt;EMPTY&gt;

### RemoteDevice  {#RemoteDevice data-text="RemoteDevice"}
*Defined in [fuchsia.bluetooth.le/types_deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/types_deprecated.fidl;l=53)*
<p>Represents a remote Bluetooth Low Energy device. A RemoteDevice can represent a central,
broadcaster, or peripheral based on the API from which it was received.</p>
<p><b>DEPRECATED </b>- Use Peer instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RemoteDevice.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
            <td><p>Identifier that uniquely identifies this device on the current system.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RemoteDevice.connectable">
            <td><code>connectable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this device is connectable. Non-connectable devices are typically acting in the
LE broadcaster role.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RemoteDevice.rssi">
            <td><code>rssi</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Int8'>Int8</a>?</code>
            </td>
            <td><p>The last known RSSI of this device, if known.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RemoteDevice.advertising_data">
            <td><code>advertising_data</code></td>
            <td>
                <code><a class='link' href='#AdvertisingDataDeprecated'>AdvertisingDataDeprecated</a>?</code>
            </td>
            <td><p>Advertising data broadcast by this device if this device is a broadcaster or peripheral.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ScanFilter  {#ScanFilter data-text="ScanFilter"}
*Defined in [fuchsia.bluetooth.le/types_deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/types_deprecated.fidl;l=72)*
<p>Filter parameters for use during a scan. A discovered peripheral or broadcaster will be reported
to applications only if it satisfies all of the provided filter parameters. Null fields will be
ignored.</p>
<p><b>DEPRECATED </b>- Use Filter instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ScanFilter.service_uuids">
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a>&gt;?</code>
            </td>
            <td><p>Filter based on advertised service UUIDs. A peripheral that advertises at least one of the
entries in <code>service_uuids</code> will satisfy this filter.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ScanFilter.service_data_uuids">
            <td><code>service_data_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a>&gt;?</code>
            </td>
            <td><p>Filter based on service data containing one of the given UUIDs.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ScanFilter.manufacturer_identifier">
            <td><code>manufacturer_identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UInt16'>UInt16</a>?</code>
            </td>
            <td><p>Filter based on a company identifier present in the manufacturer data. If this filter parameter
is set, then the advertising payload must contain manufacturer specific data with the provided
company identifier to satisfy this filter.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ScanFilter.connectable">
            <td><code>connectable</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Bool'>Bool</a>?</code>
            </td>
            <td><p>Filter based on whether or not a device is connectable. For example, a client that is only
interested in peripherals that it can connect to can set this to true. Similarly a client can
scan only for braodcasters by setting this to false.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ScanFilter.name_substring">
            <td><code>name_substring</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>Filter results based on a portion of the advertised device name.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ScanFilter.max_path_loss">
            <td><code>max_path_loss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Int8'>Int8</a>?</code>
            </td>
            <td><p>Filter results based on the path loss of the radio wave. A device that matches this filter must
satisfy the following:</p>
<ol>
<li>Radio transmission power level and received signal strength must be available for the path
loss calculation;</li>
<li>The calculated path loss value must be less than, or equal to, <code>max_path_loss</code>.</li>
</ol>
</td>
            <td>No default</td>
        </tr>
</table>

### ServiceData  {#ServiceData data-text="ServiceData"}
*Defined in [fuchsia.bluetooth.le/advertising_data.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=29)*
<p>Entry in the <code>service_data</code> field of a <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingData'>AdvertisingData</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ServiceData.uuid">
            <td><code>uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ServiceData.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:252</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ServiceDataEntry  {#ServiceDataEntry data-text="ServiceDataEntry"}
*Defined in [fuchsia.bluetooth.le/types_deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/types_deprecated.fidl;l=9)*
<p><b>DEPRECATED </b>- Use ServiceData instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ServiceDataEntry.uuid">
            <td><code>uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#UuidString'>UuidString</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ServiceDataEntry.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### AdvertisingModeHint [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AdvertisingModeHint data-text="AdvertisingModeHint"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=37)*
<p>A client can indicate the transmission rate of advertising packets by specifying a mode. The
mode provides a hint to the system when configuring the controller with advertising interval and
window parameters.</p>
<p>The mode affects how quickly a scanner or central is able to discover the peripheral; however it
can have an adverse effect on power consumption. While the system will try to honor a client's
request, it is not guaranteed to do so.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AdvertisingModeHint.VERY_FAST">
<td><h3 id="AdvertisingModeHint.VERY_FAST" class="add-link hide-from-toc">VERY_FAST</h3></td>
            <td><code>1</code></td>
            <td><p>Advertise with a very short interval and window for fast discovery at the cost of higher
power consumption. This corresponds to a 30-60ms interval on the 1M PHYs and 90-180ms on the
coded PHY.</p>
</td>
        </tr>
        <tr id="AdvertisingModeHint.FAST">
<td><h3 id="AdvertisingModeHint.FAST" class="add-link hide-from-toc">FAST</h3></td>
            <td><code>2</code></td>
            <td><p>Advertise with a short interval and window that uses less power than <code>VERY_FAST</code>.
This corresponds to a 100-150ms interval on the 1M PHYs and 300-450ms on the coded PHY.</p>
</td>
        </tr>
        <tr id="AdvertisingModeHint.SLOW">
<td><h3 id="AdvertisingModeHint.SLOW" class="add-link hide-from-toc">SLOW</h3></td>
            <td><code>3</code></td>
            <td><p>Advertise with a moderate interval and window. This corresponds to 1-1.2s on the 1M PHYs and 3s
on the coded PHY.</p>
</td>
        </tr>
</table>

### CentralError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CentralError data-text="CentralError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=10)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CentralError.ABORTED">
<td><h3 id="CentralError.ABORTED" class="add-link hide-from-toc">ABORTED</h3></td>
            <td><code>1</code></td>
            <td><p>The request was aborted.</p>
</td>
        </tr>
        <tr id="CentralError.IN_PROGRESS">
<td><h3 id="CentralError.IN_PROGRESS" class="add-link hide-from-toc">IN_PROGRESS</h3></td>
            <td><code>2</code></td>
            <td><p>The request is already in progress.</p>
</td>
        </tr>
        <tr id="CentralError.INVALID_PARAMETERS">
<td><h3 id="CentralError.INVALID_PARAMETERS" class="add-link hide-from-toc">INVALID_PARAMETERS</h3></td>
            <td><code>3</code></td>
            <td><p>The provided parameters are invalid.</p>
</td>
        </tr>
        <tr id="CentralError.FAILED">
<td><h3 id="CentralError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>4</code></td>
            <td><p>Advertising could not be initiated due to a hardware or system error.</p>
</td>
        </tr>
</table>

### CigFramingOptions [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CigFramingOptions data-text="CigFramingOptions"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=93)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CigFramingOptions.UNFRAMED">
<td><h3 id="CigFramingOptions.UNFRAMED" class="add-link hide-from-toc">UNFRAMED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CigFramingOptions.FRAMED">
<td><h3 id="CigFramingOptions.FRAMED" class="add-link hide-from-toc">FRAMED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### CigPacking [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CigPacking data-text="CigPacking"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=99)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CigPacking.SEQUENTIAL">
<td><h3 id="CigPacking.SEQUENTIAL" class="add-link hide-from-toc">SEQUENTIAL</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CigPacking.INTERLEAVED">
<td><h3 id="CigPacking.INTERLEAVED" class="add-link hide-from-toc">INTERLEAVED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### CreateCigError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CreateCigError data-text="CreateCigError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=179)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CreateCigError.UNKNOWN">
<td><h3 id="CreateCigError.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>1</code></td>
            <td><p>The CIG could not be created because an unknown or unspecified error occurred unrelated
to the other errors defined below.</p>
</td>
        </tr>
        <tr id="CreateCigError.NOT_ENOUGH_RESOURCES">
<td><h3 id="CreateCigError.NOT_ENOUGH_RESOURCES" class="add-link hide-from-toc">NOT_ENOUGH_RESOURCES</h3></td>
            <td><code>2</code></td>
            <td><p>The CIG could not be created because it would exceed available resources.</p>
</td>
        </tr>
        <tr id="CreateCigError.INVALID_PARAMETERS">
<td><h3 id="CreateCigError.INVALID_PARAMETERS" class="add-link hide-from-toc">INVALID_PARAMETERS</h3></td>
            <td><code>3</code></td>
            <td><p>The CIG could not be created because the parameters supplied to CreateCig for the CIG or
for one or more CISes are invalid.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
</table>

### EstablishStreamsError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EstablishStreamsError data-text="EstablishStreamsError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=199)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EstablishStreamsError.NOT_SUPPORTED">
<td><h3 id="EstablishStreamsError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>1</code></td>
            <td><p>The controller does not support a CIS with the parameters specified for it.</p>
</td>
        </tr>
        <tr id="EstablishStreamsError.DUPLICATE_CIS">
<td><h3 id="EstablishStreamsError.DUPLICATE_CIS" class="add-link hide-from-toc">DUPLICATE_CIS</h3></td>
            <td><code>2</code></td>
            <td><p>The same CIS was specified multiple times in a call.</p>
</td>
        </tr>
        <tr id="EstablishStreamsError.CIS_ALREADY_ESTABLISHED">
<td><h3 id="EstablishStreamsError.CIS_ALREADY_ESTABLISHED" class="add-link hide-from-toc">CIS_ALREADY_ESTABLISHED</h3></td>
            <td><code>3</code></td>
            <td><p>One or more CISes specified already exist.</p>
</td>
        </tr>
        <tr id="EstablishStreamsError.PEER_NOT_CONNECTED">
<td><h3 id="EstablishStreamsError.PEER_NOT_CONNECTED" class="add-link hide-from-toc">PEER_NOT_CONNECTED</h3></td>
            <td><code>4</code></td>
            <td><p>One or more of the peers specified in the CIS parameters are not connected.</p>
</td>
        </tr>
        <tr id="EstablishStreamsError.PEER_PARAMETERS_OUT_OF_RANGE">
<td><h3 id="EstablishStreamsError.PEER_PARAMETERS_OUT_OF_RANGE" class="add-link hide-from-toc">PEER_PARAMETERS_OUT_OF_RANGE</h3></td>
            <td><code>5</code></td>
            <td><p>Expected peers were provided at CIG creation, and one or more peers
requested did not satisfy the parameters of the CIG decided by that
set.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

### IsoPacketStatusFlag [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#IsoPacketStatusFlag data-text="IsoPacketStatusFlag"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=79)*
<p>Flags indicating validity of data received from an isochronous channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="IsoPacketStatusFlag.VALID_DATA">
<td><h3 id="IsoPacketStatusFlag.VALID_DATA" class="add-link hide-from-toc">VALID_DATA</h3></td>
            <td><code>0</code></td>
            <td><p>Valid data. The complete SDU was received correctly.</p>
</td>
        </tr>
        <tr id="IsoPacketStatusFlag.DATA_WITH_POSSIBLE_ERRORS">
<td><h3 id="IsoPacketStatusFlag.DATA_WITH_POSSIBLE_ERRORS" class="add-link hide-from-toc">DATA_WITH_POSSIBLE_ERRORS</h3></td>
            <td><code>1</code></td>
            <td><p>Possibly invalid data. One ore more of the fragments received may contain errors or part of
the packet may be missing.</p>
</td>
        </tr>
        <tr id="IsoPacketStatusFlag.LOST_DATA">
<td><h3 id="IsoPacketStatusFlag.LOST_DATA" class="add-link hide-from-toc">LOST_DATA</h3></td>
            <td><code>2</code></td>
            <td><p>Parts of the packet were not received correctly.</p>
</td>
        </tr>
</table>

### PeriodicAdvertisingSyncError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PeriodicAdvertisingSyncError data-text="PeriodicAdvertisingSyncError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=56)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSyncError.INITIAL_SYNCHRONIZATION_FAILED">
<td><h3 id="PeriodicAdvertisingSyncError.INITIAL_SYNCHRONIZATION_FAILED" class="add-link hide-from-toc">INITIAL_SYNCHRONIZATION_FAILED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncError.SYNCHRONIZATION_LOST">
<td><h3 id="PeriodicAdvertisingSyncError.SYNCHRONIZATION_LOST" class="add-link hide-from-toc">SYNCHRONIZATION_LOST</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncError.NOT_SUPPORTED_LOCAL">
<td><h3 id="PeriodicAdvertisingSyncError.NOT_SUPPORTED_LOCAL" class="add-link hide-from-toc">NOT_SUPPORTED_LOCAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncError.NOT_SUPPORTED_REMOTE">
<td><h3 id="PeriodicAdvertisingSyncError.NOT_SUPPORTED_REMOTE" class="add-link hide-from-toc">NOT_SUPPORTED_REMOTE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### PeriodicAdvertisingSyncTransferError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PeriodicAdvertisingSyncTransferError data-text="PeriodicAdvertisingSyncTransferError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=120)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSyncTransferError.FAILED">
<td><h3 id="PeriodicAdvertisingSyncTransferError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncTransferError.INVALID_SYNC_ID">
<td><h3 id="PeriodicAdvertisingSyncTransferError.INVALID_SYNC_ID" class="add-link hide-from-toc">INVALID_SYNC_ID</h3></td>
            <td><code>1</code></td>
            <td><p>The <code>PeriodicAdvertisingSyncId</code> does not correspond to an active <code>PeriodicAdvertisingSync</code>.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingSyncTransferError.TRANSFER_ALREADY_PENDING">
<td><h3 id="PeriodicAdvertisingSyncTransferError.TRANSFER_ALREADY_PENDING" class="add-link hide-from-toc">TRANSFER_ALREADY_PENDING</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncTransferError.NOT_SUPPORTED_LOCAL">
<td><h3 id="PeriodicAdvertisingSyncTransferError.NOT_SUPPORTED_LOCAL" class="add-link hide-from-toc">NOT_SUPPORTED_LOCAL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncTransferError.NOT_SUPPORTED_REMOTE">
<td><h3 id="PeriodicAdvertisingSyncTransferError.NOT_SUPPORTED_REMOTE" class="add-link hide-from-toc">NOT_SUPPORTED_REMOTE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### PeripheralError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PeripheralError data-text="PeripheralError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=8)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PeripheralError.NOT_SUPPORTED">
<td><h3 id="PeripheralError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>1</code></td>
            <td><p>The operation or parameters requested are not supported on the current hardware.</p>
</td>
        </tr>
        <tr id="PeripheralError.ADVERTISING_DATA_TOO_LONG">
<td><h3 id="PeripheralError.ADVERTISING_DATA_TOO_LONG" class="add-link hide-from-toc">ADVERTISING_DATA_TOO_LONG</h3></td>
            <td><code>2</code></td>
            <td><p>The provided advertising data exceeds the maximum allowed length when encoded.</p>
</td>
        </tr>
        <tr id="PeripheralError.SCAN_RESPONSE_DATA_TOO_LONG">
<td><h3 id="PeripheralError.SCAN_RESPONSE_DATA_TOO_LONG" class="add-link hide-from-toc">SCAN_RESPONSE_DATA_TOO_LONG</h3></td>
            <td><code>3</code></td>
            <td><p>The provided scan response data exceeds the maximum allowed length when encoded.</p>
</td>
        </tr>
        <tr id="PeripheralError.INVALID_PARAMETERS">
<td><h3 id="PeripheralError.INVALID_PARAMETERS" class="add-link hide-from-toc">INVALID_PARAMETERS</h3></td>
            <td><code>4</code></td>
            <td><p>The requested parameters are invalid.</p>
</td>
        </tr>
        <tr id="PeripheralError.ABORTED">
<td><h3 id="PeripheralError.ABORTED" class="add-link hide-from-toc">ABORTED</h3></td>
            <td><code>5</code></td>
            <td><p>The request to start advertising was aborted, for example by issuing a new request with new
parameters.</p>
</td>
        </tr>
        <tr id="PeripheralError.FAILED">
<td><h3 id="PeripheralError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>6</code></td>
            <td><p>Advertising could not be initiated due to a hardware or system error.</p>
</td>
        </tr>
</table>

### PhysicalLayer [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PhysicalLayer data-text="PhysicalLayer"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.le/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/phy.fidl;l=8)*
<p>The physical layer configuration for LE radio transmissions.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PhysicalLayer.LE_1M">
<td><h3 id="PhysicalLayer.LE_1M" class="add-link hide-from-toc">LE_1M</h3></td>
            <td><code>1</code></td>
            <td><p>The 1 Megabit PHY is the original and default PHY with balanced throughput and range.</p>
</td>
        </tr>
        <tr id="PhysicalLayer.LE_2M">
<td><h3 id="PhysicalLayer.LE_2M" class="add-link hide-from-toc">LE_2M</h3></td>
            <td><code>2</code></td>
            <td><p>The 2 Megabit PHY supports increased throughput at
the cost of a reduced range.</p>
</td>
        </tr>
        <tr id="PhysicalLayer.LE_CODED">
<td><h3 id="PhysicalLayer.LE_CODED" class="add-link hide-from-toc">LE_CODED</h3></td>
            <td><code>3</code></td>
            <td><p>The Coded PHY increases the maximum range by using enhanced error
detection and correction at the cost of reduced throughput.</p>
</td>
        </tr>
</table>


## **TABLES**

### AcceptedChannelParameters  {#AcceptedChannelParameters data-text="AcceptedChannelParameters"}


*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=14)*
<p>The set of parameters for accepting a channel when listening for new channel
connections.</p>
<p>See <a class='link' href='../ChannelListenerRegistry/'>ChannelListenerRegistry</a>/<a class='link' href='../ChannelListenerRegistry/#ListenL2cap'>ListenL2cap</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AcceptedChannelParameters.accepted_channel_modes">
<td><h3 id="AcceptedChannelParameters.accepted_channel_modes" class="add-link hide-from-toc">1</h3></td>
            <td><code>accepted_channel_modes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ChannelMode'>ChannelMode</a>&gt;</code>
            </td>
            <td><p>All channel modes that should be accepted while listening. Must contain
at least one channel mode or the call will fail with
<code>ZX_ERR_INVALID_ARGS</code>.
Required.</p>
</td>
        </tr>
        <tr id="AcceptedChannelParameters.max_packet_size">
<td><h3 id="AcceptedChannelParameters.max_packet_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_packet_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum supported packet size for receiving.
Optional. If not provided, the size will be determined by the Bluetooth
system. No guarantees are given regarding the size selected.</p>
</td>
        </tr>
</table>

### AdvertisingData  {#AdvertisingData data-text="AdvertisingData"}


*Defined in [fuchsia.bluetooth.le/advertising_data.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=42)*
<p>Represents advertising and scan response data that are transmitted by a LE peripheral or
broadcaster.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdvertisingData.name">
<td><h3 id="AdvertisingData.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>Long or short name of the device.</p>
</td>
        </tr>
        <tr id="AdvertisingData.appearance">
<td><h3 id="AdvertisingData.appearance" class="add-link hide-from-toc">2</h3></td>
            <td><code>appearance</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Appearance'>Appearance</a></code>
            </td>
            <td><p>The appearance of the device.</p>
</td>
        </tr>
        <tr id="AdvertisingData.tx_power_level">
<td><h3 id="AdvertisingData.tx_power_level" class="add-link hide-from-toc">3</h3></td>
            <td><code>tx_power_level</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p><b>DEPRECATED </b>- Use include_tx_power_level instead. This value will be ignored.</p></td>
        </tr>
        <tr id="AdvertisingData.service_uuids">
<td><h3 id="AdvertisingData.service_uuids" class="add-link hide-from-toc">4</h3></td>
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;</code>
            </td>
            <td><p>Service UUIDs.</p>
</td>
        </tr>
        <tr id="AdvertisingData.service_data">
<td><h3 id="AdvertisingData.service_data" class="add-link hide-from-toc">5</h3></td>
            <td><code>service_data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceData'>ServiceData</a>&gt;</code>
            </td>
            <td><p>Service data entries.</p>
</td>
        </tr>
        <tr id="AdvertisingData.manufacturer_data">
<td><h3 id="AdvertisingData.manufacturer_data" class="add-link hide-from-toc">6</h3></td>
            <td><code>manufacturer_data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ManufacturerData'>ManufacturerData</a>&gt;</code>
            </td>
            <td><p>Manufacturer-specific data entries.</p>
</td>
        </tr>
        <tr id="AdvertisingData.uris">
<td><h3 id="AdvertisingData.uris" class="add-link hide-from-toc">7</h3></td>
            <td><code>uris</code></td>
            <td>
                <code>vector&lt;string:278&gt;</code>
            </td>
            <td><p>String representing a URI to be advertised, as defined in <a href="https://tools.ietf.org/html/std66">IETF STD 66</a>.
Each entry should be a UTF-8 string including the scheme. For more information, see:</p>
<ul>
<li>https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml for allowed schemes;</li>
<li>https://www.bluetooth.com/specifications/assigned-numbers/uri-scheme-name-string-mapping
for code-points used by the system to compress the scheme to save space in the payload.</li>
</ul>
</td>
        </tr>
        <tr id="AdvertisingData.include_tx_power_level">
<td><h3 id="AdvertisingData.include_tx_power_level" class="add-link hide-from-toc">8</h3></td>
            <td><code>include_tx_power_level</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the current TX power level should be included in the advertising data.</p>
</td>
        </tr>
        <tr id="AdvertisingData.resolvable_set_identifier">
<td><h3 id="AdvertisingData.resolvable_set_identifier" class="add-link hide-from-toc">9</h3></td>
            <td><code>resolvable_set_identifier</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;6&gt;</code>
            </td>
            <td><p>Identifies the peer as belonging to a Coordinated Set.
Resolution and generation of this parameter is defined in the
Coordinated Set Identification Service Specification.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="AdvertisingData.broadcast_name">
<td><h3 id="AdvertisingData.broadcast_name" class="add-link hide-from-toc">10</h3></td>
            <td><code>broadcast_name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>The broadcast name string can be used by a user interface on a scanning
device that displays information on the available broadcast sources.</p>
<p>Multiple devices with the same Broadcast Name may be transmitting the
same data, allowing devices to choose one.  At least 4 unicode characters
long and no more than 32 characters.</p>
<p>Defined in the Public Broadcast Profile specification.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
</table>

### AdvertisingParameters  {#AdvertisingParameters data-text="AdvertisingParameters"}


*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=71)*
<p>Represents the parameters for configuring advertisements.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdvertisingParameters.data">
<td><h3 id="AdvertisingParameters.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td><p>The fields that will be encoded in the data section of advertising packets.</p>
<p>This field is required.</p>
</td>
        </tr>
        <tr id="AdvertisingParameters.scan_response">
<td><h3 id="AdvertisingParameters.scan_response" class="add-link hide-from-toc">2</h3></td>
            <td><code>scan_response</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td><p>The fields that are to be sent in a scan response packet. Clients may use this to send
additional data that does not fit inside an advertising packet on platforms that do not
support the advertising data length extensions.</p>
<p>If present advertisements will be configured to be scannable.</p>
</td>
        </tr>
        <tr id="AdvertisingParameters.mode_hint">
<td><h3 id="AdvertisingParameters.mode_hint" class="add-link hide-from-toc">3</h3></td>
            <td><code>mode_hint</code></td>
            <td>
                <code><a class='link' href='#AdvertisingModeHint'>AdvertisingModeHint</a></code>
            </td>
            <td><p>The desired advertising frequency. See <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingModeHint'>AdvertisingModeHint</a>.
Defaults to <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#AdvertisingModeHint.SLOW'>AdvertisingModeHint.SLOW</a> if not present.</p>
</td>
        </tr>
        <tr id="AdvertisingParameters.connectable">
<td><h3 id="AdvertisingParameters.connectable" class="add-link hide-from-toc">4</h3></td>
            <td><code>connectable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If present and true then the controller will broadcast connectable advertisements which
allows remote LE centrals to initiate a connection to the Peripheral. If false or otherwise
not present then the advertisements will be non-connectable.</p>
<h1>Deprecation</h1>
<p>Prefer to use <code>connection_options</code> for new code.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: NEXT</span></div>
</td>
        </tr>
        <tr id="AdvertisingParameters.connection_options">
<td><h3 id="AdvertisingParameters.connection_options" class="add-link hide-from-toc">5</h3></td>
            <td><code>connection_options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
            <td><p>If present, the controller will broadcast connectable advertisements
which allow peers to initiate connections to the Peripheral. The fields
of <code>ConnectionOptions</code> will configure any connections set up from
advertising.</p>
</td>
        </tr>
        <tr id="AdvertisingParameters.advertising_procedure">
<td><h3 id="AdvertisingParameters.advertising_procedure" class="add-link hide-from-toc">6</h3></td>
            <td><code>advertising_procedure</code></td>
            <td>
                <code><a class='link' href='#AdvertisingProcedure'>AdvertisingProcedure</a></code>
            </td>
            <td><p>Specifies the advertising type to use (e.g. legacy, extended, etc).</p>
<p>If not present, we default to legacy advertising to maintain optimal compatibility with
pre-Bluetooth 5.0 devices. See field descriptions within AdvertisingProcedure for more
information.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="AdvertisingParameters.address_type">
<td><h3 id="AdvertisingParameters.address_type" class="add-link hide-from-toc">7</h3></td>
            <td><code>address_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#AddressType'>AddressType</a></code>
            </td>
            <td><p>If privacy is not enabled, the address type will always be public.</p>
<p>If privacy is enabled and the client is not privileged, the address will be a random
private address (either resolvable or non-resolvable). A non-privileged client requesting a
public address will return an error.</p>
<p>If privacy is enabled and the client is privileged, they may request any address type,
or will default to a random private address.</p>
<p>If this field is unset, the address type will be public or random depending on if privacy
is enabled in the system.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
</table>

### BroadcastIsochronousGroupInfo  {#BroadcastIsochronousGroupInfo data-text="BroadcastIsochronousGroupInfo"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=297)*
<p>The "BIGInfo" parameters describing an LE Audio Broadcast Isochronous Group (BIG).
Missing fields to be added as part of fxbug.dev/429213165.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BroadcastIsochronousGroupInfo.streams_count">
<td><h3 id="BroadcastIsochronousGroupInfo.streams_count" class="add-link hide-from-toc">1</h3></td>
            <td><code>streams_count</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The number of Broadcast Isochronous Streams in this group.</p>
</td>
        </tr>
        <tr id="BroadcastIsochronousGroupInfo.max_sdu_size">
<td><h3 id="BroadcastIsochronousGroupInfo.max_sdu_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_sdu_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum size of an isochronous SDU.</p>
</td>
        </tr>
        <tr id="BroadcastIsochronousGroupInfo.phy">
<td><h3 id="BroadcastIsochronousGroupInfo.phy" class="add-link hide-from-toc">3</h3></td>
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='#PhysicalLayer'>PhysicalLayer</a></code>
            </td>
            <td><p>The PHY used for transmission of data.</p>
</td>
        </tr>
        <tr id="BroadcastIsochronousGroupInfo.encryption">
<td><h3 id="BroadcastIsochronousGroupInfo.encryption" class="add-link hide-from-toc">4</h3></td>
            <td><code>encryption</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the BIG is encrypted.</p>
</td>
        </tr>
</table>

### BroadcastIsochronousGroupInfoReport  {#BroadcastIsochronousGroupInfoReport data-text="BroadcastIsochronousGroupInfoReport"}


*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=35)*
<p>A BIGInfo report that was received with a periodic advertisement.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BroadcastIsochronousGroupInfoReport.info">
<td><h3 id="BroadcastIsochronousGroupInfoReport.info" class="add-link hide-from-toc">1</h3></td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BroadcastIsochronousGroupInfo'>BroadcastIsochronousGroupInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BroadcastIsochronousGroupInfoReport.timestamp">
<td><h3 id="BroadcastIsochronousGroupInfoReport.timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The timestamp when the report was received by the host.</p>
</td>
        </tr>
</table>

### CentralCreateConnectedIsochronousGroupRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CentralCreateConnectedIsochronousGroupRequest data-text="CentralCreateConnectedIsochronousGroupRequest"}


*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=194)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CentralCreateConnectedIsochronousGroupRequest.cig_parameters">
<td><h3 id="CentralCreateConnectedIsochronousGroupRequest.cig_parameters" class="add-link hide-from-toc">1</h3></td>
            <td><code>cig_parameters</code></td>
            <td>
                <code><a class='link' href='#CigParameters'>CigParameters</a></code>
            </td>
            <td><p>Required. Parameters for the CIG.</p>
</td>
        </tr>
        <tr id="CentralCreateConnectedIsochronousGroupRequest.cis_requested_parameters">
<td><h3 id="CentralCreateConnectedIsochronousGroupRequest.cis_requested_parameters" class="add-link hide-from-toc">2</h3></td>
            <td><code>cis_requested_parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CisRequestedParameters'>CisRequestedParameters</a>&gt;:31</code>
            </td>
            <td><p>Required. At least one CIS must be included.</p>
</td>
        </tr>
        <tr id="CentralCreateConnectedIsochronousGroupRequest.cig">
<td><h3 id="CentralCreateConnectedIsochronousGroupRequest.cig" class="add-link hide-from-toc">3</h3></td>
            <td><code>cig</code></td>
            <td>
                <code>server_end:<a class='link' href='#ConnectedIsochronousGroup'>ConnectedIsochronousGroup</a></code>
            </td>
            <td><p>Required. ConnectedIsochronousGroup protocol to connect.</p>
</td>
        </tr>
</table>

### CentralSyncToPeriodicAdvertisingRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CentralSyncToPeriodicAdvertisingRequest data-text="CentralSyncToPeriodicAdvertisingRequest"}


*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=168)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CentralSyncToPeriodicAdvertisingRequest.peer_id">
<td><h3 id="CentralSyncToPeriodicAdvertisingRequest.peer_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Identifier of the peer transmitting the periodic advertisement, as indicated via
<code>Peer.periodic_advertising_interval</code>.
Required.</p>
</td>
        </tr>
        <tr id="CentralSyncToPeriodicAdvertisingRequest.advertising_sid">
<td><h3 id="CentralSyncToPeriodicAdvertisingRequest.advertising_sid" class="add-link hide-from-toc">2</h3></td>
            <td><code>advertising_sid</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The Advertising SID of the advertisement used to synchronize. This is found in a
standard scan result (<code>Peer.advertising_sid</code>).
Required.</p>
</td>
        </tr>
        <tr id="CentralSyncToPeriodicAdvertisingRequest.sync">
<td><h3 id="CentralSyncToPeriodicAdvertisingRequest.sync" class="add-link hide-from-toc">3</h3></td>
            <td><code>sync</code></td>
            <td>
                <code>server_end:<a class='link' href='#PeriodicAdvertisingSync'>PeriodicAdvertisingSync</a></code>
            </td>
            <td><p>Upon successful synchronization, the <code>PeriodicAdvertisingSync.OnEstablished</code> event will
be sent. See <code>PeriodicAdvertisingSync</code> for failure epitaphs.
Required.</p>
</td>
        </tr>
        <tr id="CentralSyncToPeriodicAdvertisingRequest.config">
<td><h3 id="CentralSyncToPeriodicAdvertisingRequest.config" class="add-link hide-from-toc">4</h3></td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncConfiguration'>PeriodicAdvertisingSyncConfiguration</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Central_CreateConnectedIsochronousGroup_Response  {#Central_CreateConnectedIsochronousGroup_Response data-text="Central_CreateConnectedIsochronousGroup_Response"}


*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=201)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Central_CreateConnectedIsochronousGroup_Response.cig_id">
<td><h3 id="Central_CreateConnectedIsochronousGroup_Response.cig_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>cig_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>A unique CIG_ID, allocated by the host.</p>
</td>
        </tr>
</table>

### ChannelListenerConnectedRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ChannelListenerConnectedRequest data-text="ChannelListenerConnectedRequest"}


*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=62)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelListenerConnectedRequest.channel">
<td><h3 id="ChannelListenerConnectedRequest.channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Channel'>Channel</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ChannelListenerConnectedRequest.ext_offload">
<td><h3 id="ChannelListenerConnectedRequest.ext_offload" class="add-link hide-from-toc">2</h3></td>
            <td><code>ext_offload</code></td>
            <td>
                <code>client_end:<a class='link' href='#ChannelOffloadExt'>ChannelOffloadExt</a></code>
            </td>
            <td><p>Channel offload extension. See ChannelOffloadExt.
Only present for privileged clients, enabling them to initiate
channel offloading.</p>
</td>
        </tr>
</table>

### ChannelListenerRegistryListenL2capRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ChannelListenerRegistryListenL2capRequest data-text="ChannelListenerRegistryListenL2capRequest"}


*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=91)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelListenerRegistryListenL2capRequest.parameters">
<td><h3 id="ChannelListenerRegistryListenL2capRequest.parameters" class="add-link hide-from-toc">1</h3></td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#AcceptedChannelParameters'>AcceptedChannelParameters</a></code>
            </td>
            <td><p>Accepted parameters for the local side of the channel.</p>
</td>
        </tr>
        <tr id="ChannelListenerRegistryListenL2capRequest.listener">
<td><h3 id="ChannelListenerRegistryListenL2capRequest.listener" class="add-link hide-from-toc">2</h3></td>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#ChannelListener'>ChannelListener</a></code>
            </td>
            <td><p>The channel listener protocol to open.</p>
</td>
        </tr>
</table>

### ChannelListenerRegistry_ListenL2cap_Response  {#ChannelListenerRegistry_ListenL2cap_Response data-text="ChannelListenerRegistry_ListenL2cap_Response"}


*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=96)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelListenerRegistry_ListenL2cap_Response.psm">
<td><h3 id="ChannelListenerRegistry_ListenL2cap_Response.psm" class="add-link hide-from-toc">1</h3></td>
            <td><code>psm</code></td>
            <td>
                <code><a class='link' href='#Psm'>Psm</a></code>
            </td>
            <td><p>PSM assigned by the registry. Guaranteed to be in the <code>DYNAMIC</code>
range of PSM values.</p>
</td>
        </tr>
</table>

### ChannelOffloadExtStartOffloadRequest  {#ChannelOffloadExtStartOffloadRequest data-text="ChannelOffloadExtStartOffloadRequest"}


*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=40)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ChannelOffloadExt_StartOffload_Response  {#ChannelOffloadExt_StartOffload_Response data-text="ChannelOffloadExt_StartOffload_Response"}


*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=40)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelOffloadExt_StartOffload_Response.offload_parameters">
<td><h3 id="ChannelOffloadExt_StartOffload_Response.offload_parameters" class="add-link hide-from-toc">1</h3></td>
            <td><code>offload_parameters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#L2capChannelOffloadParameters'>L2capChannelOffloadParameters</a></code>
            </td>
            <td></td>
        </tr>
</table>

### CigParameters  {#CigParameters data-text="CigParameters"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=105)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CigParameters.sdu_interval_c_to_p">
<td><h3 id="CigParameters.sdu_interval_c_to_p" class="add-link hide-from-toc">1</h3></td>
            <td><code>sdu_interval_c_to_p</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Interval between the start of consecutive SDUs (central =&gt; peripheral,
microseconds). This is a function of the codec being used.
Required.</p>
</td>
        </tr>
        <tr id="CigParameters.sdu_interval_p_to_c">
<td><h3 id="CigParameters.sdu_interval_p_to_c" class="add-link hide-from-toc">2</h3></td>
            <td><code>sdu_interval_p_to_c</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Interval between the start of consecutive SDUs (peripheral =&gt; central,
microseconds). This is a function of the codec being used.
Required.</p>
</td>
        </tr>
        <tr id="CigParameters.packing">
<td><h3 id="CigParameters.packing" class="add-link hide-from-toc">3</h3></td>
            <td><code>packing</code></td>
            <td>
                <code><a class='link' href='#CigPacking'>CigPacking</a></code>
            </td>
            <td><p>The preferred method of arranging subevents of multiple CISes. The
controller may ignore this parameter.
Optional. If not specified, SEQUENTIAL will be used.</p>
</td>
        </tr>
        <tr id="CigParameters.framing">
<td><h3 id="CigParameters.framing" class="add-link hide-from-toc">4</h3></td>
            <td><code>framing</code></td>
            <td>
                <code><a class='link' href='#CigFramingOptions'>CigFramingOptions</a></code>
            </td>
            <td><p>Specifies inclusion of time offset values in data frame.
Optional. If not specified, UNFRAMED will be used.</p>
</td>
        </tr>
        <tr id="CigParameters.max_transport_latency_c_to_p">
<td><h3 id="CigParameters.max_transport_latency_c_to_p" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_transport_latency_c_to_p</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum latency, in milliseconds, between controllers (central =&gt;
peripheral).
Required.</p>
</td>
        </tr>
        <tr id="CigParameters.max_transport_latency_p_to_c">
<td><h3 id="CigParameters.max_transport_latency_p_to_c" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_transport_latency_p_to_c</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum latency, in milliseconds, between controllers (peripheral =&gt;
central).
Required.</p>
</td>
        </tr>
        <tr id="CigParameters.expected_peers">
<td><h3 id="CigParameters.expected_peers" class="add-link hide-from-toc">7</h3></td>
            <td><code>expected_peers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;</code>
            </td>
            <td><p>The expected or intended peers to join this CIG, if known. This may be
used to optimize parameters, but may limit the set of peers that can
connect to the group.
Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

### CisEstablishedParameters  {#CisEstablishedParameters data-text="CisEstablishedParameters"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=40)*
<p>Established configuration for a single CIS.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CisEstablishedParameters.cig_sync_delay">
<td><h3 id="CisEstablishedParameters.cig_sync_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>cig_sync_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Maximum time for transmission of PDUs of all CISes in a CIG event.
In the range [234, 8388607] microseconds.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="CisEstablishedParameters.cis_sync_delay">
<td><h3 id="CisEstablishedParameters.cis_sync_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>cis_sync_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The maximum time for transmission of PDUs of the specified CIS in a CIG
event. In the range [234, 8388607] microseconds.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="CisEstablishedParameters.max_subevents">
<td><h3 id="CisEstablishedParameters.max_subevents" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_subevents</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Maximum number of subevents in each CIS event.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="CisEstablishedParameters.iso_interval">
<td><h3 id="CisEstablishedParameters.iso_interval" class="add-link hide-from-toc">4</h3></td>
            <td><code>iso_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time between two consecutive CIS anchor points, in the range [5ms, 4s]</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="CisEstablishedParameters.central_to_peripheral_params">
<td><h3 id="CisEstablishedParameters.central_to_peripheral_params" class="add-link hide-from-toc">5</h3></td>
            <td><code>central_to_peripheral_params</code></td>
            <td>
                <code><a class='link' href='#CisUnidirectionalParams'>CisUnidirectionalParams</a></code>
            </td>
            <td><p>Parameters for Central =&gt; Peripheral transmissions, if applicable.</p>
<p>This field is present if the stream includes isochronous data transmission from the
Central to the Peripheral.</p>
</td>
        </tr>
        <tr id="CisEstablishedParameters.peripheral_to_central_params">
<td><h3 id="CisEstablishedParameters.peripheral_to_central_params" class="add-link hide-from-toc">6</h3></td>
            <td><code>peripheral_to_central_params</code></td>
            <td>
                <code><a class='link' href='#CisUnidirectionalParams'>CisUnidirectionalParams</a></code>
            </td>
            <td><p>Parameters for Peripheral =&gt; Central transmissions, if applicable.</p>
<p>This field is present if the stream includes isochronous data transmission from the
Peripheral to the Central.</p>
</td>
        </tr>
</table>

### CisParameters  {#CisParameters data-text="CisParameters"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=168)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CisParameters.cis_id">
<td><h3 id="CisParameters.cis_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>cis_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>ID of the stream to establish (as previously passed to Connection/CreateCig()).
Required.</p>
</td>
        </tr>
        <tr id="CisParameters.id">
<td><h3 id="CisParameters.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Peripheral device providing other end of the isochronous data stream.
Required.</p>
</td>
        </tr>
</table>

### CisRequestedParameters [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CisRequestedParameters data-text="CisRequestedParameters"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=144)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CisRequestedParameters.cis_id">
<td><h3 id="CisRequestedParameters.cis_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>cis_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>ID selected to uniquely identify a stream within a CIG. All <code>cis_id</code>s
must be distinct within a single creation request.
Required.</p>
</td>
        </tr>
        <tr id="CisRequestedParameters.connection_stream">
<td><h3 id="CisRequestedParameters.connection_stream" class="add-link hide-from-toc">2</h3></td>
            <td><code>connection_stream</code></td>
            <td>
                <code>server_end:<a class='link' href='#IsochronousStream'>IsochronousStream</a></code>
            </td>
            <td><p>The channel that will be used for operations on the stream.
Required.</p>
</td>
        </tr>
        <tr id="CisRequestedParameters.max_sdu_size_outgoing">
<td><h3 id="CisRequestedParameters.max_sdu_size_outgoing" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_sdu_size_outgoing</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum SDU size (central =&gt; peripheral). This is a function of the
codec being used. Unidirectional streams should set the unused
direction to 0.
Optional. If not provided, a value of 0 will be used (unidirectional)</p>
</td>
        </tr>
        <tr id="CisRequestedParameters.max_sdu_size_incoming">
<td><h3 id="CisRequestedParameters.max_sdu_size_incoming" class="add-link hide-from-toc">4</h3></td>
            <td><code>max_sdu_size_incoming</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum SDU size (peripheral =&gt; central). This is a function of the
codec being used. Unidirectional streams should set the unused
direction to 0.
Optional. If not provided, a value of 0 will be used (unidirectional)</p>
</td>
        </tr>
</table>

### CisUnidirectionalParams  {#CisUnidirectionalParams data-text="CisUnidirectionalParams"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=21)*
<p>Parameters related to a single direction of transmission in an established CIS.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CisUnidirectionalParams.transport_latency">
<td><h3 id="CisUnidirectionalParams.transport_latency" class="add-link hide-from-toc">1</h3></td>
            <td><code>transport_latency</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Transport latency, in the range [234, 8388607] microseconds</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="CisUnidirectionalParams.burst_number">
<td><h3 id="CisUnidirectionalParams.burst_number" class="add-link hide-from-toc">2</h3></td>
            <td><code>burst_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Burst number for transmissions in this direction.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="CisUnidirectionalParams.flush_timeout">
<td><h3 id="CisUnidirectionalParams.flush_timeout" class="add-link hide-from-toc">3</h3></td>
            <td><code>flush_timeout</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Flush timeout for each payload, in multiples of the ISO interval.</p>
<p>This field is always present.</p>
</td>
        </tr>
</table>

### CodecDelayGetCodecLocalDelayRangeRequest  {#CodecDelayGetCodecLocalDelayRangeRequest data-text="CodecDelayGetCodecLocalDelayRangeRequest"}


*Defined in [fuchsia.bluetooth.le/codec_delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/codec_delay.fidl;l=21)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecDelayGetCodecLocalDelayRangeRequest.logical_transport_type">
<td><h3 id="CodecDelayGetCodecLocalDelayRangeRequest.logical_transport_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>logical_transport_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#LogicalTransportType'>LogicalTransportType</a></code>
            </td>
            <td><p>Logical transport type being used. Currenly only supports LE transport mechanisms
(CIS or BIS). Required.</p>
</td>
        </tr>
        <tr id="CodecDelayGetCodecLocalDelayRangeRequest.data_direction">
<td><h3 id="CodecDelayGetCodecLocalDelayRangeRequest.data_direction" class="add-link hide-from-toc">2</h3></td>
            <td><code>data_direction</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DataDirection'>DataDirection</a></code>
            </td>
            <td><p>Indicates direction of data flow. Required.</p>
</td>
        </tr>
        <tr id="CodecDelayGetCodecLocalDelayRangeRequest.codec_attributes">
<td><h3 id="CodecDelayGetCodecLocalDelayRangeRequest.codec_attributes" class="add-link hide-from-toc">3</h3></td>
            <td><code>codec_attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#CodecAttributes'>CodecAttributes</a></code>
            </td>
            <td><p>Codec being used over the air. Required.</p>
</td>
        </tr>
</table>

### CodecDelay_GetCodecLocalDelayRange_Response  {#CodecDelay_GetCodecLocalDelayRange_Response data-text="CodecDelay_GetCodecLocalDelayRange_Response"}


*Defined in [fuchsia.bluetooth.le/codec_delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/codec_delay.fidl;l=31)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecDelay_GetCodecLocalDelayRange_Response.min_controller_delay">
<td><h3 id="CodecDelay_GetCodecLocalDelayRange_Response.min_controller_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_controller_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Minimum controller delay for the specified configuration, in the range [0, 4] seconds.
Always provided on success.</p>
</td>
        </tr>
        <tr id="CodecDelay_GetCodecLocalDelayRange_Response.max_controller_delay">
<td><h3 id="CodecDelay_GetCodecLocalDelayRange_Response.max_controller_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_controller_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Maximum controller delay for the specified configuration, in the range [0, 4] seconds.
Always provided on success.</p>
</td>
        </tr>
</table>

### ConnectedIsochronousGroupEstablishStreamsRequest  {#ConnectedIsochronousGroupEstablishStreamsRequest data-text="ConnectedIsochronousGroupEstablishStreamsRequest"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=321)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectedIsochronousGroupEstablishStreamsRequest.cis_params">
<td><h3 id="ConnectedIsochronousGroupEstablishStreamsRequest.cis_params" class="add-link hide-from-toc">1</h3></td>
            <td><code>cis_params</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CisParameters'>CisParameters</a>&gt;:31</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### ConnectionAcceptCisRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionAcceptCisRequest data-text="ConnectionAcceptCisRequest"}


*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=162)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionAcceptCisRequest.cig_id">
<td><h3 id="ConnectionAcceptCisRequest.cig_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>cig_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Identifier of the CIG that contains the requested CIS. Required.</p>
</td>
        </tr>
        <tr id="ConnectionAcceptCisRequest.cis_id">
<td><h3 id="ConnectionAcceptCisRequest.cis_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>cis_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Identifier of the requested CIS. Required.</p>
</td>
        </tr>
        <tr id="ConnectionAcceptCisRequest.connection_stream">
<td><h3 id="ConnectionAcceptCisRequest.connection_stream" class="add-link hide-from-toc">3</h3></td>
            <td><code>connection_stream</code></td>
            <td>
                <code>server_end:<a class='link' href='#IsochronousStream'>IsochronousStream</a></code>
            </td>
            <td><p>When the stream is established, the server will invoke
IsochronousStream::OnCisEstablished() on this channel. Required.</p>
<p>If the client end of this channel is closed, requests of the corresponding CIG/CIS
combination will be rejected until/unless another call is made to AcceptCis() with
the same CIG/CIS parameters.</p>
</td>
        </tr>
</table>

### ConnectionAcceptPeriodicAdvertisingSyncTransferRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionAcceptPeriodicAdvertisingSyncTransferRequest data-text="ConnectionAcceptPeriodicAdvertisingSyncTransferRequest"}


*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=210)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionAcceptPeriodicAdvertisingSyncTransferRequest.sync">
<td><h3 id="ConnectionAcceptPeriodicAdvertisingSyncTransferRequest.sync" class="add-link hide-from-toc">1</h3></td>
            <td><code>sync</code></td>
            <td>
                <code>server_end:<a class='link' href='#PeriodicAdvertisingSync'>PeriodicAdvertisingSync</a></code>
            </td>
            <td><p>When the sync is established, the <code>PeriodicAdvertisingSync.OnEstablished</code> event will be
sent containing the service data received with the transfer. Closing the client end will
cancel the transfer.</p>
</td>
        </tr>
        <tr id="ConnectionAcceptPeriodicAdvertisingSyncTransferRequest.config">
<td><h3 id="ConnectionAcceptPeriodicAdvertisingSyncTransferRequest.config" class="add-link hide-from-toc">2</h3></td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncConfiguration'>PeriodicAdvertisingSyncConfiguration</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectionConnectL2capRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionConnectL2capRequest data-text="ConnectionConnectL2capRequest"}


*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=180)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionConnectL2capRequest.parameters">
<td><h3 id="ConnectionConnectL2capRequest.parameters" class="add-link hide-from-toc">1</h3></td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td><p>Parameters for the local side of the channel.</p>
</td>
        </tr>
        <tr id="ConnectionConnectL2capRequest.channel">
<td><h3 id="ConnectionConnectL2capRequest.channel" class="add-link hide-from-toc">2</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Channel'>Channel</a></code>
            </td>
            <td><p>The channel protocol to open.</p>
</td>
        </tr>
        <tr id="ConnectionConnectL2capRequest.psm">
<td><h3 id="ConnectionConnectL2capRequest.psm" class="add-link hide-from-toc">3</h3></td>
            <td><code>psm</code></td>
            <td>
                <code><a class='link' href='#Psm'>Psm</a></code>
            </td>
            <td><p>The PSM of the remote side to connect to.</p>
</td>
        </tr>
        <tr id="ConnectionConnectL2capRequest.ext_offload">
<td><h3 id="ConnectionConnectL2capRequest.ext_offload" class="add-link hide-from-toc">4</h3></td>
            <td><code>ext_offload</code></td>
            <td>
                <code>server_end:<a class='link' href='#ChannelOffloadExt'>ChannelOffloadExt</a></code>
            </td>
            <td><p>Channel offload extension. See <a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#ChannelOffloadExt'>ChannelOffloadExt</a>.
Only privileged clients are allowed to offload channels. This
protocol will be closed for other clients. The client must
additionally call <code>ChannelOffloadExt.StartOffload</code> to start offloading.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

### ConnectionOptions  {#ConnectionOptions data-text="ConnectionOptions"}


*Defined in [fuchsia.bluetooth.le/connection_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/connection_options.fidl;l=10)*
<p>Represents parameters that are set on a per-connection basis by FIDL protocols that create
Low Energy connections.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionOptions.bondable_mode">
<td><h3 id="ConnectionOptions.bondable_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>bondable_mode</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When true, the connection operates in bondable mode. This means pairing will form a bond,
or persist across disconnections, if the peer is also in bondable mode. When not present,
the connection defaults to bondable mode. When false, the connection operates in non-
bondable mode, which means the local device only allows pairing that does not form a bond.</p>
</td>
        </tr>
        <tr id="ConnectionOptions.service_filter">
<td><h3 id="ConnectionOptions.service_filter" class="add-link hide-from-toc">2</h3></td>
            <td><code>service_filter</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td><p>When present, service discovery performed following the connection is restricted to primary
services that match this field. Otherwise, by default all available services are discovered.</p>
</td>
        </tr>
</table>

### ConnectionTransferPeriodicAdvertisingSyncRequest  {#ConnectionTransferPeriodicAdvertisingSyncRequest data-text="ConnectionTransferPeriodicAdvertisingSyncRequest"}


*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=198)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionTransferPeriodicAdvertisingSyncRequest.sync_id">
<td><h3 id="ConnectionTransferPeriodicAdvertisingSyncRequest.sync_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>sync_id</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncId'>PeriodicAdvertisingSyncId</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ConnectionTransferPeriodicAdvertisingSyncRequest.service_data">
<td><h3 id="ConnectionTransferPeriodicAdvertisingSyncRequest.service_data" class="add-link hide-from-toc">2</h3></td>
            <td><code>service_data</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Application specific data to send with the sync.
Optional.
Default: 0</p>
</td>
        </tr>
</table>

### Extended  {#Extended data-text="Extended"}


*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=67)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Filter  {#Filter data-text="Filter"}


*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=26)*
<p>Filter parameters for use during a scan. A discovered peer only matches the
filter if it satisfies all of the present filter parameters.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Filter.service_uuid">
<td><h3 id="Filter.service_uuid" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td><p>Filter based on advertised service UUID.</p>
</td>
        </tr>
        <tr id="Filter.service_data_uuid">
<td><h3 id="Filter.service_data_uuid" class="add-link hide-from-toc">2</h3></td>
            <td><code>service_data_uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td><p>Filter based on service data containing the given UUID.</p>
</td>
        </tr>
        <tr id="Filter.manufacturer_id">
<td><h3 id="Filter.manufacturer_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>manufacturer_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Filter based on a manufacturer identifier present in the manufacturer
data. If this filter parameter is set, then the advertising payload must
contain manufacturer specific data with the provided company identifier
to satisfy this filter. Manufacturer identifiers can be found at
https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers/</p>
</td>
        </tr>
        <tr id="Filter.connectable">
<td><h3 id="Filter.connectable" class="add-link hide-from-toc">4</h3></td>
            <td><code>connectable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Filter based on whether or not a device is connectable. For example, a
client that is only interested in peripherals that it can connect to can
set this to true. Similarly a client can scan only for broadcasters by
setting this to false.</p>
</td>
        </tr>
        <tr id="Filter.name">
<td><h3 id="Filter.name" class="add-link hide-from-toc">5</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>Filter results based on a portion of the advertised device name.
Substring matches are allowed.</p>
</td>
        </tr>
        <tr id="Filter.max_path_loss">
<td><h3 id="Filter.max_path_loss" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_path_loss</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Filter results based on the path loss of the radio wave. A device that
matches this filter must satisfy the following:</p>
<ol>
<li>Radio transmission power level and received signal strength must be
available for the path loss calculation;</li>
<li>The calculated path loss value must be less than, or equal to,
<code>max_path_loss</code>.</li>
</ol>
<p>NOTE: This field is calculated using the RSSI and TX Power information
obtained from advertising and scan response data during a scan procedure.
It should NOT be confused with information for an active connection
obtained using the "Path Loss Reporting" feature.</p>
</td>
        </tr>
        <tr id="Filter.solicitation_uuid">
<td><h3 id="Filter.solicitation_uuid" class="add-link hide-from-toc">7</h3></td>
            <td><code>solicitation_uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td><p>Filter based on a service solicitation by service UUID.
Service solicitation is an invitation to a peer to connect if they
provide a service we want to use.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
</table>

### IsochronousStreamOnEstablishedRequest  {#IsochronousStreamOnEstablishedRequest data-text="IsochronousStreamOnEstablishedRequest"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=224)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStreamOnEstablishedRequest.result">
<td><h3 id="IsochronousStreamOnEstablishedRequest.result" class="add-link hide-from-toc">1</h3></td>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
            <td><p>A result of ZX_ERR_INTERNAL indicates that the controller received a request
but was unable to establish the stream.</p>
</td>
        </tr>
        <tr id="IsochronousStreamOnEstablishedRequest.established_params">
<td><h3 id="IsochronousStreamOnEstablishedRequest.established_params" class="add-link hide-from-toc">2</h3></td>
            <td><code>established_params</code></td>
            <td>
                <code><a class='link' href='#CisEstablishedParameters'>CisEstablishedParameters</a></code>
            </td>
            <td><p>This field is always present if a stream was successfully established.</p>
</td>
        </tr>
</table>

### IsochronousStreamSetupDataPathRequest  {#IsochronousStreamSetupDataPathRequest data-text="IsochronousStreamSetupDataPathRequest"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=245)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStreamSetupDataPathRequest.data_direction">
<td><h3 id="IsochronousStreamSetupDataPathRequest.data_direction" class="add-link hide-from-toc">1</h3></td>
            <td><code>data_direction</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DataDirection'>DataDirection</a></code>
            </td>
            <td><p>Directions in which data will flow.
Required.</p>
</td>
        </tr>
        <tr id="IsochronousStreamSetupDataPathRequest.codec_attributes">
<td><h3 id="IsochronousStreamSetupDataPathRequest.codec_attributes" class="add-link hide-from-toc">2</h3></td>
            <td><code>codec_attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#CodecAttributes'>CodecAttributes</a></code>
            </td>
            <td><p>Specifies the coding format used over the air.
Required.</p>
</td>
        </tr>
        <tr id="IsochronousStreamSetupDataPathRequest.controller_delay">
<td><h3 id="IsochronousStreamSetupDataPathRequest.controller_delay" class="add-link hide-from-toc">3</h3></td>
            <td><code>controller_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The delay provided must be within the controller's supported range and should not
exceed 4 seconds.
Required.</p>
</td>
        </tr>
</table>

### IsochronousStreamWriteRequest  {#IsochronousStreamWriteRequest data-text="IsochronousStreamWriteRequest"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=287)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStreamWriteRequest.data">
<td><h3 id="IsochronousStreamWriteRequest.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:4095</code>
            </td>
            <td><p>The data frame itself.</p>
</td>
        </tr>
</table>

### IsochronousStream_Read_Response  {#IsochronousStream_Read_Response data-text="IsochronousStream_Read_Response"}


*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=265)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStream_Read_Response.data">
<td><h3 id="IsochronousStream_Read_Response.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The data frame itself.
Required.</p>
</td>
        </tr>
        <tr id="IsochronousStream_Read_Response.sequence_number">
<td><h3 id="IsochronousStream_Read_Response.sequence_number" class="add-link hide-from-toc">2</h3></td>
            <td><code>sequence_number</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The sequence number associated with the frame.
Required.</p>
</td>
        </tr>
        <tr id="IsochronousStream_Read_Response.status_flag">
<td><h3 id="IsochronousStream_Read_Response.status_flag" class="add-link hide-from-toc">3</h3></td>
            <td><code>status_flag</code></td>
            <td>
                <code><a class='link' href='#IsoPacketStatusFlag'>IsoPacketStatusFlag</a></code>
            </td>
            <td><p>Status flags of packet, as reported by the controller.
Required.</p>
</td>
        </tr>
        <tr id="IsochronousStream_Read_Response.timestamp">
<td><h3 id="IsochronousStream_Read_Response.timestamp" class="add-link hide-from-toc">4</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Reception timestamp, as reported by the controller.
Optional.</p>
</td>
        </tr>
</table>

### Legacy  {#Legacy data-text="Legacy"}


*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=56)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Peer  {#Peer data-text="Peer"}


*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=60)*
<p>Represents a Bluetooth Low Energy peer that may act in the broadcaster, peripheral, or central
role. The peer's role depends on whether it is obtained from the Central or Peripheral protocol.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Peer.id">
<td><h3 id="Peer.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Uniquely identifies this peer on the current system.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="Peer.connectable">
<td><h3 id="Peer.connectable" class="add-link hide-from-toc">2</h3></td>
            <td><code>connectable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this peer is connectable. Non-connectable peers are typically in the LE
broadcaster role.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="Peer.rssi">
<td><h3 id="Peer.rssi" class="add-link hide-from-toc">3</h3></td>
            <td><code>rssi</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The last observed signal strength of this peer. This field is only present for a peer that
is broadcasting. The RSSI can be stale if the peer has not been advertising.</p>
<p>NOTE: This field should NOT be confused with the "connection RSSI" of a peer that is currently
connected to the system.</p>
</td>
        </tr>
        <tr id="Peer.advertising_data">
<td><h3 id="Peer.advertising_data" class="add-link hide-from-toc">4</h3></td>
            <td><code>advertising_data</code></td>
            <td>
                <code><a class='link' href='#AdvertisingData'>AdvertisingData</a></code>
            </td>
            <td><p><b>DEPRECATED </b>- Use &#x60;data&#x60; instead</p></td>
        </tr>
        <tr id="Peer.name">
<td><h3 id="Peer.name" class="add-link hide-from-toc">5</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>The name of this peer. The name is often obtained during a scan procedure and can get
updated during the name discovery procedure following a connection.</p>
<p>This field is present if the name is known.</p>
</td>
        </tr>
        <tr id="Peer.data">
<td><h3 id="Peer.data" class="add-link hide-from-toc">6</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#ScanData'>ScanData</a></code>
            </td>
            <td><p>Information from advertising and scan response data broadcast by this peer. When present,
this contains the advertising data last received from the peer.</p>
</td>
        </tr>
        <tr id="Peer.bonded">
<td><h3 id="Peer.bonded" class="add-link hide-from-toc">7</h3></td>
            <td><code>bonded</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this peer is bonded.</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="Peer.last_updated">
<td><h3 id="Peer.last_updated" class="add-link hide-from-toc">8</h3></td>
            <td><code>last_updated</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The value of the system monotonic clock, measured at the time this peer
was last updated (e.g. due to reception of an advertisement).</p>
<p>This field is always present.</p>
</td>
        </tr>
        <tr id="Peer.advertising_sid">
<td><h3 id="Peer.advertising_sid" class="add-link hide-from-toc">9</h3></td>
            <td><code>advertising_sid</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Value of the Advertising SID.</p>
<p>Range: 0x00 to 0x0F</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>
</td>
        </tr>
        <tr id="Peer.periodic_advertising_interval">
<td><h3 id="Peer.periodic_advertising_interval" class="add-link hide-from-toc">10</h3></td>
            <td><code>periodic_advertising_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Interval of the periodic advertising.
The presence of this field indicates that a periodic advertising train
is associated with this advertisement.</p>
<p>Range: 0x0006 to 0xFFFF
Time: N × 1.25 ms</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>
</td>
        </tr>
</table>

### PeriodicAdvertisingReport  {#PeriodicAdvertisingReport data-text="PeriodicAdvertisingReport"}


*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=19)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingReport.rssi">
<td><h3 id="PeriodicAdvertisingReport.rssi" class="add-link hide-from-toc">1</h3></td>
            <td><code>rssi</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The signal strength of the advertising report.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingReport.data">
<td><h3 id="PeriodicAdvertisingReport.data" class="add-link hide-from-toc">2</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#ScanData'>ScanData</a></code>
            </td>
            <td><p>The advertising data payload sent with this report.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingReport.event_counter">
<td><h3 id="PeriodicAdvertisingReport.event_counter" class="add-link hide-from-toc">3</h3></td>
            <td><code>event_counter</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The event counter of the event that the advertising packet was received
in. This can be used to reply to the report.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingReport.subevent">
<td><h3 id="PeriodicAdvertisingReport.subevent" class="add-link hide-from-toc">4</h3></td>
            <td><code>subevent</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The subevent number of the report. Only present if the packet was received in a subevent.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingReport.timestamp">
<td><h3 id="PeriodicAdvertisingReport.timestamp" class="add-link hide-from-toc">5</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The timestamp when the report was received by the host.</p>
</td>
        </tr>
</table>

### PeriodicAdvertisingSyncConfiguration  {#PeriodicAdvertisingSyncConfiguration data-text="PeriodicAdvertisingSyncConfiguration"}


*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=42)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSyncConfiguration.filter_duplicates">
<td><h3 id="PeriodicAdvertisingSyncConfiguration.filter_duplicates" class="add-link hide-from-toc">1</h3></td>
            <td><code>filter_duplicates</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Filter out duplicate advertising reports.
Optional.
Default: true</p>
</td>
        </tr>
</table>

### PeriodicAdvertisingSyncOnEstablishedRequest  {#PeriodicAdvertisingSyncOnEstablishedRequest data-text="PeriodicAdvertisingSyncOnEstablishedRequest"}


*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=67)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.id">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncId'>PeriodicAdvertisingSyncId</a></code>
            </td>
            <td><p>Used in Connection.TransferPeriodicAdvertisingSync.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.subevents_count">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.subevents_count" class="add-link hide-from-toc">2</h3></td>
            <td><code>subevents_count</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The number of subevents this periodic advertisement has.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.peer_id">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.peer_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.service_data">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.service_data" class="add-link hide-from-toc">4</h3></td>
            <td><code>service_data</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Present for Sync transfers only. Application specific data received
with the transfer.</p>
</td>
        </tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.advertising_sid">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.advertising_sid" class="add-link hide-from-toc">5</h3></td>
            <td><code>advertising_sid</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.phy">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.phy" class="add-link hide-from-toc">6</h3></td>
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='#PhysicalLayer'>PhysicalLayer</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSyncOnEstablishedRequest.periodic_advertising_interval">
<td><h3 id="PeriodicAdvertisingSyncOnEstablishedRequest.periodic_advertising_interval" class="add-link hide-from-toc">7</h3></td>
            <td><code>periodic_advertising_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Kept in interval units as profiles use this field unchanged.
Range: 0x0006 to 0xFFFF
Time: N × 1.25 ms</p>
</td>
        </tr>
</table>

### PeriodicAdvertisingSyncSyncToSubeventsRequest  {#PeriodicAdvertisingSyncSyncToSubeventsRequest data-text="PeriodicAdvertisingSyncSyncToSubeventsRequest"}


*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=98)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSyncSyncToSubeventsRequest.subevents">
<td><h3 id="PeriodicAdvertisingSyncSyncToSubeventsRequest.subevents" class="add-link hide-from-toc">1</h3></td>
            <td><code>subevents</code></td>
            <td>
                <code>vector&lt;uint8&gt;:128</code>
            </td>
            <td><p>A list of subevent numbers to sync to.</p>
</td>
        </tr>
</table>

### PeriodicAdvertisingSync_WatchAdvertisingReport_Response  {#PeriodicAdvertisingSync_WatchAdvertisingReport_Response data-text="PeriodicAdvertisingSync_WatchAdvertisingReport_Response"}


*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=92)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSync_WatchAdvertisingReport_Response.reports">
<td><h3 id="PeriodicAdvertisingSync_WatchAdvertisingReport_Response.reports" class="add-link hide-from-toc">1</h3></td>
            <td><code>reports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SyncReport'>SyncReport</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### ScanData  {#ScanData data-text="ScanData"}


*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=11)*
<p>Information obtained from advertising and scan response data broadcast by a peer.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScanData.tx_power">
<td><h3 id="ScanData.tx_power" class="add-link hide-from-toc">1</h3></td>
            <td><code>tx_power</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The radio transmit power level reported by an advertising and/or scannable peer.</p>
<p>NOTE: This field should NOT be confused with the "connection TX Power Level" of a peer that
is currently connected to the system obtained via the "Transmit Power reporting" feature.</p>
</td>
        </tr>
        <tr id="ScanData.appearance">
<td><h3 id="ScanData.appearance" class="add-link hide-from-toc">2</h3></td>
            <td><code>appearance</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Appearance'>Appearance</a></code>
            </td>
            <td><p>The appearance of the device.</p>
</td>
        </tr>
        <tr id="ScanData.service_uuids">
<td><h3 id="ScanData.service_uuids" class="add-link hide-from-toc">3</h3></td>
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;</code>
            </td>
            <td><p>Service UUIDs.</p>
</td>
        </tr>
        <tr id="ScanData.service_data">
<td><h3 id="ScanData.service_data" class="add-link hide-from-toc">4</h3></td>
            <td><code>service_data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceData'>ServiceData</a>&gt;</code>
            </td>
            <td><p>Service data entries.</p>
</td>
        </tr>
        <tr id="ScanData.manufacturer_data">
<td><h3 id="ScanData.manufacturer_data" class="add-link hide-from-toc">5</h3></td>
            <td><code>manufacturer_data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ManufacturerData'>ManufacturerData</a>&gt;</code>
            </td>
            <td><p>Manufacturer-specific data entries.</p>
</td>
        </tr>
        <tr id="ScanData.uris">
<td><h3 id="ScanData.uris" class="add-link hide-from-toc">6</h3></td>
            <td><code>uris</code></td>
            <td>
                <code>vector&lt;string:278&gt;</code>
            </td>
            <td><p>String representing a URI to be advertised, as defined in <a href="https://tools.ietf.org/html/std66">IETF STD 66</a>.
Each entry should be a UTF-8 string including the scheme. For more information, see
https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml for allowed schemes;
NOTE: Bluetooth advertising compresses schemas over the air to save space. See
https://www.bluetooth.com/specifications/assigned-numbers/uri-scheme-name-string-mapping.</p>
</td>
        </tr>
        <tr id="ScanData.timestamp">
<td><h3 id="ScanData.timestamp" class="add-link hide-from-toc">7</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The monotonic time when this scan data was received.</p>
</td>
        </tr>
        <tr id="ScanData.resolvable_set_identifier">
<td><h3 id="ScanData.resolvable_set_identifier" class="add-link hide-from-toc">8</h3></td>
            <td><code>resolvable_set_identifier</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;6&gt;</code>
            </td>
            <td><p>Identifies the peer as belonging to a Coordinated Set.
Resolution and generation of this parameter is defined in the
Coordinated Set Identification Service Specification.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="ScanData.broadcast_name">
<td><h3 id="ScanData.broadcast_name" class="add-link hide-from-toc">9</h3></td>
            <td><code>broadcast_name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>The broadcast name string can be used by a user interface on a scanning
device that displays information on the available broadcast sources.</p>
<p>Multiple devices with the same Broadcast Name may be transmitting the
same data, allowing devices to choose one.  At least 4 unicode characters
long and no more than 32 characters.</p>
<p>Defined in the Public Broadcast Profile specification.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

### ScanOptions  {#ScanOptions data-text="ScanOptions"}


*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=71)*
<p>Parameters used during a scan.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScanOptions.filters">
<td><h3 id="ScanOptions.filters" class="add-link hide-from-toc">1</h3></td>
            <td><code>filters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Filter'>Filter</a>&gt;</code>
            </td>
            <td><p>List of filters for use during a scan. A peripheral that satisfies any
of these filters will be reported. At least 1 filter must be specified.
While not recommended, clients that require that all peripherals be
reported can specify an empty filter.</p>
</td>
        </tr>
</table>


## **UNIONS**

### AdvertisingProcedure [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AdvertisingProcedure data-text="AdvertisingProcedure"}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=53)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AdvertisingProcedure.legacy">
<td><h3 id="AdvertisingProcedure.legacy" class="add-link hide-from-toc">1</h3></td>
            <td><code>legacy</code></td>
            <td>
                <code><a class='link' href='#Legacy'>Legacy</a></code>
            </td>
            <td><p>Advertise using legacy advertising packets. All devices should be able
to discover this type of packet.</p>
</td>
        </tr>
        <tr id="AdvertisingProcedure.extended">
<td><h3 id="AdvertisingProcedure.extended" class="add-link hide-from-toc">2</h3></td>
            <td><code>extended</code></td>
            <td>
                <code><a class='link' href='#Extended'>Extended</a></code>
            </td>
            <td><p>Advertise using extended advertising packets. Extended advertising
packets allow for a much larger amount of data to be advertised than
legacy advertising packets (31 bytes vs 251 bytes per PDU). Extended
advertising packets support up to 1,650 bytes in an advertisement chain,
but they are only discoverable by newer devices using Bluetooth 5.0+.</p>
<p>Extended advertising packets are not supported by all
products. PeripheralError::NOT_SUPPORTED will be returned if requested
and not supported.</p>
</td>
        </tr>
</table>

### Central_CreateConnectedIsochronousGroup_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Central_CreateConnectedIsochronousGroup_Result data-text="Central_CreateConnectedIsochronousGroup_Result"}
*Defined in [fuchsia.bluetooth.le/central.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/central.fidl;l=201)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Central_CreateConnectedIsochronousGroup_Result.response">
<td><h3 id="Central_CreateConnectedIsochronousGroup_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Central_CreateConnectedIsochronousGroup_Response'>Central_CreateConnectedIsochronousGroup_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Central_CreateConnectedIsochronousGroup_Result.err">
<td><h3 id="Central_CreateConnectedIsochronousGroup_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CreateCigError'>CreateCigError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ChannelListenerRegistry_ListenL2cap_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChannelListenerRegistry_ListenL2cap_Result data-text="ChannelListenerRegistry_ListenL2cap_Result"}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=96)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelListenerRegistry_ListenL2cap_Result.response">
<td><h3 id="ChannelListenerRegistry_ListenL2cap_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ChannelListenerRegistry_ListenL2cap_Response'>ChannelListenerRegistry_ListenL2cap_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ChannelListenerRegistry_ListenL2cap_Result.err">
<td><h3 id="ChannelListenerRegistry_ListenL2cap_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ChannelListener_Accept_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChannelListener_Accept_Result data-text="ChannelListener_Accept_Result"}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=58)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelListener_Accept_Result.response">
<td><h3 id="ChannelListener_Accept_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ChannelListener_Accept_Response'>ChannelListener_Accept_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ChannelListener_Accept_Result.framework_err">
<td><h3 id="ChannelListener_Accept_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ChannelListener_Connected_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChannelListener_Connected_Result data-text="ChannelListener_Connected_Result"}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelListener_Connected_Result.response">
<td><h3 id="ChannelListener_Connected_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ChannelListener_Connected_Response'>ChannelListener_Connected_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ChannelListener_Connected_Result.framework_err">
<td><h3 id="ChannelListener_Connected_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ChannelOffloadExt_StartOffload_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChannelOffloadExt_StartOffload_Result data-text="ChannelOffloadExt_StartOffload_Result"}
*Defined in [fuchsia.bluetooth.le/l2cap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=40)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelOffloadExt_StartOffload_Result.response">
<td><h3 id="ChannelOffloadExt_StartOffload_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ChannelOffloadExt_StartOffload_Response'>ChannelOffloadExt_StartOffload_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ChannelOffloadExt_StartOffload_Result.err">
<td><h3 id="ChannelOffloadExt_StartOffload_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ChannelOffloadExt_StartOffload_Result.framework_err">
<td><h3 id="ChannelOffloadExt_StartOffload_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CodecDelay_GetCodecLocalDelayRange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CodecDelay_GetCodecLocalDelayRange_Result data-text="CodecDelay_GetCodecLocalDelayRange_Result"}
*Defined in [fuchsia.bluetooth.le/codec_delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/codec_delay.fidl;l=31)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecDelay_GetCodecLocalDelayRange_Result.response">
<td><h3 id="CodecDelay_GetCodecLocalDelayRange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CodecDelay_GetCodecLocalDelayRange_Response'>CodecDelay_GetCodecLocalDelayRange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CodecDelay_GetCodecLocalDelayRange_Result.err">
<td><h3 id="CodecDelay_GetCodecLocalDelayRange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectedIsochronousGroup_EstablishStreams_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConnectedIsochronousGroup_EstablishStreams_Result data-text="ConnectedIsochronousGroup_EstablishStreams_Result"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=324)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectedIsochronousGroup_EstablishStreams_Result.response">
<td><h3 id="ConnectedIsochronousGroup_EstablishStreams_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConnectedIsochronousGroup_EstablishStreams_Response'>ConnectedIsochronousGroup_EstablishStreams_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectedIsochronousGroup_EstablishStreams_Result.err">
<td><h3 id="ConnectedIsochronousGroup_EstablishStreams_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EstablishStreamsError'>EstablishStreamsError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectedIsochronousGroup_EstablishStreams_Result.framework_err">
<td><h3 id="ConnectedIsochronousGroup_EstablishStreams_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Connection_AcceptPeriodicAdvertisingSyncTransfer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Connection_AcceptPeriodicAdvertisingSyncTransfer_Result data-text="Connection_AcceptPeriodicAdvertisingSyncTransfer_Result"}
*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=216)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Connection_AcceptPeriodicAdvertisingSyncTransfer_Result.response">
<td><h3 id="Connection_AcceptPeriodicAdvertisingSyncTransfer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Connection_AcceptPeriodicAdvertisingSyncTransfer_Response'>Connection_AcceptPeriodicAdvertisingSyncTransfer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Connection_AcceptPeriodicAdvertisingSyncTransfer_Result.err">
<td><h3 id="Connection_AcceptPeriodicAdvertisingSyncTransfer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncTransferError'>PeriodicAdvertisingSyncTransferError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Connection_TransferPeriodicAdvertisingSync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Connection_TransferPeriodicAdvertisingSync_Result data-text="Connection_TransferPeriodicAdvertisingSync_Result"}
*Defined in [fuchsia.bluetooth.le/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peer.fidl;l=205)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Connection_TransferPeriodicAdvertisingSync_Result.response">
<td><h3 id="Connection_TransferPeriodicAdvertisingSync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Connection_TransferPeriodicAdvertisingSync_Response'>Connection_TransferPeriodicAdvertisingSync_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Connection_TransferPeriodicAdvertisingSync_Result.err">
<td><h3 id="Connection_TransferPeriodicAdvertisingSync_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSyncTransferError'>PeriodicAdvertisingSyncTransferError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### IsochronousStream_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#IsochronousStream_Read_Result data-text="IsochronousStream_Read_Result"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=265)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStream_Read_Result.response">
<td><h3 id="IsochronousStream_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#IsochronousStream_Read_Response'>IsochronousStream_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="IsochronousStream_Read_Result.framework_err">
<td><h3 id="IsochronousStream_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### IsochronousStream_SetupDataPath_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#IsochronousStream_SetupDataPath_Result data-text="IsochronousStream_SetupDataPath_Result"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=258)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStream_SetupDataPath_Result.response">
<td><h3 id="IsochronousStream_SetupDataPath_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#IsochronousStream_SetupDataPath_Response'>IsochronousStream_SetupDataPath_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="IsochronousStream_SetupDataPath_Result.err">
<td><h3 id="IsochronousStream_SetupDataPath_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="IsochronousStream_SetupDataPath_Result.framework_err">
<td><h3 id="IsochronousStream_SetupDataPath_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### IsochronousStream_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#IsochronousStream_Write_Result data-text="IsochronousStream_Write_Result"}
*Defined in [fuchsia.bluetooth.le/iso.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=290)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousStream_Write_Result.response">
<td><h3 id="IsochronousStream_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#IsochronousStream_Write_Response'>IsochronousStream_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="IsochronousStream_Write_Result.err">
<td><h3 id="IsochronousStream_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="IsochronousStream_Write_Result.framework_err">
<td><h3 id="IsochronousStream_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PeriodicAdvertisingSync_SyncToSubevents_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeriodicAdvertisingSync_SyncToSubevents_Result data-text="PeriodicAdvertisingSync_SyncToSubevents_Result"}
*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSync_SyncToSubevents_Result.response">
<td><h3 id="PeriodicAdvertisingSync_SyncToSubevents_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSync_SyncToSubevents_Response'>PeriodicAdvertisingSync_SyncToSubevents_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSync_SyncToSubevents_Result.err">
<td><h3 id="PeriodicAdvertisingSync_SyncToSubevents_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSync_SyncToSubevents_Result.framework_err">
<td><h3 id="PeriodicAdvertisingSync_SyncToSubevents_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PeriodicAdvertisingSync_WatchAdvertisingReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeriodicAdvertisingSync_WatchAdvertisingReport_Result data-text="PeriodicAdvertisingSync_WatchAdvertisingReport_Result"}
*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=92)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeriodicAdvertisingSync_WatchAdvertisingReport_Result.response">
<td><h3 id="PeriodicAdvertisingSync_WatchAdvertisingReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingSync_WatchAdvertisingReport_Response'>PeriodicAdvertisingSync_WatchAdvertisingReport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeriodicAdvertisingSync_WatchAdvertisingReport_Result.framework_err">
<td><h3 id="PeriodicAdvertisingSync_WatchAdvertisingReport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Peripheral_Advertise_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peripheral_Advertise_Result data-text="Peripheral_Advertise_Result"}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peripheral_Advertise_Result.response">
<td><h3 id="Peripheral_Advertise_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peripheral_Advertise_Response'>Peripheral_Advertise_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peripheral_Advertise_Result.err">
<td><h3 id="Peripheral_Advertise_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeripheralError'>PeripheralError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Peripheral_StartAdvertising_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Peripheral_StartAdvertising_Result data-text="Peripheral_StartAdvertising_Result"}
*Defined in [fuchsia.bluetooth.le/peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/peripheral.fidl;l=222)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Peripheral_StartAdvertising_Result.response">
<td><h3 id="Peripheral_StartAdvertising_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Peripheral_StartAdvertising_Response'>Peripheral_StartAdvertising_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Peripheral_StartAdvertising_Result.err">
<td><h3 id="Peripheral_StartAdvertising_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeripheralError'>PeripheralError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SyncReport [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SyncReport data-text="SyncReport"}
*Defined in [fuchsia.bluetooth.le/periodic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=50)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SyncReport.periodic_advertising_report">
<td><h3 id="SyncReport.periodic_advertising_report" class="add-link hide-from-toc">1</h3></td>
            <td><code>periodic_advertising_report</code></td>
            <td>
                <code><a class='link' href='#PeriodicAdvertisingReport'>PeriodicAdvertisingReport</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SyncReport.broadcast_isochronous_group_info_report">
<td><h3 id="SyncReport.broadcast_isochronous_group_info_report" class="add-link hide-from-toc">2</h3></td>
            <td><code>broadcast_isochronous_group_info_report</code></td>
            <td>
                <code><a class='link' href='#BroadcastIsochronousGroupInfoReport'>BroadcastIsochronousGroupInfoReport</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BROADCAST_NAME_OCTETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=26">MAX_BROADCAST_NAME_OCTETS</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="MAX_ISO_PACKET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=12">MAX_ISO_PACKET_SIZE</a></td>
                <td>
                    <code>4095</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>An ISO data packet can be no larger than the maximum 12-bit unsigned integer.
See Core Spec v6.0, Vol 4, Part E, Section 5.4.5</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="MAX_MANUFACTURER_DATA_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=14">MAX_MANUFACTURER_DATA_LENGTH</a></td>
                <td>
                    <code>252</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SERVICE_DATA_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=10">MAX_SERVICE_DATA_LENGTH</a></td>
                <td>
                    <code>252</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_STREAMS_IN_GROUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/iso.fidl;l=17">MAX_STREAMS_IN_GROUP</a></td>
                <td>
                    <code>31</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum number of connected isochronous streams that can be added to
a connected isochronous group.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="MAX_SUBEVENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/periodic.fidl;l=10">MAX_SUBEVENTS</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
        <tr id="MAX_URI_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/advertising_data.fidl;l=21">MAX_URI_LENGTH</a></td>
                <td>
                    <code>278</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Psm">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.le/l2cap.fidl;l=76">Psm</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>An identifier for a service that accepts connection-oriented channel
connections. Referred to as a (simplified) protocol/service multiplexer
in the Bluetooth specification.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
</table>
