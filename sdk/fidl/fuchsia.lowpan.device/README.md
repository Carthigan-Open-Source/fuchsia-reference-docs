<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.lowpan.device



## **PROTOCOLS**

## BeaconInfoStream {#BeaconInfoStream}
*Defined in [fuchsia.lowpan.device/network_scanner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/network_scanner.fidl;l=12)*

<p>Protocol for returning the results of a network scan operation.</p>
<p>Closing the client end of an instance of this protocol will effectively
cancel the scan operation.</p>


### Next {#BeaconInfoStream.Next}

<p>Called to fetch the next set of received beacons.</p>
<p>The last set will have zero items. Once all received
beacons have been returned, this channel will close.</p>


#### Request {#BeaconInfoStream.Next_Request}
&lt;EMPTY&gt;


#### Response {#BeaconInfoStream.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>beacons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#BeaconInfo'>BeaconInfo</a>&gt;[32]</code>
            </td>
        </tr></table>

## Counters {#Counters}
*Defined in [fuchsia.lowpan.device/device_counters.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_counters.fidl;l=6)*



### Get {#Counters.Get}

<p>Returns a snapshot of the counters without resetting the counters.</p>


#### Request {#Counters.Get_Request}
&lt;EMPTY&gt;


#### Response {#Counters.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>counters</code></td>
            <td>
                <code><a class='link' href='#AllCounters'>AllCounters</a></code>
            </td>
        </tr></table>

### Reset {#Counters.Reset}

<p>Resets all of the counters to zero returning the counter values
immediately prior.</p>


#### Request {#Counters.Reset_Request}
&lt;EMPTY&gt;


#### Response {#Counters.Reset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>counters</code></td>
            <td>
                <code><a class='link' href='#AllCounters'>AllCounters</a></code>
            </td>
        </tr></table>

## Device {#Device}
*Defined in [fuchsia.lowpan.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device.fidl;l=37)*

<p>LoWPAN Device Protocol.</p>
<p>This protocol provides clients with a way to control and
monitor the device.</p>
<p>Note that aspects of the device that deal with PII must
be monitored and controlled via the <code>DeviceExtra</code> protocol.</p>


### GetSupportedChannels {#Device.GetSupportedChannels}

<p>Returns a vector of information about the
channels supported by this interface.</p>


#### Request {#Device.GetSupportedChannels_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetSupportedChannels_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channels_info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#ChannelInfo'>ChannelInfo</a>&gt;[100]</code>
            </td>
        </tr></table>

### GetSupportedNetworkTypes {#Device.GetSupportedNetworkTypes}

<p>Returns the types of networks supported by this interface.</p>
<p>LoWPAN devices typically only support a single network type,
but some devices may support more than one. Up to <code>MAX_NETWORK_TYPES</code>
network types may be returned.</p>


#### Request {#Device.GetSupportedNetworkTypes_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetSupportedNetworkTypes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>network_types</code></td>
            <td>
                <code>vector&lt;string&gt;[16]</code>
            </td>
        </tr></table>

### LeaveNetwork {#Device.LeaveNetwork}

<p>Bring down the network interface and forget
all non-volatile details about the current network.</p>
<p>Upon completion, all non-volatile and transient state
about the current network is cleared and the interface
will be offline.</p>
<p>Specifically, calling this method will cause the following
observable effects:</p>
<ul>
<li><code>DeviceState.connectivity_state</code> will transition
to <code>State::OFFLINE</code>, assuming it wasn't in that state already.</li>
<li><code>DeviceExtra::WatchIdentity</code> will emit an empty <code>Identity</code>,
assuming it wasn't already empty.</li>
</ul>
<p>If the interface was not previously provisioned,
calling this method does nothing.</p>


#### Request {#Device.LeaveNetwork_Request}
&lt;EMPTY&gt;


#### Response {#Device.LeaveNetwork_Response}
&lt;EMPTY&gt;

### ProvisionNetwork {#Device.ProvisionNetwork}

<p>Provision the interface for the network described by identity
and credential. This is similar to <code>JoinNetwork</code>, except that
(assuming the identity and credential are valid) it will (assuming
all preconditions are met) always succeed, even if there are no
peers nearby.</p>
<p>The following fields of <code>ProvisioningParams</code> MUST
be specified:</p>
<ul>
<li><code>identity.raw_name</code></li>
<li><code>identity.xpanid</code></li>
<li><code>identity.panid</code></li>
<li><code>identity.channel_index</code></li>
<li><code>credential</code></li>
</ul>
<p>If any of the required fields are unspecified, the
channel will be closed with the epitaph <code>ZX_ERR_INVALID_ARGUMENT</code>.</p>
<p>Additionally, if the <code>identity.net_type</code> field is present
and does not match a network type supported by this device,
the channel will also be closed with the epitaph <code>ZX_ERR_NOT_SUPPORTED</code>.</p>
<p>This method returns once the device has been reconfigured successfully.
The resulting change in state can be monitored via <code>WatchDeviceState()</code>.
Any error that prevents the operation from completing successfully
will result in the protocol being closed.</p>


#### Request {#Device.ProvisionNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#ProvisioningParams'>ProvisioningParams</a></code>
            </td>
        </tr></table>


#### Response {#Device.ProvisionNetwork_Response}
&lt;EMPTY&gt;

### SetActive {#Device.SetActive}

<p>Activate (&quot;bring-up&quot;) or deactivate (&quot;shut-down&quot;) the
network interface.</p>
<p>Note that simply setting this to <code>true</code> does not mean that
the network interface will necessarily become online and usable,
see the <code>connectivity_state</code> field of the <code>DeviceState</code> table for
more information.</p>
<p>This method returns once the operation has completed successfully.
The resulting change in state can be monitored via <code>WatchDeviceState()</code>.
Any error that prevents the operation from completing successfully
will result in the protocol being closed.</p>


#### Request {#Device.SetActive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>active</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Device.SetActive_Response}
&lt;EMPTY&gt;

### WatchDeviceState {#Device.WatchDeviceState}

<p>Observes changes to the <code>DeviceState</code>.</p>
<p>First call always returns a snapshot of the current state.
Subsequent calls will block until the state has changed
and returns the delta against the device's internal state.</p>
<p>Changes are not queued. The returned value always represents
the latest and most accurate state values, even if several changes
had happened in-between calls.</p>


#### Request {#Device.WatchDeviceState_Request}
&lt;EMPTY&gt;


#### Response {#Device.WatchDeviceState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_combined_state</code></td>
            <td>
                <code><a class='link' href='#DeviceState'>DeviceState</a></code>
            </td>
        </tr></table>

## DeviceExtra {#DeviceExtra}
*Defined in [fuchsia.lowpan.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device.fidl;l=137)*

<p>LoWPAN Device &quot;Extra&quot; Protocol.</p>
<p>This protocol provides clients with a way to control and
monitor aspects of the LoWPAN device that can, either
directly or indirectly, leak PII or cryptographic keys.</p>


### FormNetwork {#DeviceExtra.FormNetwork}

<p>Forms a new network with the given provisioning parameters.</p>
<p>Any unspecified fields that are required by the underlying
device or network type will assigned with default values.
If the credential is unspecified, a random one will be
generated automatically.</p>
<p>This method will cause the device to leave any previously
provisioned network.</p>
<p>Calling this method while the device is not active will
implicitly make the device active.</p>
<p>Upon success, the device will be active and provisioned
for the newly created network.</p>
<p>The progress of the operation can be monitored via
the <code>ProvisioningMonitor</code> protocol instance. The operation
may be cancelled by closing the <code>ProvisioningMonitor</code>.</p>
<p>Calling this method will cause any current form, join, or
commission operation to be canceled.</p>


#### Request {#DeviceExtra.FormNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#ProvisioningParams'>ProvisioningParams</a></code>
            </td>
        </tr><tr>
            <td><code>progress</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ProvisioningMonitor'>ProvisioningMonitor</a>&gt;</code>
            </td>
        </tr></table>



### GetCredential {#DeviceExtra.GetCredential}

<p>Fetches the current credential.</p>
<p>The returned credential will have originated from a previous call
to <code>ProvisionNetwork</code>, <code>JoinNetwork</code>, or <code>FormNetwork</code>. If the
device is not provisioned (for example, by calling <code>LeaveNetwork()</code>)
then this method returns nothing.</p>


#### Request {#DeviceExtra.GetCredential_Request}
&lt;EMPTY&gt;


#### Response {#DeviceExtra.GetCredential_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>credential</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Credential'>Credential</a>?</code>
            </td>
        </tr></table>

### JoinNetwork {#DeviceExtra.JoinNetwork}

<p>Attempts to join a pre-existing nearby network
with the given provisioning parameters or joiner parameters.</p>
<p>In-band commissioning is supported.</p>
<p>Upon success, the device will be active and provisioned
for the newly created network.</p>
<p>The progress of the operation can be monitored via
the <code>ProvisioningMonitor</code> protocol instance. The operation
may be cancelled by closing the <code>ProvisioningMonitor</code>.</p>
<p>Calling this method will cause any current form, join, or
commission operation to be canceled.</p>


#### Request {#DeviceExtra.JoinNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#JoinParams'>JoinParams</a></code>
            </td>
        </tr><tr>
            <td><code>progress</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ProvisioningMonitor'>ProvisioningMonitor</a>&gt;</code>
            </td>
        </tr></table>



### StartEnergyScan {#DeviceExtra.StartEnergyScan}

<p>Starts an energy scan operation.</p>
<p>This can be used for surveying the spectrum to identify channels
that should be avoided.</p>
<p>The scan operation may be cancelled by closing the stream protocol.</p>
<p>If a scan is started while another scan is in progress,
the previous scan is allowed to complete before
the new scan executes and starts returning results.</p>
<p>All scans should be expected to completely occupy the
LoWPAN device while it is in progress, preventing other operations
from completing until the scan has completed. Additionally, all
network packets should be expected to be dropped while a scan is
in progress.</p>
<p>Performing energy scans could be used to profile the spectrum
energy for a location and thus be used to determine or refine coarse
location information.</p>


#### Request {#DeviceExtra.StartEnergyScan_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#EnergyScanParameters'>EnergyScanParameters</a></code>
            </td>
        </tr><tr>
            <td><code>stream</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EnergyScanResultStream'>EnergyScanResultStream</a>&gt;</code>
            </td>
        </tr></table>



### StartNetworkScan {#DeviceExtra.StartNetworkScan}

<p>Starts an active network scan operation.</p>
<p>This scan is used to identify other nearby networks in order
to identify channels that should be avoided.</p>
<p>The scan operation may be cancelled by closing the stream protocol.</p>
<p>If a scan is started while another scan is in progress,
the previous scan is allowed to complete before
the new scan executes and starts returning results.</p>
<p>All scans should be expected to completely occupy the
LoWPAN device while it is in progress, preventing other operations
from completing until the scan has completed. Additionally, all
network packets should be expected to be dropped while a scan is
in progress.</p>
<p>A <code>NetworkScanner</code> instance could be used to expose coarse
location information.</p>


#### Request {#DeviceExtra.StartNetworkScan_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#NetworkScanParameters'>NetworkScanParameters</a></code>
            </td>
        </tr><tr>
            <td><code>stream</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BeaconInfoStream'>BeaconInfoStream</a>&gt;</code>
            </td>
        </tr></table>



### WatchIdentity {#DeviceExtra.WatchIdentity}

<p>Observes changes to the current network identity.</p>
<p>First call always returns a snapshot of the current identity.
Subsequent calls will block until the identity has changed,
upon which the entire updated identity is returned.</p>
<p>If there is no identity currently associated with the
device, then the returned identity will be empty.</p>
<p>Changes are not queued. The returned identity always represents
the latest and most accurate value, even if several changes
had happened in-between calls.</p>
<p>Note that the changes are NOT incremental: whenever there
is a change, the entire current LoWPAN identity is returned.</p>
<p>The value of the identity can be changed by any of the
following calls:</p>
<ul>
<li><code>Device.ProvisionNetwork()</code></li>
<li><code>Device.LeaveNetwork()</code></li>
<li><code>DeviceExtra.JoinNetwork()</code></li>
<li><code>DeviceExtra.FormNetwork()</code></li>
</ul>


#### Request {#DeviceExtra.WatchIdentity_Request}
&lt;EMPTY&gt;


#### Response {#DeviceExtra.WatchIdentity_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>identity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Identity'>Identity</a></code>
            </td>
        </tr></table>

## DeviceRoute {#DeviceRoute}
*Defined in [fuchsia.lowpan.device/device_route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=101)*

<p>LoWPAN protocol for IPv6 route and prefix management methods that
do not expose PII.</p>
<p>Note that methods that deal with PII are located in the
<code>DeviceRouteExtra</code> protocol.</p>


### RegisterExternalRoute {#DeviceRoute.RegisterExternalRoute}

<p>Registers an external route to be advertised on the
current network.</p>
<p>Subsequent calls with the same value for the <code>subnet</code> field will
update the properties associated with that route.</p>
<p>These changes persist like adding an IP address would,
and will stick around until explicitly removed or
the interface component is reset/restarted.</p>
<p>If the given <code>ExternalRoute</code> structure is invalid for some reason
(missing required fields, invalid values, etc), the channel will be
closed with the epitaph <code>ZX_ERR_INVALID_ARGUMENT</code>.</p>
<p>If registering a new external route and the maximum number of
external routes has already been registered, this channel will
be closed with the epitaph <code>ZX_ERR_NO_RESOURCES</code>.</p>


#### Request {#DeviceRoute.RegisterExternalRoute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>external_route</code></td>
            <td>
                <code><a class='link' href='#ExternalRoute'>ExternalRoute</a></code>
            </td>
        </tr></table>


#### Response {#DeviceRoute.RegisterExternalRoute_Response}
&lt;EMPTY&gt;

### RegisterOnMeshPrefix {#DeviceRoute.RegisterOnMeshPrefix}

<p>Registers an on-mesh prefix to be advertised on the
current network.</p>
<p>Subsequent calls with the same value for the <code>subnet</code> field will
update the properties associated with that on-mesh prefix.</p>
<p>These changes persist like adding an IP address would,
and will stick around until explicitly removed or
the interface component is reset/restarted.</p>
<p>If the given <code>OnMeshPrefix</code> structure is invalid for some reason
(missing required fields, invalid values, etc), the channel will be
closed with the epitaph <code>ZX_ERR_INVALID_ARGS</code>.</p>
<p>If registering a new on-mesh prefix and the maximum number of
on-mesh prefixes has already been registered, this channel will
be closed with the epitaph <code>ZX_ERR_NO_RESOURCES</code>.</p>


#### Request {#DeviceRoute.RegisterOnMeshPrefix_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefix</code></td>
            <td>
                <code><a class='link' href='#OnMeshPrefix'>OnMeshPrefix</a></code>
            </td>
        </tr></table>


#### Response {#DeviceRoute.RegisterOnMeshPrefix_Response}
&lt;EMPTY&gt;

### UnregisterExternalRoute {#DeviceRoute.UnregisterExternalRoute}

<p>Unregisters any external route that was previously registered with
<code>RegisterExternalRoute</code>. It returns once the external route has
been removed locally.</p>
<p>If the given external route was not previously registered,
no action is taken.</p>


#### Request {#DeviceRoute.UnregisterExternalRoute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Ipv6Subnet'>Ipv6Subnet</a></code>
            </td>
        </tr></table>


#### Response {#DeviceRoute.UnregisterExternalRoute_Response}
&lt;EMPTY&gt;

### UnregisterOnMeshPrefix {#DeviceRoute.UnregisterOnMeshPrefix}

<p>Unregisters any on-mesh prefix that was previously registered with
<code>RegisterOnMeshPrefix</code>.  It returns once the on-mesh prefix has
been removed locally.</p>
<p>If the given mesh prefix was not previously registered,
no action is taken.</p>


#### Request {#DeviceRoute.UnregisterOnMeshPrefix_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Ipv6Subnet'>Ipv6Subnet</a></code>
            </td>
        </tr></table>


#### Response {#DeviceRoute.UnregisterOnMeshPrefix_Response}
&lt;EMPTY&gt;

## DeviceRouteExtra {#DeviceRouteExtra}
*Defined in [fuchsia.lowpan.device/device_route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=170)*

<p>LoWPAN protocol for IPv6 route and prefix management methods that
expose PII.</p>
<p>Note that methods that do not deal with PII are located in the
<code>DeviceRoute</code> protocol.</p>


### GetLocalExternalRoutes {#DeviceRouteExtra.GetLocalExternalRoutes}

<p>Returns a vector containing all of the locally added external routes.</p>


#### Request {#DeviceRouteExtra.GetLocalExternalRoutes_Request}
&lt;EMPTY&gt;


#### Response {#DeviceRouteExtra.GetLocalExternalRoutes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>external_routes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExternalRoute'>ExternalRoute</a>&gt;[32]</code>
            </td>
        </tr></table>

### GetLocalOnMeshPrefixes {#DeviceRouteExtra.GetLocalOnMeshPrefixes}

<p>Returns a vector containing all of the locally added on-mesh prefixes.</p>


#### Request {#DeviceRouteExtra.GetLocalOnMeshPrefixes_Request}
&lt;EMPTY&gt;


#### Response {#DeviceRouteExtra.GetLocalOnMeshPrefixes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefixes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OnMeshPrefix'>OnMeshPrefix</a>&gt;[32]</code>
            </td>
        </tr></table>

## Driver {#Driver}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=62)*

<p>Protocol representing a LoWPAN driver instance.</p>


### GetProtocols {#Driver.GetProtocols}

<p>Request protocols to control this device.
Unsupported protocols are closed.</p>


#### Request {#Driver.GetProtocols_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>protocols</code></td>
            <td>
                <code><a class='link' href='#Protocols'>Protocols</a></code>
            </td>
        </tr></table>



## EnergyScanResultStream {#EnergyScanResultStream}
*Defined in [fuchsia.lowpan.device/energy_scanner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/energy_scanner.fidl;l=50)*

<p>Protocol for returning the results of an energy scan operation.</p>
<p>Closing the protocol will cancel the associated scan operation.</p>


### Next {#EnergyScanResultStream.Next}

<p>Called to fetch the next set of energy scan results.</p>
<p>The last set will have zero items and the protocol will be closed.</p>


#### Request {#EnergyScanResultStream.Next_Request}
&lt;EMPTY&gt;


#### Response {#EnergyScanResultStream.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>results</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EnergyScanResult'>EnergyScanResult</a>&gt;[32]</code>
            </td>
        </tr></table>

## Lookup {#Lookup}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=73)*

<p>Protocol for discovering and resolving LoWPAN interfaces and their
associated control protocol instances.</p>


### GetDevices {#Lookup.GetDevices}

<p>Returns the list of all registered LoWPAN device interface names.</p>


#### Request {#Lookup.GetDevices_Request}
&lt;EMPTY&gt;


#### Response {#Lookup.GetDevices_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_names</code></td>
            <td>
                <code>vector&lt;string&gt;[8]</code>
            </td>
        </tr></table>

### LookupDevice {#Lookup.LookupDevice}

<p>Looks up the LoWPAN <code>Device</code> for the given interface name.</p>
<p>The name of the interface can be learned by calling <code>GetDevices()</code>.</p>


#### Request {#Lookup.LookupDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr><tr>
            <td><code>protocols</code></td>
            <td>
                <code><a class='link' href='#Protocols'>Protocols</a></code>
            </td>
        </tr></table>


#### Response {#Lookup.LookupDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Lookup_LookupDevice_Result'>Lookup_LookupDevice_Result</a></code>
            </td>
        </tr></table>

### WatchDevices {#Lookup.WatchDevices}

<p>Observes when devices are added or removed.</p>
<p>The first call to this method returns immediately with a
<code>DeviceChanges</code> struct containing only items in the <code>added</code> field with
the names of all of the current devices. Subsequent calls
will block until a device has been added or removed, at which
point it will return with the <code>added</code> and/or <code>removed</code> fields
filled out accordingly. The changes are reported since the
time that the method returned.</p>
<p>If both the <code>added</code> and <code>removed</code> fields have names in the returned
table, then the <code>removed</code> field MUST be processed BEFORE <code>added</code> field.</p>
<p>If a device was added and then removed in-between calls to this
method, the device will be absent from both the <code>added</code> and <code>removed</code>
lists.</p>
<p>If the same device name is listed on both the <code>added</code> and <code>removed</code>
fields, then the client should assume that the original device was
removed and a new device instance started in its place. However, while
the client should be able to handle this condition, it should not depend
on the server will always have this behavior.</p>


#### Request {#Lookup.WatchDevices_Request}
&lt;EMPTY&gt;


#### Response {#Lookup.WatchDevices_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_changes</code></td>
            <td>
                <code><a class='link' href='#DeviceChanges'>DeviceChanges</a></code>
            </td>
        </tr></table>

## ProvisioningMonitor {#ProvisioningMonitor}
*Defined in [fuchsia.lowpan.device/provisioning_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/provisioning_monitor.fidl;l=46)*

<p>Reports the progress of a provisioning operation like Join or Form.</p>
<p>If there was a problem with the arguments passed to the originating
function (Join/Form) then the channel will be closed with <code>ZX_ERR_INVALID_ARGS</code>.</p>


### WatchProgress {#ProvisioningMonitor.WatchProgress}

<p>Call this method to receive an update on the provisioning progress.</p>
<p>When first called, this method will return immediately with the
current status. On subsequent calls, it will block until the status
changes.</p>
<p>If provisioning error is encountered, it is returned as a <code>ProvisionError</code>. See
the documentation for <code>ProvisionError</code> details on error handling.</p>
<p>Once the method has either returned an identity or indicated a <code>ProvisionError</code>,
the ProvisioningMonitor will close with <code>ZX_OK</code>.</p>


#### Request {#ProvisioningMonitor.WatchProgress_Request}
&lt;EMPTY&gt;


#### Response {#ProvisioningMonitor.WatchProgress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProvisioningMonitor_WatchProgress_Result'>ProvisioningMonitor_WatchProgress_Result</a></code>
            </td>
        </tr></table>

## Register {#Register}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=117)*

<p>Protocol for registering LoWPAN interfaces and their
associated control protocols with the LoWPAN service.</p>


### RegisterDevice {#Register.RegisterDevice}

<p>Registers the given LoWPAN device with the LoWPAN Service
using the given interface name.</p>


#### Request {#Register.RegisterDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr><tr>
            <td><code>driver</code></td>
            <td>
                <code><a class='link' href='#Driver'>Driver</a></code>
            </td>
        </tr></table>


#### Response {#Register.RegisterDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Register_RegisterDevice_Result'>Register_RegisterDevice_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DeviceChanges  {#DeviceChanges data-text="DeviceChanges"}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=55)*

<p>Struct describing changes to the devices being managed
by the LoWPAN service.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceChanges.removed">
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;string&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceChanges.added">
            <td><code>added</code></td>
            <td>
                <code>vector&lt;string&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Lookup_LookupDevice_Response  {#Lookup_LookupDevice_Response data-text="Lookup_LookupDevice_Response"}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=80)*




&lt;EMPTY&gt;

### ProvisioningMonitor_WatchProgress_Response  {#ProvisioningMonitor_WatchProgress_Response data-text="ProvisioningMonitor_WatchProgress_Response"}
*Defined in [fuchsia.lowpan.device/provisioning_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/provisioning_monitor.fidl;l=58)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProvisioningMonitor_WatchProgress_Response.progress">
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#ProvisioningProgress'>ProvisioningProgress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Register_RegisterDevice_Response  {#Register_RegisterDevice_Response data-text="Register_RegisterDevice_Response"}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=123)*




&lt;EMPTY&gt;



## **ENUMS**

### ProvisionError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ProvisionError}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan.device/provisioning_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/provisioning_monitor.fidl;l=11)*

<p>LoWPAN Provisioning Error</p>
<p>Returned by <code>ProvisioningMonitor.WatchProgress()</code>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ProvisionError.CREDENTIAL_REJECTED">
            <td><code>CREDENTIAL_REJECTED</code></td>
            <td><code>1</code></td>
            <td><p>Provisioning did not successfully complete because the
credential was rejected. For example, the key was incorrect.</p>
<p>This may be interpreted as an argument error.</p>

</td>
        </tr><tr id="ProvisionError.NETWORK_NOT_FOUND">
            <td><code>NETWORK_NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>Provisioning did not successfully complete because the
no peers on the requested network are in range.</p>

</td>
        </tr><tr id="ProvisionError.NETWORK_ALREADY_EXISTS">
            <td><code>NETWORK_ALREADY_EXISTS</code></td>
            <td><code>3</code></td>
            <td><p>Forming a new network did not successfully complete because the
a peer with the requested network identity is in range.</p>

</td>
        </tr><tr id="ProvisionError.CANCELED">
            <td><code>CANCELED</code></td>
            <td><code>4</code></td>
            <td><p>This operation was canceled due to an incompatible operation
being started before this one was finished.</p>

</td>
        </tr></table>

### RoutePreference [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RoutePreference}
Type: <code>int8</code>

*Defined in [fuchsia.lowpan.device/device_route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=12)*

<p>Route preference, as described in RFC4191.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RoutePreference.LOW">
            <td><code>LOW</code></td>
            <td><code>-1</code></td>
            <td><p>Low route preference.</p>

</td>
        </tr><tr id="RoutePreference.MEDIUM">
            <td><code>MEDIUM</code></td>
            <td><code>0</code></td>
            <td><p>Medium route preference.</p>

</td>
        </tr><tr id="RoutePreference.HIGH">
            <td><code>HIGH</code></td>
            <td><code>1</code></td>
            <td><p>High route preference.</p>

</td>
        </tr></table>

### ServiceError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ServiceError}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ServiceError.INVALID_ARGUMENT">
            <td><code>INVALID_ARGUMENT</code></td>
            <td><code>1</code></td>
            <td><p>One of the arguments to this method was invalid.</p>
<p>This error is only returned if none of the other
error codes would be a better description.</p>

</td>
        </tr><tr id="ServiceError.DEVICE_NOT_FOUND">
            <td><code>DEVICE_NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>A device with this interface name has not been registered.</p>

</td>
        </tr><tr id="ServiceError.DEVICE_ALREADY_EXISTS">
            <td><code>DEVICE_ALREADY_EXISTS</code></td>
            <td><code>3</code></td>
            <td><p>A device with this interface name has already been registered.</p>

</td>
        </tr><tr id="ServiceError.INVALID_INTERFACE_NAME">
            <td><code>INVALID_INTERFACE_NAME</code></td>
            <td><code>4</code></td>
            <td><p>The given interface name was invalid.</p>
<p>See the documentation for <code>InterfaceName</code> for more details.</p>

</td>
        </tr><tr id="ServiceError.TOO_MANY_DEVICES">
            <td><code>TOO_MANY_DEVICES</code></td>
            <td><code>5</code></td>
            <td><p>Too many LoWPAN devices have already been registered.</p>

</td>
        </tr></table>



## **TABLES**

### AllCounters  {#AllCounters data-text="AllCounters"}


*Defined in [fuchsia.lowpan.device/device_counters.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_counters.fidl;l=22)*

<p>Table describing all counters.</p>
<p>May be empty if no counters are supported.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AllCounters.mac_tx">
            <td>1</td>
            <td><code>mac_tx</code></td>
            <td>
                <code><a class='link' href='#MacCounters'>MacCounters</a></code>
            </td>
            <td><p>MAC Counters for TX</p>

</td>
        </tr><tr id="AllCounters.mac_rx">
            <td>2</td>
            <td><code>mac_rx</code></td>
            <td>
                <code><a class='link' href='#MacCounters'>MacCounters</a></code>
            </td>
            <td><p>MAC Counters for RX</p>

</td>
        </tr><tr id="AllCounters.coex_tx">
            <td>3</td>
            <td><code>coex_tx</code></td>
            <td>
                <code><a class='link' href='#CoexCounters'>CoexCounters</a></code>
            </td>
            <td><p>Coex Counters for TX</p>

</td>
        </tr><tr id="AllCounters.coex_rx">
            <td>4</td>
            <td><code>coex_rx</code></td>
            <td>
                <code><a class='link' href='#CoexCounters'>CoexCounters</a></code>
            </td>
            <td><p>Coex Counters for RX</p>

</td>
        </tr><tr id="AllCounters.coex_saturated">
            <td>5</td>
            <td><code>coex_saturated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Coex stats may be incorrect due to internal counter overflow.</p>
<p>Reset the counters to clear this flag.</p>

</td>
        </tr></table>

### CoexCounters  {#CoexCounters data-text="CoexCounters"}


*Defined in [fuchsia.lowpan.device/device_counters.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_counters.fidl;l=143)*

<p>Counters associated with RF Coexistance.</p>
<p>Some counters are only valid for RX or TX. See <a href="https://github.com/openthread/wpantund/blob/4ae4619/third_party/openthread/src/ncp/spinel.h#L1738-L1775">this</a> for more info.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CoexCounters.requests">
            <td>1</td>
            <td><code>requests</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests</p>

</td>
        </tr><tr id="CoexCounters.grant_immediate">
            <td>2</td>
            <td><code>grant_immediate</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests while grant was active</p>

</td>
        </tr><tr id="CoexCounters.grant_wait">
            <td>3</td>
            <td><code>grant_wait</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests while grant was inactive</p>

</td>
        </tr><tr id="CoexCounters.grant_wait_activated">
            <td>4</td>
            <td><code>grant_wait_activated</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests while grant was inactive that were
ultimately granted</p>

</td>
        </tr><tr id="CoexCounters.grant_wait_timeout">
            <td>5</td>
            <td><code>grant_wait_timeout</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests while grant was inactive that timed out</p>

</td>
        </tr><tr id="CoexCounters.grant_deactivated_during_request">
            <td>6</td>
            <td><code>grant_deactivated_during_request</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests that were in progress when grant was
deactivated</p>

</td>
        </tr><tr id="CoexCounters.delayed_grant">
            <td>7</td>
            <td><code>delayed_grant</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests that were not granted within 50µs</p>

</td>
        </tr><tr id="CoexCounters.avg_delay_request_to_grant_usec">
            <td>8</td>
            <td><code>avg_delay_request_to_grant_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The average time in µsec from request to grant</p>

</td>
        </tr><tr id="CoexCounters.grant_none">
            <td>9</td>
            <td><code>grant_none</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of requests that completed without receiving grant.</p>
<p>Receive only.</p>

</td>
        </tr></table>

### DeviceState  {#DeviceState data-text="DeviceState"}


*Defined in [fuchsia.lowpan.device/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device.fidl;l=16)*

<p>Combined State for LoWPAN Devices</p>
<p>Contains the various properties of a LoWPAN device
that define its current operational state.</p>
<p>You will get a snapshot of the current state upon the first
invocation of <code>WatchDeviceState()</code>, after which future
invocations of that method will return deltas.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceState.connectivity_state">
            <td>1</td>
            <td><code>connectivity_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#ConnectivityState'>ConnectivityState</a></code>
            </td>
            <td><p>LoWPAN Connectivity State</p>
<p>This field describes the current level of connectivity being
provided by this device.</p>

</td>
        </tr><tr id="DeviceState.role">
            <td>2</td>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Role'>Role</a></code>
            </td>
            <td><p>LoWPAN Role</p>
<p>This field describes the current role this device is taking
on the current network.</p>

</td>
        </tr></table>

### EnergyScanParameters  {#EnergyScanParameters data-text="EnergyScanParameters"}


*Defined in [fuchsia.lowpan.device/energy_scanner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/energy_scanner.fidl;l=20)*

<p>Describes the parameters of an energy scan.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="EnergyScanParameters.channels">
            <td>1</td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint16&gt;[100]</code>
            </td>
            <td><p>Subset of channels to scan.</p>
<p>If unspecified, all channels will be scanned.</p>

</td>
        </tr><tr id="EnergyScanParameters.dwell_time_ms">
            <td>2</td>
            <td><code>dwell_time_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Desired dwell time per-channel for the energy scan,
measured in milliseconds.</p>
<p>Note that firmware limitations may prevent the
exact dwell time from being used. In such cases
an approximation will be used.</p>
<p>Implementations must be able to support dwell times of at least
5000ms (5 seconds). The exact supported dwell-time range is
device/driver dependent.</p>
<p>Setting a value outside of the supported range of
values for this device will result in the value being
clamped to the closest valid value, so setting a value of zero
will always request the smallest energy scan duration the
device is capable of.</p>
<p>If unspecified, a dwell time of approximately 500ms will be used.</p>

</td>
        </tr></table>

### EnergyScanResult  {#EnergyScanResult data-text="EnergyScanResult"}


*Defined in [fuchsia.lowpan.device/energy_scanner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/energy_scanner.fidl;l=9)*

<p>Describes the result from one channel of an energy scan.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="EnergyScanResult.channel_index">
            <td>1</td>
            <td><code>channel_index</code></td>
            <td>
                <code><a class='link' href='#ChannelIndex'>ChannelIndex</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EnergyScanResult.max_rssi">
            <td>2</td>
            <td><code>max_rssi</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The maximum RSSI detected on this channel.</p>

</td>
        </tr><tr id="EnergyScanResult.min_rssi">
            <td>3</td>
            <td><code>min_rssi</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The minimum RSSI detected on this channel.</p>

</td>
        </tr></table>

### ExternalRoute  {#ExternalRoute data-text="ExternalRoute"}


*Defined in [fuchsia.lowpan.device/device_route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=73)*

<p>LoWPAN External Route.</p>
<p>Informed by the Thread 1.1.1 Specification, section 5.13.3.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ExternalRoute.subnet">
            <td>1</td>
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Ipv6Subnet'>Ipv6Subnet</a></code>
            </td>
            <td><p>Subnet for route. Required.</p>

</td>
        </tr><tr id="ExternalRoute.route_preference">
            <td>2</td>
            <td><code>route_preference</code></td>
            <td>
                <code><a class='link' href='#RoutePreference'>RoutePreference</a></code>
            </td>
            <td><p>Indicates the what preference this route should be given relative
to other devices offering the same external route. If not present,
<code>MEDIUM</code> preference is assumed.</p>
<p>Based on <code>R_preference</code> from Section 5.13.3 of the Thread 1.1.1
Specification.</p>

</td>
        </tr><tr id="ExternalRoute.stable">
            <td>3</td>
            <td><code>stable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the route is expected to be available for at least Thread's
<code>MIN_STABLE_LIFETIME</code>; otherwise, <code>false</code>. If not present, assumed to
be <code>false</code>.</p>
<p>The Thread specification defines <code>MIN_STABLE_LIFETIME</code> as 168 hours.</p>
<p>Based on <code>R_stable</code> from Section 5.13.3 of the Thread 1.1.1
Specification.</p>

</td>
        </tr></table>

### MacCounters  {#MacCounters data-text="MacCounters"}


*Defined in [fuchsia.lowpan.device/device_counters.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_counters.fidl;l=44)*

<p>Counters associated with the MAC layer.</p>
<p>Some counters are only valid for RX or TX.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MacCounters.total">
            <td>1</td>
            <td><code>total</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The total number of frames</p>

</td>
        </tr><tr id="MacCounters.unicast">
            <td>2</td>
            <td><code>unicast</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The total number of unicast frames</p>

</td>
        </tr><tr id="MacCounters.broadcast">
            <td>3</td>
            <td><code>broadcast</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The total number of broadcast frames</p>

</td>
        </tr><tr id="MacCounters.ack_requested">
            <td>4</td>
            <td><code>ack_requested</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames with ack request</p>

</td>
        </tr><tr id="MacCounters.acked">
            <td>5</td>
            <td><code>acked</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames that were acked</p>

</td>
        </tr><tr id="MacCounters.no_ack_requested">
            <td>6</td>
            <td><code>no_ack_requested</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames without ack request</p>

</td>
        </tr><tr id="MacCounters.data">
            <td>7</td>
            <td><code>data</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of data frames</p>

</td>
        </tr><tr id="MacCounters.data_poll">
            <td>8</td>
            <td><code>data_poll</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of data poll frames</p>

</td>
        </tr><tr id="MacCounters.beacon">
            <td>9</td>
            <td><code>beacon</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of beacon frames</p>

</td>
        </tr><tr id="MacCounters.beacon_request">
            <td>10</td>
            <td><code>beacon_request</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of beacon request frames</p>

</td>
        </tr><tr id="MacCounters.other">
            <td>11</td>
            <td><code>other</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of other types of frames</p>

</td>
        </tr><tr id="MacCounters.address_filtered">
            <td>12</td>
            <td><code>address_filtered</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames filtered by address filter (allowlist
or denylist).</p>

</td>
        </tr><tr id="MacCounters.retries">
            <td>13</td>
            <td><code>retries</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of retransmission attempts.
TX only.</p>

</td>
        </tr><tr id="MacCounters.direct_max_retry_expiry">
            <td>14</td>
            <td><code>direct_max_retry_expiry</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of expired retransmission retries for direct message.
TX only.</p>

</td>
        </tr><tr id="MacCounters.indirect_max_retry_expiry">
            <td>15</td>
            <td><code>indirect_max_retry_expiry</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of expired retransmission retries for indirect message
TX only.</p>

</td>
        </tr><tr id="MacCounters.dest_addr_filtered">
            <td>16</td>
            <td><code>dest_addr_filtered</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received frames filtered by destination check.
RX only.</p>

</td>
        </tr><tr id="MacCounters.duplicated">
            <td>17</td>
            <td><code>duplicated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received duplicated frames.
RX only.</p>

</td>
        </tr><tr id="MacCounters.err_no_frame">
            <td>18</td>
            <td><code>err_no_frame</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received frames with no or malformed content.
RX only.</p>

</td>
        </tr><tr id="MacCounters.err_unknown_neighbor">
            <td>19</td>
            <td><code>err_unknown_neighbor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received frames from unknown neighbor.
RX only.</p>

</td>
        </tr><tr id="MacCounters.err_invalid_src_addr">
            <td>20</td>
            <td><code>err_invalid_src_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received frames whose source address is invalid.
RX only.</p>

</td>
        </tr><tr id="MacCounters.err_sec">
            <td>21</td>
            <td><code>err_sec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received frames with security error.
RX only.</p>

</td>
        </tr><tr id="MacCounters.err_fcs">
            <td>22</td>
            <td><code>err_fcs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of received frames with FCS error.
RX only.</p>

</td>
        </tr><tr id="MacCounters.err_cca">
            <td>23</td>
            <td><code>err_cca</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of CCA failures.
TX only.</p>

</td>
        </tr><tr id="MacCounters.err_abort">
            <td>24</td>
            <td><code>err_abort</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frame transmission failures due to abort error.
TX only.</p>

</td>
        </tr><tr id="MacCounters.err_busy_channel">
            <td>25</td>
            <td><code>err_busy_channel</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames that were dropped due to a busy channel.
TX only.</p>

</td>
        </tr><tr id="MacCounters.err_other">
            <td>26</td>
            <td><code>err_other</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames that encountered some other error.</p>

</td>
        </tr></table>

### NetworkScanParameters  {#NetworkScanParameters data-text="NetworkScanParameters"}


*Defined in [fuchsia.lowpan.device/network_scanner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/network_scanner.fidl;l=23)*

<p>Describes the parameters of a network scan.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NetworkScanParameters.channels">
            <td>1</td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint16&gt;[100]</code>
            </td>
            <td><p>Subset of channels to scan.</p>
<p>If unspecified, all channels will be scanned.</p>

</td>
        </tr><tr id="NetworkScanParameters.tx_power_dbm">
            <td>2</td>
            <td><code>tx_power_dbm</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Transmit power (in dBm to the antenna) for transmitting
beacon requests.</p>
<p>Note that hardware limitations may cause the actual
used transmit power to differ from what is specified.
In that case the used transmit power will always be
the highest available transmit power that is less than
the specified transmit power. If the desired transmit
power is lower than the lowest transmit power supported
by the hardware, then that will be used instead.</p>

</td>
        </tr></table>

### OnMeshPrefix  {#OnMeshPrefix data-text="OnMeshPrefix"}


*Defined in [fuchsia.lowpan.device/device_route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=26)*

<p>LoWPAN On-Mesh Prefix.</p>
<p>Informed by the Thread 1.1.1 Specification, section 5.13.2.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="OnMeshPrefix.subnet">
            <td>1</td>
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Ipv6Subnet'>Ipv6Subnet</a></code>
            </td>
            <td><p>Subnet to advertise for devices to use on the network. Required.</p>

</td>
        </tr><tr id="OnMeshPrefix.default_route_preference">
            <td>2</td>
            <td><code>default_route_preference</code></td>
            <td>
                <code><a class='link' href='#RoutePreference'>RoutePreference</a></code>
            </td>
            <td><p>If present, indicates that this device is offering a default route
as well as indicating the what preference this default
route should be given relative to other devices offering default
routes. If not present, no default route is advertised.</p>
<p>Based on <code>P_default</code> and <code>P_preference</code> from Section 5.13.2 of the
Thread 1.1.1 Specification.</p>

</td>
        </tr><tr id="OnMeshPrefix.stable">
            <td>3</td>
            <td><code>stable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the route is expected to be available for at least Thread's
<code>MIN_STABLE_LIFETIME</code>; otherwise <code>false</code>. If not present, assumed to
be <code>false</code>.</p>
<p>The Thread specification defines <code>MIN_STABLE_LIFETIME</code> as 168 hours.</p>
<p>Based on <code>P_stable</code> from Section 5.13.2 of the
Thread 1.1.1 Specification.</p>

</td>
        </tr><tr id="OnMeshPrefix.slaac_preferred">
            <td>4</td>
            <td><code>slaac_preferred</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if network devices are allowed to use previously configured
addresses using this prefix. If not present, assumed to be <code>false</code>.</p>
<p>&quot;SLAAC&quot; referrs to StateLess Address Auto Configuration, described in
<a href="https://tools.ietf.org/html/rfc4862">RFC4862</a>.</p>
<p>Based on <code>P_slaac_preferred</code> from Section 5.13.2 of the
Thread 1.1.1 Specification.</p>

</td>
        </tr><tr id="OnMeshPrefix.slaac_valid">
            <td>5</td>
            <td><code>slaac_valid</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if network devices are allowed to autoconfigure addresses using
this prefix. If not present, assumed to be <code>false</code>.</p>
<p>&quot;SLAAC&quot; referrs to StateLess Address Auto Configuration, described in
<a href="https://tools.ietf.org/html/rfc4862">RFC4862</a>.</p>
<p>Based on <code>P_slaac_valid</code> from Section 5.13.2 of the
Thread 1.1.1 Specification.</p>

</td>
        </tr></table>

### Protocols [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Protocols data-text="Protocols"}


*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=43)*

<p>Table of protocol requests that is passed into <code>Lookup.Lookup()</code>
and <code>Driver.GetProtocols()</code>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Protocols.device">
            <td>1</td>
            <td><code>device</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Protocols.device_extra">
            <td>2</td>
            <td><code>device_extra</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceExtra'>DeviceExtra</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Protocols.device_test">
            <td>3</td>
            <td><code>device_test</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.lowpan.test/'>fuchsia.lowpan.test</a>/<a class='link' href='../fuchsia.lowpan.test/#DeviceTest'>DeviceTest</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Protocols.device_route">
            <td>4</td>
            <td><code>device_route</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceRoute'>DeviceRoute</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Protocols.device_route_extra">
            <td>5</td>
            <td><code>device_route_extra</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceRouteExtra'>DeviceRouteExtra</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Protocols.counters">
            <td>6</td>
            <td><code>counters</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Counters'>Counters</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Protocols.thread_legacy_joining">
            <td>7</td>
            <td><code>thread_legacy_joining</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.lowpan.thread/'>fuchsia.lowpan.thread</a>/<a class='link' href='../fuchsia.lowpan.thread/#LegacyJoining'>LegacyJoining</a>&gt;</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Lookup_LookupDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Lookup_LookupDevice_Result data-text="Lookup_LookupDevice_Result"}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=80)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Lookup_LookupDevice_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Lookup_LookupDevice_Response'>Lookup_LookupDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Lookup_LookupDevice_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ServiceError'>ServiceError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ProvisioningMonitor_WatchProgress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ProvisioningMonitor_WatchProgress_Result data-text="ProvisioningMonitor_WatchProgress_Result"}
*Defined in [fuchsia.lowpan.device/provisioning_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/provisioning_monitor.fidl;l=58)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ProvisioningMonitor_WatchProgress_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProvisioningMonitor_WatchProgress_Response'>ProvisioningMonitor_WatchProgress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProvisioningMonitor_WatchProgress_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ProvisionError'>ProvisionError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ProvisioningProgress [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ProvisioningProgress data-text="ProvisioningProgress"}
*Defined in [fuchsia.lowpan.device/provisioning_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/provisioning_monitor.fidl;l=34)*

<p>Indicates the current status of the form/join operation.</p>
<p>Returned by <code>ProvisioningMonitor.WatchProgress()</code>.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ProvisioningProgress.progress">
            <td>1</td>
            <td><code>progress</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Approximate percent complete indication for a user interface.</p>

</td>
        </tr><tr id="ProvisioningProgress.identity">
            <td>2</td>
            <td><code>identity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Identity'>Identity</a></code>
            </td>
            <td><p>The final Identity when the operation has completed successfully.</p>

</td>
        </tr></table>

### Register_RegisterDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Register_RegisterDevice_Result data-text="Register_RegisterDevice_Result"}
*Defined in [fuchsia.lowpan.device/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=123)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Register_RegisterDevice_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Register_RegisterDevice_Response'>Register_RegisterDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Register_RegisterDevice_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ServiceError'>ServiceError</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_EXTERNAL_ROUTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=9">MAX_EXTERNAL_ROUTES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_LOWPAN_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=9">MAX_LOWPAN_DEVICES</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NETWORK_TYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/misc.fidl;l=19">MAX_NETWORK_TYPES</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of distinct network types that a LoWPAN
device can support.</p>
<p>The choice of 16 is an arbitrary upper bound. Most devices will only support one,
and maybe one day a device might support two. Sixteen was chosen because it's
large enough to account for any failure of imagination, yet small enough to not
cause system stability issues.</p>

</td>
        </tr>
    <tr id="MAX_ON_MESH_PREFIXES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/device_route.fidl;l=8">MAX_ON_MESH_PREFIXES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_STREAM_SET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/misc.fidl;l=10">MAX_STREAM_SET_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum number of items that can be returned at one
time by a scan stream.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelIndex">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/misc.fidl;l=22">ChannelIndex</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>Type for describing a channel index.</p>

</td>
        </tr><tr id="InterfaceName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/service.fidl;l=17">InterfaceName</a></td>
            <td>
                <code>string</code>[<code>32</code>]</td>
            <td><p>Type describing the name of the network interface.</p>
<p>Interface names must satisfy the following regular expression:</p>
<pre><code> ^[a-z_][-_.+0-9a-z]{1,31}$
</code></pre>

</td>
        </tr><tr id="JoinerSecret">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.device/misc.fidl;l=25">JoinerSecret</a></td>
            <td>
                <code>vector</code>[<code>32</code>]</td>
            <td><p>Used with <code>DeviceExtra.CommissionNetwork()</code>.</p>

</td>
        </tr></table>

