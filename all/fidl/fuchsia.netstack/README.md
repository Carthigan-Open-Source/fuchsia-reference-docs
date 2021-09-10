<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.netstack



## **PROTOCOLS**

## Netstack {#Netstack}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=49)*



### AddEthernetDevice {#Netstack.AddEthernetDevice}

<p>Adds a new interface backed by the given ethernet device.</p>


#### Request {#Netstack.AddEthernetDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>topological_path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>interface_config</code></td>
            <td>
                <code><a class='link' href='#InterfaceConfig'>InterfaceConfig</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#Device'>Device</a></code>
            </td>
        </tr></table>


#### Response {#Netstack.AddEthernetDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Netstack_AddEthernetDevice_Result'>Netstack_AddEthernetDevice_Result</a></code>
            </td>
        </tr></table>

### BridgeInterfaces {#Netstack.BridgeInterfaces}

<p>Creates a bridge and returns the newly created nicid or an
error if the creation fails.</p>


#### Request {#Netstack.BridgeInterfaces_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>


#### Response {#Netstack.BridgeInterfaces_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NetErr'>NetErr</a></code>
            </td>
        </tr><tr>
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetDhcpClient {#Netstack.GetDhcpClient}

<p>Connects to a DHCP client.</p>
<ul>
<li>request <code>nicid</code> the interface on which the target client is running.</li>
<li>request <code>request</code> grants control over the client.</li>
</ul>


#### Request {#Netstack.GetDhcpClient_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>client</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.net.dhcp/'>fuchsia.net.dhcp</a>/<a class='link' href='../fuchsia.net.dhcp/#Client'>Client</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Netstack.GetDhcpClient_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Netstack_GetDhcpClient_Result'>Netstack_GetDhcpClient_Result</a></code>
            </td>
        </tr></table>

### GetRouteTable {#Netstack.GetRouteTable}

<p>Returns current route table.</p>


#### Request {#Netstack.GetRouteTable_Request}
&lt;EMPTY&gt;


#### Response {#Netstack.GetRouteTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rt</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RouteTableEntry'>RouteTableEntry</a>&gt;</code>
            </td>
        </tr></table>

### RemoveInterfaceAddress {#Netstack.RemoveInterfaceAddress}

<p>Removes the address for the interface with the given nicid.
Masks off addr.PrefixLen bits from addr.Addr to set the subnet.</p>
<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces.admin/Control.RemoveAddress</p>

#### Request {#Netstack.RemoveInterfaceAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
        </tr><tr>
            <td><code>prefix_len</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Netstack.RemoveInterfaceAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NetErr'>NetErr</a></code>
            </td>
        </tr></table>

### SetInterfaceAddress {#Netstack.SetInterfaceAddress}

<p>Sets the address for the interface with the given nicid.
Masks off addr.PrefixLen bits from addr.Addr to set the subnet.</p>
<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces.admin/Control.AddAddress</p>

#### Request {#Netstack.SetInterfaceAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
        </tr><tr>
            <td><code>prefix_len</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Netstack.SetInterfaceAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NetErr'>NetErr</a></code>
            </td>
        </tr></table>

### SetInterfaceMetric {#Netstack.SetInterfaceMetric}

<p>Sets the route metric for the interface with the given nicid.</p>


#### Request {#Netstack.SetInterfaceMetric_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Netstack.SetInterfaceMetric_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NetErr'>NetErr</a></code>
            </td>
        </tr></table>

### SetInterfaceStatus {#Netstack.SetInterfaceStatus}

<p>Sets the status (up or down) for the interface with the given nicid.</p>


#### Request {#Netstack.SetInterfaceStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### StartRouteTableTransaction {#Netstack.StartRouteTableTransaction}

<p>Begin a route transaction to synchronize updates to the route table.</p>
<p>Returns <code>ZX_OK</code> if a transaction can be started; <code>ZX_ERR_SHOULD_WAIT</code> if a transaction is
currently in progress.</p>


#### Request {#Netstack.StartRouteTableTransaction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route_table_transaction</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RouteTableTransaction'>RouteTableTransaction</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Netstack.StartRouteTableTransaction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## RouteTableTransaction {#RouteTableTransaction}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=133)*



### AddRoute {#RouteTableTransaction.AddRoute}



#### Request {#RouteTableTransaction.AddRoute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RouteTableEntry'>RouteTableEntry</a></code>
            </td>
        </tr></table>


#### Response {#RouteTableTransaction.AddRoute_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DelRoute {#RouteTableTransaction.DelRoute}



#### Request {#RouteTableTransaction.DelRoute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RouteTableEntry'>RouteTableEntry</a></code>
            </td>
        </tr></table>


#### Response {#RouteTableTransaction.DelRoute_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### InterfaceConfig  {#InterfaceConfig data-text="InterfaceConfig"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InterfaceConfig.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InterfaceConfig.filepath">
            <td><code>filepath</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>An unstable file path corresponding to the interface. Used in watching the creation
and destruction of the interface, or in accessing the interface using netdump.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceConfig.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NetErr  {#NetErr data-text="NetErr"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetErr.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NetErr.message">
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Netstack_AddEthernetDevice_Response  {#Netstack_AddEthernetDevice_Response data-text="Netstack_AddEthernetDevice_Response"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=105)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Netstack_AddEthernetDevice_Response.nicid">
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Netstack_GetDhcpClient_Response  {#Netstack_GetDhcpClient_Response data-text="Netstack_GetDhcpClient_Response"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=119)*




&lt;EMPTY&gt;

### RouteTableEntry  {#RouteTableEntry data-text="RouteTableEntry"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RouteTableEntry.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.gateway">
            <td><code>gateway</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.nicid">
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SocketAddress  {#SocketAddress data-text="SocketAddress"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SocketAddress.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SocketAddress.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Status.UNKNOWN_ERROR">
            <td><code>UNKNOWN_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Status.DNS_ERROR">
            <td><code>DNS_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Status.PARSE_ERROR">
            <td><code>PARSE_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Status.IPV4_ONLY">
            <td><code>IPV4_ONLY</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Status.UNKNOWN_INTERFACE">
            <td><code>UNKNOWN_INTERFACE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Netstack_AddEthernetDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Netstack_AddEthernetDevice_Result data-text="Netstack_AddEthernetDevice_Result"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Netstack_AddEthernetDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Netstack_AddEthernetDevice_Response'>Netstack_AddEthernetDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Netstack_AddEthernetDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Netstack_GetDhcpClient_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Netstack_GetDhcpClient_Result data-text="Netstack_GetDhcpClient_Result"}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=119)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Netstack_GetDhcpClient_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Netstack_GetDhcpClient_Response'>Netstack_GetDhcpClient_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Netstack_GetDhcpClient_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







