[TOC]

# fuchsia.netstack


## **PROTOCOLS**

## Netstack {#Netstack}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=51)*


### AddEthernetDevice {#Netstack.AddEthernetDevice}

<p>Adds a new interface backed by the given ethernet device.</p>

#### Request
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


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nicids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>


#### Response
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


#### Request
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


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

#### Request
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


#### Response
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

#### Request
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


#### Response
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

#### Request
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


#### Response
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

#### Request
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route_table_transaction</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RouteTableTransaction'>RouteTableTransaction</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## RouteTableTransaction {#RouteTableTransaction}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=89)*


### AddRoute {#RouteTableTransaction.AddRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RouteTableEntry'>RouteTableEntry</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DelRoute {#RouteTableTransaction.DelRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RouteTableEntry'>RouteTableEntry</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### InterfaceConfig {#InterfaceConfig}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InterfaceConfig.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#interface_name'>interface_name</a></code>
            </td>
            <td></td>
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
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NetErr {#NetErr}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetErr.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetErr.message">
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Netstack_AddEthernetDevice_Response {#Netstack_AddEthernetDevice_Response}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Netstack_AddEthernetDevice_Response.nicid">
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Netstack_GetDhcpClient_Response {#Netstack_GetDhcpClient_Response}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=79)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RouteTableEntry {#RouteTableEntry}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RouteTableEntry.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.netmask">
            <td><code>netmask</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.gateway">
            <td><code>gateway</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.nicid">
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SocketAddress {#SocketAddress}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SocketAddress.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SocketAddress.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Status {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Status.UNKNOWN_ERROR">
            <td><code>UNKNOWN_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Status.DNS_ERROR">
            <td><code>DNS_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Status.PARSE_ERROR">
            <td><code>PARSE_ERROR</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="Status.IPV4_ONLY">
            <td><code>IPV4_ONLY</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="Status.UNKNOWN_INTERFACE">
            <td><code>UNKNOWN_INTERFACE</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Netstack_AddEthernetDevice_Result {#Netstack_AddEthernetDevice_Result}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=74)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Netstack_AddEthernetDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Netstack_AddEthernetDevice_Response'>Netstack_AddEthernetDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Netstack_AddEthernetDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Netstack_GetDhcpClient_Result {#Netstack_GetDhcpClient_Result}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.netstack/netstack.fidl;l=79)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Netstack_GetDhcpClient_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Netstack_GetDhcpClient_Response'>Netstack_GetDhcpClient_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Netstack_GetDhcpClient_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







