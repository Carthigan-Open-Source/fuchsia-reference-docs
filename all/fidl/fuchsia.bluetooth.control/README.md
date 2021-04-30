[TOC]

# fuchsia.bluetooth.control


## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.bluetooth.control/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/control.fidl;l=56)*

<p>Primary Bluetooth control service to access bluetooth</p>

### Connect {#fuchsia.bluetooth.control/Control.Connect}

<p>Attempt to connect to the remote <code>device_id</code>.</p>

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

### Disconnect {#fuchsia.bluetooth.control/Control.Disconnect}

<p>Disconnect a previously-connected device.
Note: This does not remove a device bond, see Control::Forget.</p>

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

### Forget {#fuchsia.bluetooth.control/Control.Forget}

<p>Forget <code>device_id</code> completely, removing all bonding information.
This will disconnect a device if it is connected.</p>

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

### GetActiveAdapterInfo {#fuchsia.bluetooth.control/Control.GetActiveAdapterInfo}

<p>Returns information on the current active adapter, if it exists.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>adapter</code></td>
            <td>
                <code><a class='link' href='#AdapterInfo'>AdapterInfo</a>?</code>
            </td>
        </tr></table>

### GetAdapters {#fuchsia.bluetooth.control/Control.GetAdapters}

<p>Returns information about all local adapters that are known to the system.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>adapters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AdapterInfo'>AdapterInfo</a>&gt;?</code>
            </td>
        </tr></table>

### GetKnownRemoteDevices {#fuchsia.bluetooth.control/Control.GetKnownRemoteDevices}

<p>Retrieve the set of known remote devices.
Note: These devices are not guaranteed to still be reachable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RemoteDevice'>RemoteDevice</a>&gt;</code>
            </td>
        </tr></table>

### IsBluetoothAvailable {#fuchsia.bluetooth.control/Control.IsBluetoothAvailable}

<p>Returns whether or not Bluetooth is currently available on the system.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>available</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### OnActiveAdapterChanged {#fuchsia.bluetooth.control/Control.OnActiveAdapterChanged}

<p>Sent when the active adapter has been updated. If <code>active_adapter</code> is
null, then no adapter is currently active.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>adapter</code></td>
            <td>
                <code><a class='link' href='#AdapterInfo'>AdapterInfo</a>?</code>
            </td>
        </tr></table>

### OnAdapterRemoved {#fuchsia.bluetooth.control/Control.OnAdapterRemoved}

<p>Sent when an adapter with the given <code>identifier</code> has been removed from
the system.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>identifier</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OnAdapterUpdated {#fuchsia.bluetooth.control/Control.OnAdapterUpdated}

<p>Sent when an adapter has been updated.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>adapter</code></td>
            <td>
                <code><a class='link' href='#AdapterInfo'>AdapterInfo</a></code>
            </td>
        </tr></table>

### OnDeviceRemoved {#fuchsia.bluetooth.control/Control.OnDeviceRemoved}

<p>Sent when a peer is removed.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>identifier</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OnDeviceUpdated {#fuchsia.bluetooth.control/Control.OnDeviceUpdated}

<p>Sent when a peer is updated.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#RemoteDevice'>RemoteDevice</a></code>
            </td>
        </tr></table>

### Pair {#fuchsia.bluetooth.control/Control.Pair}

<p>Initiate a pairing to the remote <code>id</code> with the given <code>options</code>. Returns an error
variant of fuchsia.bluetooth.Status if no connected peer with <code>id</code> is found or the pairing
procedure fails. If already paired, this will do nothing unless the pairing is over LE and
the PairingOptions.le_security_level is more secure than the current security level.</p>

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
                <code><a class='link' href='#PairingOptions'>PairingOptions</a></code>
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

### RequestDiscovery {#fuchsia.bluetooth.control/Control.RequestDiscovery}

<p>If <code>discovery</code> is true, active discovery is requested.
When requesting discovery, general discovery for BR/EDR and LE will be
active and newly discovered devices will be reported via
RemoteDeviceDelegate.OnDeviceUpdate().</p>
<p>Discovery may be active when not reqested.
If an error occurs when starting discovery, it is reflected in <code>status</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>discovery</code></td>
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

### SetActiveAdapter {#fuchsia.bluetooth.control/Control.SetActiveAdapter}

<p>Sets the local adapter with the given <code>identifier</code> to act as the backing
adapter for all Bluetooth interfaces.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>identifier</code></td>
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

### SetDeviceClass {#fuchsia.bluetooth.control/Control.SetDeviceClass}

<p>Set the Device Class for the active Bluetooth adapter.
Values are defined in https://www.bluetooth.com/specifications/assigned-numbers/baseband</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='#DeviceClass'>DeviceClass</a></code>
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

### SetDiscoverable {#fuchsia.bluetooth.control/Control.SetDiscoverable}

<p>Set the discoverability of this device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>discoverable</code></td>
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

### SetIOCapabilities {#fuchsia.bluetooth.control/Control.SetIOCapabilities}

<p>Set local IO Capabilities to use during pairing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#InputCapabilityType'>InputCapabilityType</a></code>
            </td>
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='#OutputCapabilityType'>OutputCapabilityType</a></code>
            </td>
        </tr></table>



### SetName {#fuchsia.bluetooth.control/Control.SetName}

<p>Sets the public Bluetooth name for this device, or resets to the default
name if <code>name</code> is not present.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string?</code>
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

### SetPairingDelegate {#fuchsia.bluetooth.control/Control.SetPairingDelegate}

<p>Registers a delegate to handle pairing requests.
Indicate the capability type of the PairingDelegate using <code>in</code> and <code>out</code>.
If your input/output capability is variable, call this function when it
changes to update.
Setting a pairing delegate closes the previously assigned pairing Delegate.</p>
<p>To disable pairing, set <code>delegate</code> to null.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>delegate</code></td>
            <td>
                <code><a class='link' href='#PairingDelegate'>PairingDelegate</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## PairingDelegate {#PairingDelegate}
*Defined in [fuchsia.bluetooth.control/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_delegate.fidl;l=55)*


### OnLocalKeypress {#fuchsia.bluetooth.control/PairingDelegate.OnLocalKeypress}

<p>The delegate can send this event to notify the peer of local keypresses
during pairing using PairingMethod.PASSKEY_ENTRY.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>keypress</code></td>
            <td>
                <code><a class='link' href='#PairingKeypressType'>PairingKeypressType</a></code>
            </td>
        </tr></table>

### OnPairingComplete {#fuchsia.bluetooth.control/PairingDelegate.OnPairingComplete}

<p>Called if the pairing procedure for the device with the given ID is completed.
This can be due to successful completion or an error (e.g. due to cancellation
by the peer, a timeout, or disconnection) which is indicated by <code>status</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Status'>Status</a></code>
            </td>
        </tr></table>



### OnPairingRequest {#fuchsia.bluetooth.control/PairingDelegate.OnPairingRequest}

<p>Called for most pairing requests. The delegate must respond with &quot;true&quot; or &quot;false&quot; to
either accept or reject the pairing request. If the pairing method requires a passkey
this is returned as well.</p>
<p>Any response from this method will be ignored if the OnPairingComplete
event has already been sent for <code>device</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#RemoteDevice'>RemoteDevice</a></code>
            </td>
        </tr><tr>
            <td><code>method</code></td>
            <td>
                <code><a class='link' href='#PairingMethod'>PairingMethod</a></code>
            </td>
        </tr><tr>
            <td><code>displayed_passkey</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>accept</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>entered_passkey</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### OnRemoteKeypress {#fuchsia.bluetooth.control/PairingDelegate.OnRemoteKeypress}

<p>Called to notify keypresses from the peer device during pairing using
PairingMethod.PASSKEY_DISPLAY.</p>
<p>This event is used to provide key press events to the delegate for a responsive user
experience as the user types the passkey on the peer device. This event will be called
once for each key-press.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>keypress</code></td>
            <td>
                <code><a class='link' href='#PairingKeypressType'>PairingKeypressType</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### AdapterInfo {#AdapterInfo}
*Defined in [fuchsia.bluetooth.control/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/control.fidl;l=11)*

<p>Bluetooth controller and its associated host-subsystem state that is present
on the current platform.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AdapterInfo.identifier">
            <td><code>identifier</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>UUID that uniquely identifies this adapter on the current system.</p>
</td>
            <td>No default</td>
        </tr><tr id="AdapterInfo.technology">
            <td><code>technology</code></td>
            <td>
                <code><a class='link' href='#TechnologyType'>TechnologyType</a></code>
            </td>
            <td><p>The Bluetooth technologies that are supported by this adapter.</p>
</td>
            <td>No default</td>
        </tr><tr id="AdapterInfo.address">
            <td><code>address</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Public Bluetooth device address which can be displayed to the user.</p>
</td>
            <td>No default</td>
        </tr><tr id="AdapterInfo.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#AdapterState'>AdapterState</a>?</code>
            </td>
            <td><p>The current adapter state. This field is only present when an AdapterInfo
is obtained via the Control and ControlDelegate interfaces. If present,
all optional members of <code>state</code> will also be present.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### AdapterState {#AdapterState}
*Defined in [fuchsia.bluetooth.control/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/control.fidl;l=29)*

<p>Contains static global information about a local Bluetooth adapter,
including its current state.  Each adapter instance represents a physical</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AdapterState.local_name">
            <td><code>local_name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AdapterState.discoverable">
            <td><code>discoverable</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Bool'>Bool</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AdapterState.discovering">
            <td><code>discovering</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Bool'>Bool</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AdapterState.local_service_uuids">
            <td><code>local_service_uuids</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BREDRData {#BREDRData}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BREDRData.address">
            <td><code>address</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BREDRData.piconet_leader">
            <td><code>piconet_leader</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BREDRData.services">
            <td><code>services</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BREDRData.link_key">
            <td><code>link_key</code></td>
            <td>
                <code><a class='link' href='#LTK'>LTK</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BondingData {#BondingData}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=89)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BondingData.identifier">
            <td><code>identifier</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BondingData.local_address">
            <td><code>local_address</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BondingData.name">
            <td><code>name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BondingData.le">
            <td><code>le</code></td>
            <td>
                <code><a class='link' href='#LEData'>LEData</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BondingData.bredr">
            <td><code>bredr</code></td>
            <td>
                <code><a class='link' href='#BREDRData'>BREDRData</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceClass {#DeviceClass}
*Defined in [fuchsia.bluetooth.control/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/control.fidl;l=50)*

<p>Device Class represents the Major and Minor Device Class and Service Class of an adapter
Values are defined in https://www.bluetooth.com/specifications/assigned-numbers/baseband</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceClass.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HostData {#HostData}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=108)*

<p>Represents persistent local host data.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HostData.irk">
            <td><code>irk</code></td>
            <td>
                <code><a class='link' href='#LocalKey'>LocalKey</a>?</code>
            </td>
            <td><p>The local Identity Resolving Key used by a bt-host device to generate Resolvable Private
Addresses when privacy is enabled.</p>
<p>NOTE: This key is distributed to LE peers during pairing procedures. The client must take
care to assign an IRK that consistent with the local bt-host identity.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### LEConnectionParameters {#LEConnectionParameters}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LEConnectionParameters.connection_interval">
            <td><code>connection_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEConnectionParameters.connection_latency">
            <td><code>connection_latency</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEConnectionParameters.supervision_timeout">
            <td><code>supervision_timeout</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LEData {#LEData}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LEData.address">
            <td><code>address</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEData.address_type">
            <td><code>address_type</code></td>
            <td>
                <code><a class='link' href='#AddressType'>AddressType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEData.connection_parameters">
            <td><code>connection_parameters</code></td>
            <td>
                <code><a class='link' href='#LEConnectionParameters'>LEConnectionParameters</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEData.services">
            <td><code>services</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEData.ltk">
            <td><code>ltk</code></td>
            <td>
                <code><a class='link' href='#LTK'>LTK</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEData.irk">
            <td><code>irk</code></td>
            <td>
                <code><a class='link' href='#RemoteKey'>RemoteKey</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LEData.csrk">
            <td><code>csrk</code></td>
            <td>
                <code><a class='link' href='#RemoteKey'>RemoteKey</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LTK {#LTK}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LTK.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#RemoteKey'>RemoteKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LTK.key_size">
            <td><code>key_size</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LTK.ediv">
            <td><code>ediv</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LTK.rand">
            <td><code>rand</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LocalKey {#LocalKey}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LocalKey.value">
            <td><code>value</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RemoteDevice {#RemoteDevice}
*Defined in [fuchsia.bluetooth.control/remote_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/remote_device.fidl;l=77)*

<p>Represents a remote BR/EDR, LE, or dual-mode BR/EDR/LE device.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RemoteDevice.identifier">
            <td><code>identifier</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Uniquely identifies this device on the current system.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.address">
            <td><code>address</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Bluetooth device address that identifies this remote device. Clients
should display this field to the user when <code>name</code> is not available.</p>
<p>NOTE: Clients should use the <code>identifier</code> field to distinguish between
remote devices instead of using their address.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.technology">
            <td><code>technology</code></td>
            <td>
                <code><a class='link' href='#TechnologyType'>TechnologyType</a></code>
            </td>
            <td><p>The Bluetooth technologies that are supported by this device.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.name">
            <td><code>name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>The name of the remote device if present or known.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.appearance">
            <td><code>appearance</code></td>
            <td>
                <code><a class='link' href='#Appearance'>Appearance</a></code>
            </td>
            <td><p>The LE appearance property. Present if this is a LE device and the
appearance information was obtained over advertising and/or GATT.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.rssi">
            <td><code>rssi</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Int8'>Int8</a>?</code>
            </td>
            <td><p>The most recently obtained advertising signal strength for this device.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.tx_power">
            <td><code>tx_power</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Int8'>Int8</a>?</code>
            </td>
            <td><p>The most recently obtained transmission power for this device.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.connected">
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not a BR/EDR and/or LE connection exists between the local
adapter and this device.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.bonded">
            <td><code>bonded</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not a bond exists between the local adapter and this device.</p>
</td>
            <td>No default</td>
        </tr><tr id="RemoteDevice.service_uuids">
            <td><code>service_uuids</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The list of service UUIDs known to be published on this remote device.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteKey {#RemoteKey}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RemoteKey.security_properties">
            <td><code>security_properties</code></td>
            <td>
                <code><a class='link' href='#SecurityProperties'>SecurityProperties</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RemoteKey.value">
            <td><code>value</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SecurityProperties {#SecurityProperties}
*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SecurityProperties.authenticated">
            <td><code>authenticated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SecurityProperties.secure_connections">
            <td><code>secure_connections</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SecurityProperties.encryption_key_size">
            <td><code>encryption_key_size</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AddressType {#AddressType}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.control/bonding.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/bonding.fidl;l=43)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressType.LE_PUBLIC">
            <td><code>LE_PUBLIC</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="AddressType.LE_RANDOM">
            <td><code>LE_RANDOM</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="AddressType.BREDR">
            <td><code>BREDR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### Appearance {#Appearance}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth.control/remote_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/remote_device.fidl;l=14)*

<p>Possible values for the LE Appearance property which describes the external
appearance of a
device at a high level.
(See the Bluetooth assigned-numbers document:
https://www.bluetooth.com/specifications/gatt/viewer?attributeXmlFile=org.bluetooth.characteristic.gap.appearance.xml)</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Appearance.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Appearance.PHONE">
            <td><code>PHONE</code></td>
            <td><code>64</code></td>
            <td></td>
        </tr><tr id="Appearance.COMPUTER">
            <td><code>COMPUTER</code></td>
            <td><code>128</code></td>
            <td></td>
        </tr><tr id="Appearance.WATCH">
            <td><code>WATCH</code></td>
            <td><code>192</code></td>
            <td></td>
        </tr><tr id="Appearance.WATCH_SPORTS">
            <td><code>WATCH_SPORTS</code></td>
            <td><code>193</code></td>
            <td></td>
        </tr><tr id="Appearance.CLOCK">
            <td><code>CLOCK</code></td>
            <td><code>256</code></td>
            <td></td>
        </tr><tr id="Appearance.DISPLAY">
            <td><code>DISPLAY</code></td>
            <td><code>320</code></td>
            <td></td>
        </tr><tr id="Appearance.REMOTE_CONTROL">
            <td><code>REMOTE_CONTROL</code></td>
            <td><code>384</code></td>
            <td></td>
        </tr><tr id="Appearance.EYE_GLASSES">
            <td><code>EYE_GLASSES</code></td>
            <td><code>448</code></td>
            <td></td>
        </tr><tr id="Appearance.TAG">
            <td><code>TAG</code></td>
            <td><code>512</code></td>
            <td></td>
        </tr><tr id="Appearance.KEYRING">
            <td><code>KEYRING</code></td>
            <td><code>576</code></td>
            <td></td>
        </tr><tr id="Appearance.MEDIA_PLAYER">
            <td><code>MEDIA_PLAYER</code></td>
            <td><code>640</code></td>
            <td></td>
        </tr><tr id="Appearance.BARCODE_SCANNER">
            <td><code>BARCODE_SCANNER</code></td>
            <td><code>704</code></td>
            <td></td>
        </tr><tr id="Appearance.THERMOMETER">
            <td><code>THERMOMETER</code></td>
            <td><code>768</code></td>
            <td></td>
        </tr><tr id="Appearance.THERMOMETER_EAR">
            <td><code>THERMOMETER_EAR</code></td>
            <td><code>769</code></td>
            <td></td>
        </tr><tr id="Appearance.HEART_RATE_SENSOR">
            <td><code>HEART_RATE_SENSOR</code></td>
            <td><code>832</code></td>
            <td></td>
        </tr><tr id="Appearance.HEART_RATE_SENSOR_BELT">
            <td><code>HEART_RATE_SENSOR_BELT</code></td>
            <td><code>833</code></td>
            <td></td>
        </tr><tr id="Appearance.BLOOD_PRESSURE">
            <td><code>BLOOD_PRESSURE</code></td>
            <td><code>896</code></td>
            <td></td>
        </tr><tr id="Appearance.BLOOD_PRESSURE_ARM">
            <td><code>BLOOD_PRESSURE_ARM</code></td>
            <td><code>897</code></td>
            <td></td>
        </tr><tr id="Appearance.BLOOD_PRESSURE_WRIST">
            <td><code>BLOOD_PRESSURE_WRIST</code></td>
            <td><code>898</code></td>
            <td></td>
        </tr><tr id="Appearance.HID">
            <td><code>HID</code></td>
            <td><code>960</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_KEYBOARD">
            <td><code>HID_KEYBOARD</code></td>
            <td><code>961</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_MOUSE">
            <td><code>HID_MOUSE</code></td>
            <td><code>962</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_JOYSTICK">
            <td><code>HID_JOYSTICK</code></td>
            <td><code>963</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_GAMEPAD">
            <td><code>HID_GAMEPAD</code></td>
            <td><code>964</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_DIGITIZER_TABLET">
            <td><code>HID_DIGITIZER_TABLET</code></td>
            <td><code>965</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_CARD_READER">
            <td><code>HID_CARD_READER</code></td>
            <td><code>966</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_DIGITAL_PEN">
            <td><code>HID_DIGITAL_PEN</code></td>
            <td><code>967</code></td>
            <td></td>
        </tr><tr id="Appearance.HID_BARCODE_SCANNER">
            <td><code>HID_BARCODE_SCANNER</code></td>
            <td><code>968</code></td>
            <td></td>
        </tr><tr id="Appearance.GLUCOSE_METER">
            <td><code>GLUCOSE_METER</code></td>
            <td><code>1024</code></td>
            <td></td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR">
            <td><code>RUNNING_WALKING_SENSOR</code></td>
            <td><code>1088</code></td>
            <td></td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR_IN_SHOE">
            <td><code>RUNNING_WALKING_SENSOR_IN_SHOE</code></td>
            <td><code>1089</code></td>
            <td></td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR_ON_SHOE">
            <td><code>RUNNING_WALKING_SENSOR_ON_SHOE</code></td>
            <td><code>1090</code></td>
            <td></td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR_ON_HIP">
            <td><code>RUNNING_WALKING_SENSOR_ON_HIP</code></td>
            <td><code>1091</code></td>
            <td></td>
        </tr><tr id="Appearance.CYCLING">
            <td><code>CYCLING</code></td>
            <td><code>1152</code></td>
            <td></td>
        </tr><tr id="Appearance.CYCLING_COMPUTER">
            <td><code>CYCLING_COMPUTER</code></td>
            <td><code>1153</code></td>
            <td></td>
        </tr><tr id="Appearance.CYCLING_SPEED_SENSOR">
            <td><code>CYCLING_SPEED_SENSOR</code></td>
            <td><code>1154</code></td>
            <td></td>
        </tr><tr id="Appearance.CYCLING_CADENCE_SENSOR">
            <td><code>CYCLING_CADENCE_SENSOR</code></td>
            <td><code>1155</code></td>
            <td></td>
        </tr><tr id="Appearance.CYCLING_POWER_SENSOR">
            <td><code>CYCLING_POWER_SENSOR</code></td>
            <td><code>1156</code></td>
            <td></td>
        </tr><tr id="Appearance.CYCLING_SPEED_AND_CADENCE_SENSOR">
            <td><code>CYCLING_SPEED_AND_CADENCE_SENSOR</code></td>
            <td><code>1157</code></td>
            <td></td>
        </tr><tr id="Appearance.PULSE_OXIMETER">
            <td><code>PULSE_OXIMETER</code></td>
            <td><code>3136</code></td>
            <td></td>
        </tr><tr id="Appearance.PULSE_OXIMETER_FINGERTIP">
            <td><code>PULSE_OXIMETER_FINGERTIP</code></td>
            <td><code>3137</code></td>
            <td></td>
        </tr><tr id="Appearance.PULSE_OXIMETER_WRIST">
            <td><code>PULSE_OXIMETER_WRIST</code></td>
            <td><code>3138</code></td>
            <td></td>
        </tr><tr id="Appearance.WEIGHT_SCALE">
            <td><code>WEIGHT_SCALE</code></td>
            <td><code>3200</code></td>
            <td></td>
        </tr><tr id="Appearance.PERSONAL_MOBILITY">
            <td><code>PERSONAL_MOBILITY</code></td>
            <td><code>3264</code></td>
            <td></td>
        </tr><tr id="Appearance.PERSONAL_MOBILITY_WHEELCHAIR">
            <td><code>PERSONAL_MOBILITY_WHEELCHAIR</code></td>
            <td><code>3265</code></td>
            <td></td>
        </tr><tr id="Appearance.PERSONAL_MOBILITY_SCOOTER">
            <td><code>PERSONAL_MOBILITY_SCOOTER</code></td>
            <td><code>3266</code></td>
            <td></td>
        </tr><tr id="Appearance.GLUCOSE_MONITOR">
            <td><code>GLUCOSE_MONITOR</code></td>
            <td><code>3328</code></td>
            <td></td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY">
            <td><code>SPORTS_ACTIVITY</code></td>
            <td><code>5184</code></td>
            <td></td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_DISPLAY">
            <td><code>SPORTS_ACTIVITY_LOCATION_DISPLAY</code></td>
            <td><code>5185</code></td>
            <td></td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY">
            <td><code>SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY</code></td>
            <td><code>5186</code></td>
            <td></td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_POD">
            <td><code>SPORTS_ACTIVITY_LOCATION_POD</code></td>
            <td><code>5187</code></td>
            <td></td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_POD">
            <td><code>SPORTS_ACTIVITY_LOCATION_AND_NAV_POD</code></td>
            <td><code>5188</code></td>
            <td></td>
        </tr></table>

### InputCapabilityType {#InputCapabilityType}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.control/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_delegate.fidl;l=11)*

<p>Input and Output Capabilities for pairing exchanges.
See Volume 3, Part C, Table 5.3 and 5.4</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InputCapabilityType.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="InputCapabilityType.CONFIRMATION">
            <td><code>CONFIRMATION</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="InputCapabilityType.KEYBOARD">
            <td><code>KEYBOARD</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### OutputCapabilityType {#OutputCapabilityType}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.control/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_delegate.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OutputCapabilityType.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="OutputCapabilityType.DISPLAY">
            <td><code>DISPLAY</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### PairingKeypressType {#PairingKeypressType}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.control/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_delegate.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PairingKeypressType.DIGIT_ENTERED">
            <td><code>DIGIT_ENTERED</code></td>
            <td><code>0</code></td>
            <td><p>The user has entered a single digit.</p>
</td>
        </tr><tr id="PairingKeypressType.DIGIT_ERASED">
            <td><code>DIGIT_ERASED</code></td>
            <td><code>1</code></td>
            <td><p>The user has erased a single digit.</p>
</td>
        </tr><tr id="PairingKeypressType.PASSKEY_CLEARED">
            <td><code>PASSKEY_CLEARED</code></td>
            <td><code>2</code></td>
            <td><p>The user has cleared the entire passkey.</p>
</td>
        </tr><tr id="PairingKeypressType.PASSKEY_ENTERED">
            <td><code>PASSKEY_ENTERED</code></td>
            <td><code>3</code></td>
            <td><p>The user has finished entering the passkey.</p>
</td>
        </tr></table>

### PairingMethod {#PairingMethod}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.control/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_delegate.fidl;l=24)*

<p>Different types required by the Security Manager for pairing methods.
Bluetooth SIG has different requirements for different device capabilities.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PairingMethod.CONSENT">
            <td><code>CONSENT</code></td>
            <td><code>0</code></td>
            <td><p>The user is asked to accept or reject pairing.</p>
</td>
        </tr><tr id="PairingMethod.PASSKEY_DISPLAY">
            <td><code>PASSKEY_DISPLAY</code></td>
            <td><code>1</code></td>
            <td><p>The user is shown a 6-digit numerical passkey which they must enter on the
peer device.</p>
</td>
        </tr><tr id="PairingMethod.PASSKEY_COMPARISON">
            <td><code>PASSKEY_COMPARISON</code></td>
            <td><code>2</code></td>
            <td><p>The user is shown a 6-digit numerical passkey which will also shown on the
peer device. The user must compare the passkeys and accept the pairing if
the passkeys match.</p>
</td>
        </tr><tr id="PairingMethod.PASSKEY_ENTRY">
            <td><code>PASSKEY_ENTRY</code></td>
            <td><code>3</code></td>
            <td><p>The user is asked to enter a 6-digit passkey.</p>
</td>
        </tr></table>

### PairingSecurityLevel {#PairingSecurityLevel}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.control/pairing_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_options.fidl;l=9)*

<p>The security level required for this pairing - corresponds to the security
levels defined in the Security Manager Protocol in Vol 3, Part H, Section 2.3.1</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PairingSecurityLevel.ENCRYPTED">
            <td><code>ENCRYPTED</code></td>
            <td><code>1</code></td>
            <td><p>Encrypted without MITM protection (unauthenticated)</p>
</td>
        </tr><tr id="PairingSecurityLevel.AUTHENTICATED">
            <td><code>AUTHENTICATED</code></td>
            <td><code>2</code></td>
            <td><p>Encrypted with MITM protection (authenticated), although this level of security does not
fully protect against passive eavesdroppers</p>
</td>
        </tr></table>

### TechnologyType {#TechnologyType}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.control/remote_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/remote_device.fidl;l=70)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TechnologyType.LOW_ENERGY">
            <td><code>LOW_ENERGY</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="TechnologyType.CLASSIC">
            <td><code>CLASSIC</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TechnologyType.DUAL_MODE">
            <td><code>DUAL_MODE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### PairingOptions {#PairingOptions}


*Defined in [fuchsia.bluetooth.control/pairing_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.control/pairing_options.fidl;l=20)*

<p>Parameters that give a caller more fine-grained control over the pairing process. All of the
fields of this table are optional and pairing can still succeed if none of them are set.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PairingOptions.le_security_level">
            <td>1</td>
            <td><code>le_security_level</code></td>
            <td>
                <code><a class='link' href='#PairingSecurityLevel'>PairingSecurityLevel</a></code>
            </td>
            <td><p>Only relevant for LE. If present, determines the Security Manager security level to pair
with. If not present, interpreted as PairingSecurityLevel.AUTHENTICATED.</p>
</td>
        </tr><tr id="PairingOptions.non_bondable">
            <td>2</td>
            <td><code>non_bondable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If not present or false, the pairing will default to bondable mode. Otherwise, setting this
parameter to true will initiate a non-bondable pairing.</p>
<p>TODO(fxbug.dev/42403): Only implemented for LE transport. Support this for BR/EDR.</p>
</td>
        </tr><tr id="PairingOptions.transport">
            <td>3</td>
            <td><code>transport</code></td>
            <td>
                <code><a class='link' href='#TechnologyType'>TechnologyType</a></code>
            </td>
            <td><p>If transport is LOW_ENERGY or CLASSIC, pairing will be performed over the transport
corresponding to the specified technology, which must already be connected. If transport
is not present or DUAL_MODE, the pairing will be performed over whichever transport is
connected, and defaults to LE for dual-mode connections.</p>
</td>
        </tr></table>









