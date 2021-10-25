<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.netemul.network



## **PROTOCOLS**

## DeviceProxy {#DeviceProxy}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=175)*

<p>Simple interface to serve devices over fidl.</p>


### ServeDevice {#DeviceProxy.ServeDevice}

<p>Fulfills the device request.
The fulfilled requests's protocol is defined by the <code>Endpoint</code>'s <code>EndpointBacking</code>.</p>


#### Request {#DeviceProxy.ServeDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## Endpoint {#Endpoint}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=195)*

<p>Virtual ethernet endpoint.</p>


### GetConfig {#Endpoint.GetConfig}



#### Request {#Endpoint.GetConfig_Request}
&lt;EMPTY&gt;


#### Response {#Endpoint.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#EndpointConfig'>EndpointConfig</a></code>
            </td>
        </tr></table>

### GetDevice {#Endpoint.GetDevice}

<p>Opens a channel with the underlying device protocol.
The resulting <code>DeviceConnection</code> variant is defined by this <code>Endpoint</code>'s <code>EndpointBacking</code>.</p>


#### Request {#Endpoint.GetDevice_Request}
&lt;EMPTY&gt;


#### Response {#Endpoint.GetDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceConnection'>DeviceConnection</a></code>
            </td>
        </tr></table>

### GetName {#Endpoint.GetName}

<p>Gets endpoint name.</p>


#### Request {#Endpoint.GetName_Request}
&lt;EMPTY&gt;


#### Response {#Endpoint.GetName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### GetProxy {#Endpoint.GetProxy}

<p>Gets a proxy to open requests with zircon ethernet device.</p>


#### Request {#Endpoint.GetProxy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>proxy</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceProxy'>DeviceProxy</a>&gt;</code>
            </td>
        </tr></table>



### SetLinkUp {#Endpoint.SetLinkUp}

<p>Sends link up or down signal</p>


#### Request {#Endpoint.SetLinkUp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>up</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Endpoint.SetLinkUp_Response}
&lt;EMPTY&gt;

## EndpointManager {#EndpointManager}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=96)*

<p>Manages virtual endpoints.</p>


### CreateEndpoint {#EndpointManager.CreateEndpoint}

<p>Creates endpoint with given name and config.</p>


#### Request {#EndpointManager.CreateEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[30]</code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#EndpointConfig'>EndpointConfig</a></code>
            </td>
        </tr></table>


#### Response {#EndpointManager.CreateEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>endpoint</code></td>
            <td>
                <code><a class='link' href='#Endpoint'>Endpoint</a>?</code>
            </td>
        </tr></table>

### GetEndpoint {#EndpointManager.GetEndpoint}

<p>Gets a handle to an endpoint.</p>


#### Request {#EndpointManager.GetEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[30]</code>
            </td>
        </tr></table>


#### Response {#EndpointManager.GetEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>endpoint</code></td>
            <td>
                <code><a class='link' href='#Endpoint'>Endpoint</a>?</code>
            </td>
        </tr></table>

### ListEndpoints {#EndpointManager.ListEndpoints}

<p>Lists endpoints by name.</p>


#### Request {#EndpointManager.ListEndpoints_Request}
&lt;EMPTY&gt;


#### Response {#EndpointManager.ListEndpoints_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>endp</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

## FakeEndpoint {#FakeEndpoint}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=118)*

<p>Fake endpoint can be added to a network to snoop or inject packets.</p>


### Read {#FakeEndpoint.Read}

<p>Reads a single frame from the network.</p>
<p>Blocks until new data is available to be read. FakeEndpoint will keep a limited amount of
frames to be read, dropping the oldest ones if the data is not fetched fast enough. The
number of dropped frames since the last call to <code>Read</code> is returned in <code>dropped_frames</code>.</p>
<p>Issuing a second <code>Read</code> request when the first one is still pending will cause the channel
to be closed with <code>ZX_ERR_BAD_STATE</code>.</p>


#### Request {#FakeEndpoint.Read_Request}
&lt;EMPTY&gt;


#### Response {#FakeEndpoint.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>dropped_frames</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Write {#FakeEndpoint.Write}

<p>Writes a frame to the network.</p>


#### Request {#FakeEndpoint.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#FakeEndpoint.Write_Response}
&lt;EMPTY&gt;

## Network {#Network}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=138)*

<p>Virtual network.</p>


### AddDevice {#Network.AddDevice}

<p>Add a device to the network.</p>
<ul>
<li>request <code>port_id</code> the netdevice port ID.</li>
<li>request <code>device</code> the network device to be added.</li>
<li>request <code>interface</code> provides control over the device. The protocol
will be terminated with the epitaph <code>ZX_ERR_WRONG_TYPE</code> if the
device could not be added to the network due to incompatibility,
e.g. if the network is bridged and the device does not support
the same L2 protocol as other devices on the bridge.</li>
</ul>


#### Request {#Network.AddDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a></code>
            </td>
        </tr><tr>
            <td><code>interface</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.net.virtualization/'>fuchsia.net.virtualization</a>/<a class='link' href='../fuchsia.net.virtualization/#Interface'>Interface</a>&gt;</code>
            </td>
        </tr></table>



### AttachEndpoint {#Network.AttachEndpoint}

<p>Attaches endpoint with given name to network.</p>


#### Request {#Network.AttachEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Network.AttachEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### CreateFakeEndpoint {#Network.CreateFakeEndpoint}

<p>Injects a fake endpoint.</p>


#### Request {#Network.CreateFakeEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep</code></td>
            <td>
                <code>request&lt;<a class='link' href='#FakeEndpoint'>FakeEndpoint</a>&gt;</code>
            </td>
        </tr></table>



### GetConfig {#Network.GetConfig}

<p>Gets network configuration.</p>


#### Request {#Network.GetConfig_Request}
&lt;EMPTY&gt;


#### Response {#Network.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#NetworkConfig'>NetworkConfig</a></code>
            </td>
        </tr></table>

### GetName {#Network.GetName}

<p>Gets network name.</p>


#### Request {#Network.GetName_Request}
&lt;EMPTY&gt;


#### Response {#Network.GetName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### RemoveEndpoint {#Network.RemoveEndpoint}

<p>Removes endpoint with given name from network.</p>


#### Request {#Network.RemoveEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Network.RemoveEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetConfig {#Network.SetConfig}

<p>Updates network configuration.</p>


#### Request {#Network.SetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#NetworkConfig'>NetworkConfig</a></code>
            </td>
        </tr></table>


#### Response {#Network.SetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## NetworkContext {#NetworkContext}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=246)*

<p>Main entry point to manage virtual networks and endpoints.</p>


### GetEndpointManager {#NetworkContext.GetEndpointManager}



#### Request {#NetworkContext.GetEndpointManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>endp_manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EndpointManager'>EndpointManager</a>&gt;</code>
            </td>
        </tr></table>



### GetNetworkManager {#NetworkContext.GetNetworkManager}



#### Request {#NetworkContext.GetNetworkManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>net_manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='#NetworkManager'>NetworkManager</a>&gt;</code>
            </td>
        </tr></table>



### Setup {#NetworkContext.Setup}

<p>Creates a collection of networks described by <code>networks</code>.
<code>status</code> is <code>ZX_OK</code> for success
<code>setup_handle</code> is a resource that references and maintains the lifecycle of
the created networks and endpoints.</p>


#### Request {#NetworkContext.Setup_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>networks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NetworkSetup'>NetworkSetup</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#NetworkContext.Setup_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>setup_handle</code></td>
            <td>
                <code><a class='link' href='#SetupHandle'>SetupHandle</a>?</code>
            </td>
        </tr></table>

## NetworkManager {#NetworkManager}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=54)*

<p>Manages virtual networks.</p>


### CreateNetwork {#NetworkManager.CreateNetwork}

<p>Creates a new network with given name and config.</p>


#### Request {#NetworkManager.CreateNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#NetworkConfig'>NetworkConfig</a></code>
            </td>
        </tr></table>


#### Response {#NetworkManager.CreateNetwork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>net</code></td>
            <td>
                <code><a class='link' href='#Network'>Network</a>?</code>
            </td>
        </tr></table>

### GetNetwork {#NetworkManager.GetNetwork}

<p>Gets a handle to a network.</p>


#### Request {#NetworkManager.GetNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#NetworkManager.GetNetwork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>net</code></td>
            <td>
                <code><a class='link' href='#Network'>Network</a>?</code>
            </td>
        </tr></table>

### ListNetworks {#NetworkManager.ListNetworks}

<p>Lists emulated networks by name.</p>


#### Request {#NetworkManager.ListNetworks_Request}
&lt;EMPTY&gt;


#### Response {#NetworkManager.ListNetworks_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nets</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

## SetupHandle {#SetupHandle}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=242)*

<p>Handle returned when using NetworkContext.Setup for quick network configuration.
Networks and endpoints created by Setup are tied to the lifecycle of the SetupHandle's channel.</p>




## **STRUCTS**

### EndpointConfig  {#EndpointConfig data-text="EndpointConfig"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=85)*

<p>Configuration used to create an endpoint.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EndpointConfig.mtu">
            <td><code>mtu</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Fake ethernet mtu.</p>

</td>
            <td>No default</td>
        </tr><tr id="EndpointConfig.mac">
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a>?</code>
            </td>
            <td><p>Fake ethernet mac address, if not provided will be set to randomized local mac,
using endpoint name as seed.</p>

</td>
            <td>No default</td>
        </tr><tr id="EndpointConfig.backing">
            <td><code>backing</code></td>
            <td>
                <code><a class='link' href='#EndpointBacking'>EndpointBacking</a></code>
            </td>
            <td><p>Backing type of emulated endpoint.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### EndpointSetup  {#EndpointSetup data-text="EndpointSetup"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=230)*

<p>Convenience struct for creating endpoints along with network setup.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EndpointSetup.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Endpoint name, must be unique in network context.</p>

</td>
            <td>No default</td>
        </tr><tr id="EndpointSetup.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#EndpointConfig'>EndpointConfig</a>?</code>
            </td>
            <td><p>Optional endpoint config, if not provided defaults will be used.
Default values are: mtu = 1500, backing = ETHERTAP, mac = randomized.</p>

</td>
            <td>No default</td>
        </tr><tr id="EndpointSetup.link_up">
            <td><code>link_up</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Start endpoint with link status up.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### LatencyConfig  {#LatencyConfig data-text="LatencyConfig"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=20)*

<p>Provides emulated latency configuration.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LatencyConfig.average">
            <td><code>average</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Average latency, in ms.</p>

</td>
            <td>No default</td>
        </tr><tr id="LatencyConfig.std_dev">
            <td><code>std_dev</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Latency standard deviation, in ms.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### NetworkSetup  {#NetworkSetup data-text="NetworkSetup"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=220)*

<p>Convenience struct for creating entire network setups.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetworkSetup.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Network name, must be unique in network context.</p>

</td>
            <td>No default</td>
        </tr><tr id="NetworkSetup.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#NetworkConfig'>NetworkConfig</a></code>
            </td>
            <td><p>NetworkConfig to use when creating network.</p>

</td>
            <td>No default</td>
        </tr><tr id="NetworkSetup.endpoints">
            <td><code>endpoints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EndpointSetup'>EndpointSetup</a>&gt;</code>
            </td>
            <td><p>Collection of endpoints to create and attach to network.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ReorderConfig  {#ReorderConfig data-text="ReorderConfig"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=35)*

<p>Provides emulated packet reordering configuration.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReorderConfig.store_buff">
            <td><code>store_buff</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size of buffer, in packets, to store and forward with randomized order.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReorderConfig.tick">
            <td><code>tick</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Tick/deadline in ms to empty buffer, regardless of full state.
0 will cause buffer to flush only when full (dangerous).</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EndpointBacking [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EndpointBacking}
Type: <code>uint32</code>

*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=76)*

<p>Backing of an emulated endpoint.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EndpointBacking.ETHERTAP">
            <td><code>ETHERTAP</code></td>
            <td><code>1</code></td>
            <td><p>Endpoint backed by ethertap device.</p>

</td>
        </tr><tr id="EndpointBacking.NETWORK_DEVICE">
            <td><code>NETWORK_DEVICE</code></td>
            <td><code>2</code></td>
            <td><p>Endpoint backed by a network-tun device.
The created <code>fuchsia.hardware.network.Device</code> always acts as a virtual ethernet device.</p>

</td>
        </tr></table>



## **TABLES**

### NetworkConfig  {#NetworkConfig data-text="NetworkConfig"}


*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=44)*

<p>Used to configure a network with emulated adversity conditions.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NetworkConfig.latency">
            <td>1</td>
            <td><code>latency</code></td>
            <td>
                <code><a class='link' href='#LatencyConfig'>LatencyConfig</a></code>
            </td>
            <td><p>Latency configuration.</p>

</td>
        </tr><tr id="NetworkConfig.packet_loss">
            <td>2</td>
            <td><code>packet_loss</code></td>
            <td>
                <code><a class='link' href='#LossConfig'>LossConfig</a></code>
            </td>
            <td><p>Packet loss configuration.</p>

</td>
        </tr><tr id="NetworkConfig.reorder">
            <td>3</td>
            <td><code>reorder</code></td>
            <td>
                <code><a class='link' href='#ReorderConfig'>ReorderConfig</a></code>
            </td>
            <td><p>Packet reordering configuration.</p>

</td>
        </tr></table>



## **UNIONS**

### DeviceConnection [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DeviceConnection data-text="DeviceConnection"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=184)*

<p>A connection to an endpoint's underlying protocol.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DeviceConnection.ethernet">
            <td>1</td>
            <td><code>ethernet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#Device'>Device</a></code>
            </td>
            <td><p>Set if the endpoint's backing is <code>ETHERTAP</code>.</p>

</td>
        </tr><tr id="DeviceConnection.network_device">
            <td>2</td>
            <td><code>network_device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#DeviceInstance'>DeviceInstance</a></code>
            </td>
            <td><p>Set if the endpoint's backing is <code>NETWORK_DEVICE</code>.</p>

</td>
        </tr></table>

### LossConfig [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LossConfig data-text="LossConfig"}
*Defined in [fuchsia.netemul.network/network.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=29)*

<p>Provides emulated packet loss configuration.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="LossConfig.random_rate">
            <td>1</td>
            <td><code>random_rate</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Rate of packet loss expressed as independent drop probability [0-100].</p>

</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="PORT_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/network.fidl;l=17">PORT_ID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The port identifier used when creating <a class='link' href='#EndpointBacking.NETWORK_DEVICE'>EndpointBacking.NETWORK_DEVICE</a>
endpoints.</p>

</td>
        </tr>
    
</table>



