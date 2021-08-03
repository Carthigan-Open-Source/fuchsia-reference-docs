<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.host



## **PROTOCOLS**

## Host {#Host}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=14)*

<p>Interface for interacting with a Bluetooth host device (bt-host)</p>


### Close {#Host.Close}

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


#### Request {#Host.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Connect {#Host.Connect}

<p>Establish a BR/EDR and/or LE connection to the peer with identifier <code>id</code>:</p>
<ul>
<li>
<p>If the peer is known to support the BR/EDR transport then a logical link over that
transport will be established to the device. If the connection attempt is successful,
local services registered using &quot;RequestProfile()&quot; will be available to the peer.
Traditional services discovered on the peer will be notified to local services
asynchronously.</p>
</li>
<li>
<p>If the peer is known to support the LE transport then a logical link over that
transport will be established to the device. If the connection attempt is successful,
GATT services in the local database (populated via RequestGattServer()) will become
available to the peer. Similarly, remote GATT services that are discovered on the
peer will become available to holders of a gatt.Client capability and to device drivers
that can bind to the bt-gatt-svc class of devices.</p>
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
        </tr></table>


#### Response {#Host.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_Connect_Result'>Host_Connect_Result</a></code>
            </td>
        </tr></table>

### Disconnect {#Host.Disconnect}

<p>Terminate all connections (BR/EDR or LE) to the remote peer with identifier <code>id</code>.</p>
<ul>
<li>request <code>id</code> The identifier of the peer to disconnect.</li>
</ul>
<ul>
<li>response <code>status</code> Contains an error if either LE or BR/EDR transport fails to disconnect. Contains
success when both transports are successfully disconnected or if the peer is already
disconnected.</li>
</ul>


#### Request {#Host.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>


#### Response {#Host.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_Disconnect_Result'>Host_Disconnect_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>



### EnablePrivacy {#Host.EnablePrivacy}

<p>Enable or disable the LE privacy feature. When enabled, the bt-host device will use a private
device address in all LE procedures. When disabled, the public identity address will be used
instead (which is the default).</p>


#### Request {#Host.EnablePrivacy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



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
        </tr></table>


#### Response {#Host.Forget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_Forget_Result'>Host_Forget_Result</a></code>
            </td>
        </tr></table>

### OnNewBondingData {#Host.OnNewBondingData}

<p>Notifies when bonding data for a peer has been updated.</p>




#### Response {#Host.OnNewBondingData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BondingData'>BondingData</a></code>
            </td>
        </tr></table>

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
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#PairingOptions'>PairingOptions</a></code>
            </td>
        </tr></table>


#### Response {#Host.Pair_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_Pair_Result'>Host_Pair_Result</a></code>
            </td>
        </tr></table>

### RequestGattServer {#Host.RequestGattServer}



#### Request {#Host.RequestGattServer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.gatt/'>fuchsia.bluetooth.gatt</a>/<a class='link' href='../fuchsia.bluetooth.gatt/#Server'>Server</a>&gt;</code>
            </td>
        </tr></table>



### RequestLowEnergyCentral {#Host.RequestLowEnergyCentral}

<p>The following methods fulfill a given interface request. bt-host device
will start processing FIDL messages. If the request cannot be fulfilled,
the bt-host device will close its end of the given channel.</p>


#### Request {#Host.RequestLowEnergyCentral_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>central</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central'>Central</a>&gt;</code>
            </td>
        </tr></table>



### RequestLowEnergyPeripheral {#Host.RequestLowEnergyPeripheral}



#### Request {#Host.RequestLowEnergyPeripheral_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peripheral</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral'>Peripheral</a>&gt;</code>
            </td>
        </tr></table>



### RequestProfile {#Host.RequestProfile}



#### Request {#Host.RequestProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>profile</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#Profile'>Profile</a>&gt;</code>
            </td>
        </tr></table>



### RestoreBonds {#Host.RestoreBonds}

<p>Restores existing bonded devices to the host. An authenticated session will be established
for future connections using the provided bonding data.</p>
<p>If bonding data for the LE transport is available, then the host will automatically
establish a connection when the peer is in range and connectable.</p>
<p>If any of the entries in <code>bonds</code> could not be restored, then they will be returned in
<code>errors</code>. This can happen for entries that are malformed and for peers that are already
known to the bt-host. An empty <code>errors</code> list indicates that all bonds were successfully
restored.</p>


#### Request {#Host.RestoreBonds_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bonds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BondingData'>BondingData</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Host.RestoreBonds_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>errors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#BondingData'>BondingData</a>&gt;</code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Host.SetConnectable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_SetConnectable_Result'>Host_SetConnectable_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Host.SetDeviceClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_SetDeviceClass_Result'>Host_SetDeviceClass_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Host.SetDiscoverable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_SetDiscoverable_Result'>Host_SetDiscoverable_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>



### SetLocalData {#Host.SetLocalData}

<p>Assigns local data to this host.</p>


#### Request {#Host.SetLocalData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>host_data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#HostData'>HostData</a></code>
            </td>
        </tr></table>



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
        </tr></table>


#### Response {#Host.SetLocalName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_SetLocalName_Result'>Host_SetLocalName_Result</a></code>
            </td>
        </tr></table>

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
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#OutputCapability'>OutputCapability</a></code>
            </td>
        </tr><tr>
            <td><code>delegate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#PairingDelegate'>PairingDelegate</a></code>
            </td>
        </tr></table>



### StartDiscovery {#Host.StartDiscovery}

<p>Initiates a general discovery procedure for BR/EDR and LE devices. On success, discovered
peers can be monitored using the <a class='link' href='#Host.WatchPeers'>Host.WatchPeers</a> method.</p>
<p>On the LE transport, only general-discoverable and connectable peripherals will be reported.</p>
<p>Discovery will continue until it is terminated via StopDiscovery() or if the Host protocol
channel gets closed. If the device does not support BR/EDR, only LE discovery will be
performed.</p>


#### Request {#Host.StartDiscovery_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Host.StartDiscovery_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Host_StartDiscovery_Result'>Host_StartDiscovery_Result</a></code>
            </td>
        </tr></table>

### StopDiscovery {#Host.StopDiscovery}

<p>Terminates discovery if one was started via StartDiscovery().</p>
<p>NOTE: If another client is performing discovery (e.g. via its own le.Central interface handle),
then the system will continue performing device discovery even if this method results in
success.</p>


#### Request {#Host.StopDiscovery_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### WatchPeers {#Host.WatchPeers}

<p>Monitors updates for connectable peers known to the system. Replies only when
peers have been added, modified, or removed since the most recent call to WatchPeers().</p>
<p>Peers are added and updated as new information is obtained during discovery, connection
establishment, and bonding procedures.</p>
<p>Peers are removed either:
a. explicitly via <a class='link' href='../fuchsia.bluetooth.host.Host/'>fuchsia.bluetooth.host.Host</a>/<a class='link' href='../fuchsia.bluetooth.host.Host/#Forget'>Forget</a>, or
b. no transmission has been received from the peer for an internally determined duration
of time and the peer is neither connected nor bonded.</p>
<ul>
<li>response <code>updated</code> Peers that were added or updated since the last call to WatchPeers().</li>
<li>response <code>removed</code> Ids of peers that were removed since the last call to WatchPeers().</li>
</ul>


#### Request {#Host.WatchPeers_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Host.WatchPeers_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Peer'>Peer</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;</code>
            </td>
        </tr></table>

### WatchState {#Host.WatchState}

<p>Returns information about the Bluetooth host subsystem and controller managed by this Host
instance. If there has been no change to the state since the last call to this method, the
response will be deferred until there is a change.</p>
<p>The returned <code>info</code> structure will be populated with the current state of the bt-host
device. However the <code>active</code> parameter will never be populated. This field is managed
by a higher layer.</p>


#### Request {#Host.WatchState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Host.WatchState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#HostInfo'>HostInfo</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Host_Connect_Response  {#Host_Connect_Response data-text="Host_Connect_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=137)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_Disconnect_Response  {#Host_Disconnect_Response data-text="Host_Disconnect_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=147)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_Forget_Response  {#Host_Forget_Response data-text="Host_Forget_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=173)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_Pair_Response  {#Host_Pair_Response data-text="Host_Pair_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=162)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_SetConnectable_Response  {#Host_SetConnectable_Response data-text="Host_SetConnectable_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=110)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_SetDeviceClass_Response  {#Host_SetDeviceClass_Response data-text="Host_SetDeviceClass_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=88)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_SetDiscoverable_Response  {#Host_SetDiscoverable_Response data-text="Host_SetDiscoverable_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=115)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_SetLocalName_Response  {#Host_SetLocalName_Response data-text="Host_SetLocalName_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=83)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Host_StartDiscovery_Response  {#Host_StartDiscovery_Response data-text="Host_StartDiscovery_Response"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=98)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Host_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_Connect_Result data-text="Host_Connect_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=137)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_Connect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Connect_Response'>Host_Connect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_Connect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_Disconnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_Disconnect_Result data-text="Host_Disconnect_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=147)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_Disconnect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Disconnect_Response'>Host_Disconnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_Disconnect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_Forget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_Forget_Result data-text="Host_Forget_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=173)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_Forget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Forget_Response'>Host_Forget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_Forget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_Pair_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_Pair_Result data-text="Host_Pair_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=162)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_Pair_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_Pair_Response'>Host_Pair_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_Pair_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_SetConnectable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_SetConnectable_Result data-text="Host_SetConnectable_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=110)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_SetConnectable_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetConnectable_Response'>Host_SetConnectable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_SetConnectable_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_SetDeviceClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_SetDeviceClass_Result data-text="Host_SetDeviceClass_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=88)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_SetDeviceClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetDeviceClass_Response'>Host_SetDeviceClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_SetDeviceClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_SetDiscoverable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_SetDiscoverable_Result data-text="Host_SetDiscoverable_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=115)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_SetDiscoverable_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetDiscoverable_Response'>Host_SetDiscoverable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_SetDiscoverable_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_SetLocalName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_SetLocalName_Result data-text="Host_SetLocalName_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_SetLocalName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_SetLocalName_Response'>Host_SetLocalName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_SetLocalName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Host_StartDiscovery_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Host_StartDiscovery_Result data-text="Host_StartDiscovery_Result"}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/host.fidl;l=98)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Host_StartDiscovery_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Host_StartDiscovery_Response'>Host_StartDiscovery_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Host_StartDiscovery_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







