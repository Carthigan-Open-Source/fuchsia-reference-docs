[TOC]

# fuchsia.bluetooth.host


## **PROTOCOLS**

## Host {#Host}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#16)*

<p>Interface for interacting with a Bluetooth host device (bt-host)</p>

### RequestLowEnergyCentral {#RequestLowEnergyCentral}

<p>The following methods fulfill a given interface request. bt-host device
will start processing FIDL messages. If the request cannot be fulfilled,
the bt-host device will close its end of the given channel.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>central</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central'>Central</a>&gt;</code>
            </td>
        </tr></table>



### RequestLowEnergyPeripheral {#RequestLowEnergyPeripheral}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peripheral</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral'>Peripheral</a>&gt;</code>
            </td>
        </tr></table>



### RequestGattServer {#RequestGattServer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.gatt/'>fuchsia.bluetooth.gatt</a>/<a class='link' href='../fuchsia.bluetooth.gatt/#Server'>Server</a>&gt;</code>
            </td>
        </tr></table>



### RequestProfile {#RequestProfile}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>profile</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#Profile'>Profile</a>&gt;</code>
            </td>
        </tr></table>



### Close {#Close}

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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### WatchState {#WatchState}

<p>Returns information about the Bluetooth host subsystem and controller managed by this Host
instance. If there has been no change to the state since the last call to this method, the
response will be deferred until there is a change.</p>
<p>The returned <code>info</code> structure will be populated with the current state of the bt-host
device. However the <code>active</code> parameter will never be populated. This field is managed
by a higher layer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#HostInfo'>HostInfo</a></code>
            </td>
        </tr></table>

### SetLocalData {#SetLocalData}

<p>Assigns local data to this host.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>host_data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#HostData'>HostData</a></code>
            </td>
        </tr></table>



### WatchPeers {#WatchPeers}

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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### SetLocalName {#SetLocalName}

<p>Sets the local name for this host device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>local_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### SetDeviceClass {#SetDeviceClass}

<p>Sets the device class for this host device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceClass'>DeviceClass</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### StartDiscovery {#StartDiscovery}

<p>Initiates a general discovery procedure for BR/EDR and LE devices. On success, discovered
peers can be monitored using the <a class='link' href='#Host.WatchPeers'>Host.WatchPeers</a> method.</p>
<p>On the LE transport, only general-discoverable and connectable peripherals will be reported.</p>
<p>Discovery will continue until it is terminated via StopDiscovery() or if the Host protocol
channel gets closed. If the device does not support BR/EDR, only LE discovery will be
performed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### StopDiscovery {#StopDiscovery}

<p>Terminates discovery if one was started via StartDiscovery().</p>
<p>NOTE: If another client is performing discovery (e.g. via its own le.Central interface handle),
then the system will continue performing device discovery even if this method results in
success.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### SetConnectable {#SetConnectable}

<p>Sets whether this host should be connectable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### SetDiscoverable {#SetDiscoverable}

<p>Sets whether this host should be discoverable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### Connect {#Connect}

<p>Establish a BR/EDR and/or LE connection to the remote device with identifier <code>device_id</code>:</p>
<ul>
<li>
<p>If the device is known to support the BR/EDR transport then a logical link over that
transport will be established to the device. If the connection attempt is successful,
local services registered using &quot;RequestProfile()&quot; will be available to the peer.
Traditional services discovered on the peer will be notified to local services
asynchronously.</p>
</li>
<li>
<p>If the device is known to support the LE transport then a logical link over that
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### Disconnect {#Disconnect}

<p>Terminate all connections (BR/EDR or LE) to the remote peer with identifier <code>peer_id</code>.</p>
<ul>
<li>request <code>peer_id</code> The identifier of the peer to disconnect.</li>
</ul>
<ul>
<li>response <code>status</code> Contains an error if either LE or BR/EDR transport fails to disconnect. Contains
success when both transports are successfully disconnected or if the peer is already
disconnected.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### Pair {#Pair}

<p>Initiates pairing to the peer with the supplied <code>id</code> and <code>options</code>. Returns an error
variant of fuchsia.bluetooth.Status if no connected peer with <code>id</code> is found or the pairing
procedure fails. If already paired, this will do nothing unless the pairing is over LE and
the PairingOptions.le_security_level is more secure than the current security level.</p>
<p>NOTE: This is intended to satisfy test scenarios that require pairing procedures to be
initiated without relying on service access. In normal operation, Bluetooth security is
enforced during service access.</p>

#### Request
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
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#PairingOptions'>PairingOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### Forget {#Forget}

<p>Deletes a peer from the Bluetooth host. If the peer is connected, it will be disconnected.
<code>device_id</code> will no longer refer to any peer, even if a device with the same address is
discovered again.</p>
<p>Returns success after no peer exists that's identified by <code>device_id</code> (even if it didn't
exist before Forget), failure if the peer specified by <code>device_id</code> could not be
disconnected or deleted and still exists.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### EnableBackgroundScan {#EnableBackgroundScan}

<p>Enable or disable a passive LE background scan. When enabled, the bt-host
device will continuously perform a passive LE scan in the background when
no device discovery sessions are active and accept connection requests from
bonded peripherals.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### EnablePrivacy {#EnablePrivacy}

<p>Enable or disable the LE privacy feature. When enabled, the bt-host device will use a private
device address in all LE procedures. When disabled, the public identity address will be used
instead (which is the default).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetPairingDelegate {#SetPairingDelegate}

<p>Assigns the pairing delegate that will respond to authentication challenges using the given
I/O capabilities. Setting a pairing delegate cancels any on-going pairing procedure started
using a previous delegate. Pairing requests will be rejected if no PairingDelegate has been
assigned.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#InputCapabilityType'>InputCapabilityType</a></code>
            </td>
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#OutputCapabilityType'>OutputCapabilityType</a></code>
            </td>
        </tr><tr>
            <td><code>delegate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#PairingDelegate'>PairingDelegate</a>?</code>
            </td>
        </tr></table>



### AddBondedDevices {#AddBondedDevices}

<p>Adds existing bonded devices to the host. The host will be configured to automatically connect
to these devices when they are in range and connectable. Future connections will be encrypted
using the provided bonding data.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bonds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#BondingData'>BondingData</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>

### OnNewBondingData {#OnNewBondingData}

<p>Notifies when bonding data for a device has been updated.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#BondingData'>BondingData</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#20)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>central</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Central'>Central</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#21)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>peripheral</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.le/'>fuchsia.bluetooth.le</a>/<a class='link' href='../fuchsia.bluetooth.le/#Peripheral'>Peripheral</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#22)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>server</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.gatt/'>fuchsia.bluetooth.gatt</a>/<a class='link' href='../fuchsia.bluetooth.gatt/#Server'>Server</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#23)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>profile</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#Profile'>Profile</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix6 {#SomeLongAnonymousPrefix6}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#47)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#HostInfo'>HostInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix7 {#SomeLongAnonymousPrefix7}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#50)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>host_data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#HostData'>HostData</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix9 {#SomeLongAnonymousPrefix9}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#65)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.sys/'>fuchsia.bluetooth.sys</a>/<a class='link' href='../fuchsia.bluetooth.sys/#Peer'>Peer</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix10 {#SomeLongAnonymousPrefix10}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#68)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>local_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix11 {#SomeLongAnonymousPrefix11}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#68)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix12 {#SomeLongAnonymousPrefix12}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#71)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceClass'>DeviceClass</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix13 {#SomeLongAnonymousPrefix13}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#71)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix15 {#SomeLongAnonymousPrefix15}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#81)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix17 {#SomeLongAnonymousPrefix17}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#88)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix18 {#SomeLongAnonymousPrefix18}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#91)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix19 {#SomeLongAnonymousPrefix19}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#91)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix20 {#SomeLongAnonymousPrefix20}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#94)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix21 {#SomeLongAnonymousPrefix21}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#94)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix22 {#SomeLongAnonymousPrefix22}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#114)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix23 {#SomeLongAnonymousPrefix23}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#114)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix24 {#SomeLongAnonymousPrefix24}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#122)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>peer_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix25 {#SomeLongAnonymousPrefix25}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#122)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix26 {#SomeLongAnonymousPrefix26}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#132)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#PairingOptions'>PairingOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix27 {#SomeLongAnonymousPrefix27}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#132)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix28 {#SomeLongAnonymousPrefix28}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#141)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix29 {#SomeLongAnonymousPrefix29}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#141)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix30 {#SomeLongAnonymousPrefix30}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#147)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix31 {#SomeLongAnonymousPrefix31}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#152)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix32 {#SomeLongAnonymousPrefix32}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#158)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#InputCapabilityType'>InputCapabilityType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#OutputCapabilityType'>OutputCapabilityType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>delegate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#PairingDelegate'>PairingDelegate</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix33 {#SomeLongAnonymousPrefix33}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#166)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>bonds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#BondingData'>BondingData</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix34 {#SomeLongAnonymousPrefix34}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#166)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix35 {#SomeLongAnonymousPrefix35}
*Defined in [fuchsia.bluetooth.host/host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/connectivity/bluetooth/fidl/host.fidl#171)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.control/'>fuchsia.bluetooth.control</a>/<a class='link' href='../fuchsia.bluetooth.control/#BondingData'>BondingData</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>















