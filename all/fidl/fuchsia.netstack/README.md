[TOC]

# fuchsia.netstack


## **PROTOCOLS**

## Netstack {#Netstack}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=134)*


### AddEthernetDevice {#fuchsia.netstack/Netstack.AddEthernetDevice}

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

### BridgeInterfaces {#fuchsia.netstack/Netstack.BridgeInterfaces}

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

### GetDhcpClient {#fuchsia.netstack/Netstack.GetDhcpClient}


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

### GetInterfaces {#fuchsia.netstack/Netstack.GetInterfaces}

<p>Returns the list of registered network interfaces.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interfaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NetInterface'>NetInterface</a>&gt;</code>
            </td>
        </tr></table>

### GetInterfaces2 {#fuchsia.netstack/Netstack.GetInterfaces2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interfaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NetInterface2'>NetInterface2</a>&gt;</code>
            </td>
        </tr></table>

### GetRouteTable {#fuchsia.netstack/Netstack.GetRouteTable}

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

### GetRouteTable2 {#fuchsia.netstack/Netstack.GetRouteTable2}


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
                <code>vector&lt;<a class='link' href='#RouteTableEntry2'>RouteTableEntry2</a>&gt;</code>
            </td>
        </tr></table>

### OnInterfacesChanged {#fuchsia.netstack/Netstack.OnInterfacesChanged}

<p>Emitted when an interface is added or removed, or when an interface's properties changed.</p>
<p>Synthetically emitted when the protocol request is bound.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interfaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NetInterface'>NetInterface</a>&gt;</code>
            </td>
        </tr></table>

### RemoveInterfaceAddress {#fuchsia.netstack/Netstack.RemoveInterfaceAddress}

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

### SetInterfaceAddress {#fuchsia.netstack/Netstack.SetInterfaceAddress}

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

### SetInterfaceMetric {#fuchsia.netstack/Netstack.SetInterfaceMetric}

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

### SetInterfaceStatus {#fuchsia.netstack/Netstack.SetInterfaceStatus}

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



### StartRouteTableTransaction {#fuchsia.netstack/Netstack.StartRouteTableTransaction}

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
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=183)*


### AddRoute {#fuchsia.netstack/RouteTableTransaction.AddRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RouteTableEntry2'>RouteTableEntry2</a></code>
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

### DelRoute {#fuchsia.netstack/RouteTableTransaction.DelRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RouteTableEntry2'>RouteTableEntry2</a></code>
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
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=33)*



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
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=28)*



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

### NetInterface {#NetInterface}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=52)*

<p>https://linux.die.net/man/7/netdevice</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetInterface.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#Flags'>Flags</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface.features">
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#Features'>Features</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface.configuration">
            <td><code>configuration</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#interface_name'>interface_name</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>addr is one of the interface's IPv4 addresses, even if the interface
holds multiple. No guarantees are made about which address is used when
an interface has multiple IPv4 addresses.</p>
<p>If the interface does not have an IPv4 address, addr is the unspecified
IPv4 address (0.0.0.0).</p>
</td>
            <td>No default</td>
        </tr><tr id="NetInterface.netmask">
            <td><code>netmask</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>netmask is addr's corresponding network mask.</p>
<p>If the interface does not have an IPv4 address, netmask is the 0 netmask
(0.0.0.0).</p>
</td>
            <td>No default</td>
        </tr><tr id="NetInterface.broadaddr">
            <td><code>broadaddr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>netmask is addr's corresponding network's broadcast address.</p>
<p>If the interface does not have an IPv4 address, broadaddr is the
unspecified IPv4 address (0.0.0.0).</p>
</td>
            <td>No default</td>
        </tr><tr id="NetInterface.ipv6addrs">
            <td><code>ipv6addrs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface.hwaddr">
            <td><code>hwaddr</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NetInterface2 {#NetInterface2}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=82)*

<p>New version that includes a metric value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetInterface2.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#Flags'>Flags</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.features">
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#Features'>Features</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.configuration">
            <td><code>configuration</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#interface_name'>interface_name</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>addr is one of the interface's IPv4 addresses, even if the interface
holds multiple. No guarantees are made about which address is used when
an interface has multiple IPv4 addresses.</p>
<p>If the interface does not have an IPv4 address, addr is the unspecified
IPv4 address (0.0.0.0).</p>
</td>
            <td>No default</td>
        </tr><tr id="NetInterface2.netmask">
            <td><code>netmask</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>netmask is addr's corresponding network mask.</p>
<p>If the interface does not have an IPv4 address, netmask is the 0 netmask
(0.0.0.0).</p>
</td>
            <td>No default</td>
        </tr><tr id="NetInterface2.broadaddr">
            <td><code>broadaddr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>netmask is addr's corresponding network's broadcast address.</p>
<p>If the interface does not have an IPv4 address, broadaddr is the
unspecified IPv4 address (0.0.0.0).</p>
</td>
            <td>No default</td>
        </tr><tr id="NetInterface2.ipv6addrs">
            <td><code>ipv6addrs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetInterface2.hwaddr">
            <td><code>hwaddr</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Netstack_AddEthernetDevice_Response {#Netstack_AddEthernetDevice_Response}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=162)*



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
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=167)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RouteTableEntry {#RouteTableEntry}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=110)*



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
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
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
        </tr>
</table>

### RouteTableEntry2 {#RouteTableEntry2}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=120)*

<p>New version that includes a metric value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RouteTableEntry2.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry2.netmask">
            <td><code>netmask</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry2.gateway">
            <td><code>gateway</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry2.nicid">
            <td><code>nicid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RouteTableEntry2.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SocketAddress {#SocketAddress}
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=128)*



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

### Protocol {#Protocol}
Type: <code>uint32</code>

*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Protocol.UNSPECIFIED">
            <td><code>UNSPECIFIED</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Protocol.UDP">
            <td><code>UDP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Protocol.TCP">
            <td><code>TCP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### Status {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=19)*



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
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=162)*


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
*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=167)*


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



## **BITS**

### Flags {#Flags}
Type: <code>uint32</code>

*Defined in [fuchsia.netstack/netstack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.netstack/netstack.fidl;l=44)*

<p>Flags describe an interface's runtime configuration.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Flags.UP">
            <td>UP</td>
            <td>1</td>
            <td><p>Set if the interface is up.</p>
</td>
        </tr><tr id="Flags.DHCP">
            <td>DHCP</td>
            <td>2</td>
            <td></td>
        </tr></table>





