<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.stack



## **PROTOCOLS**

## Log {#Log}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=266)*



### SetLogPackets {#Log.SetLogPackets}

<p>Dynamically set packet logging.</p>


#### Request {#Log.SetLogPackets_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Log.SetLogPackets_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Stack {#Stack}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=142)*



### AddEthernetInterface {#Stack.AddEthernetInterface}

<p>Add an Ethernet interface to the network stack. On success, returns the identifier assigned
by the stack for use in subsequent calls.</p>


#### Request {#Stack.AddEthernetInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>topological_path</code></td>
            <td>
                <code><a class='link' href='#device_path'>device_path</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#Device'>Device</a></code>
            </td>
        </tr></table>


#### Response {#Stack.AddEthernetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_AddEthernetInterface_Result'>Stack_AddEthernetInterface_Result</a></code>
            </td>
        </tr></table>

### AddForwardingEntry {#Stack.AddForwardingEntry}

<p>Add a new entry to the forwarding table.</p>
<p>If the table already contains an entry with the same subnet and destination, an already
exists error is returned.</p>


#### Request {#Stack.AddForwardingEntry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entry</code></td>
            <td>
                <code><a class='link' href='#ForwardingEntry'>ForwardingEntry</a></code>
            </td>
        </tr></table>


#### Response {#Stack.AddForwardingEntry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_AddForwardingEntry_Result'>Stack_AddForwardingEntry_Result</a></code>
            </td>
        </tr></table>

### AddInterface {#Stack.AddInterface}

<p>Add a new interface to the network stack backed by the provided <code>DeviceDefinition</code>. On
success, returns the identifier assigned by the stack for use in subsequent calls.</p>


#### Request {#Stack.AddInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#InterfaceConfig'>InterfaceConfig</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceDefinition'>DeviceDefinition</a></code>
            </td>
        </tr></table>


#### Response {#Stack.AddInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_AddInterface_Result'>Stack_AddInterface_Result</a></code>
            </td>
        </tr></table>

### AddInterfaceAddress {#Stack.AddInterfaceAddress}

<p>Add an address to the interface. If the interface already has an address of a given type that
does not allow duplicates, this method will return an error.</p>


#### Request {#Stack.AddInterfaceAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
        </tr></table>


#### Response {#Stack.AddInterfaceAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_AddInterfaceAddress_Result'>Stack_AddInterfaceAddress_Result</a></code>
            </td>
        </tr></table>

### DelEthernetInterface {#Stack.DelEthernetInterface}

<p>Remove an Ethernet interface from the network stack.</p>


#### Request {#Stack.DelEthernetInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Stack.DelEthernetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_DelEthernetInterface_Result'>Stack_DelEthernetInterface_Result</a></code>
            </td>
        </tr></table>

### DelForwardingEntry {#Stack.DelForwardingEntry}

<p>Removes the forwarding entry with the given subnet. This will not affect any overlapping
subnets (superset or subset) so the subnet must exactly match an entry in the forwarding
table. If no entry for the subnet exists, an error is returned.</p>


#### Request {#Stack.DelForwardingEntry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
        </tr></table>


#### Response {#Stack.DelForwardingEntry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_DelForwardingEntry_Result'>Stack_DelForwardingEntry_Result</a></code>
            </td>
        </tr></table>

### DelInterfaceAddress {#Stack.DelInterfaceAddress}

<p>Remove the address from the interface. If the address is not assigned to the interface, an
error is returned.</p>


#### Request {#Stack.DelInterfaceAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
        </tr></table>


#### Response {#Stack.DelInterfaceAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_DelInterfaceAddress_Result'>Stack_DelInterfaceAddress_Result</a></code>
            </td>
        </tr></table>

### DisableInterface {#Stack.DisableInterface}

<p>Disable the interface. The stack will no longer process packets after this call.</p>


#### Request {#Stack.DisableInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Stack.DisableInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_DisableInterface_Result'>Stack_DisableInterface_Result</a></code>
            </td>
        </tr></table>

### DisableIpForwarding {#Stack.DisableIpForwarding}

<p>Disable IP Forwarding for all interfaces and IP versions.</p>


#### Request {#Stack.DisableIpForwarding_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Stack.DisableIpForwarding_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DisablePacketFilter {#Stack.DisablePacketFilter}

<p>Disable the packet filter on a specific interface.</p>


#### Request {#Stack.DisablePacketFilter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Stack.DisablePacketFilter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_DisablePacketFilter_Result'>Stack_DisablePacketFilter_Result</a></code>
            </td>
        </tr></table>

### EnableInterface {#Stack.EnableInterface}

<p>Enable the interface. Packets may be processed by the stack after this call is processed.</p>


#### Request {#Stack.EnableInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Stack.EnableInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_EnableInterface_Result'>Stack_EnableInterface_Result</a></code>
            </td>
        </tr></table>

### EnableIpForwarding {#Stack.EnableIpForwarding}

<p>Enable IP Forwarding for all interfaces and IP versions.</p>


#### Request {#Stack.EnableIpForwarding_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Stack.EnableIpForwarding_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EnablePacketFilter {#Stack.EnablePacketFilter}

<p>Enable the packet filter on a specific interface.</p>


#### Request {#Stack.EnablePacketFilter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Stack.EnablePacketFilter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_EnablePacketFilter_Result'>Stack_EnablePacketFilter_Result</a></code>
            </td>
        </tr></table>

### GetDnsServerWatcher {#Stack.GetDnsServerWatcher}

<p>Get a <a class='link' href='../fuchsia.net.name/'>fuchsia.net.name</a>/<a class='link' href='../fuchsia.net.name/#DnsServerWatcher'>DnsServerWatcher</a>.</p>


#### Request {#Stack.GetDnsServerWatcher_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.net.name/'>fuchsia.net.name</a>/<a class='link' href='../fuchsia.net.name/#DnsServerWatcher'>DnsServerWatcher</a>&gt;</code>
            </td>
        </tr></table>



### GetForwardingTable {#Stack.GetForwardingTable}

<p>List all the entries in the forwarding table for the network stack.</p>


#### Request {#Stack.GetForwardingTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Stack.GetForwardingTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>table</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ForwardingEntry'>ForwardingEntry</a>&gt;</code>
            </td>
        </tr></table>

### GetInterfaceInfo {#Stack.GetInterfaceInfo}

<p>Retrieve info about a specific interface.</p>
<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces/Watcher</p>

#### Request {#Stack.GetInterfaceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Stack.GetInterfaceInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_GetInterfaceInfo_Result'>Stack_GetInterfaceInfo_Result</a></code>
            </td>
        </tr></table>

### GetInterfaceIpForwarding {#Stack.GetInterfaceIpForwarding}

<p>Returns the IP forwarding state for an interface.</p>


#### Request {#Stack.GetInterfaceIpForwarding_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>ip_version</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpVersion'>IpVersion</a></code>
            </td>
        </tr></table>


#### Response {#Stack.GetInterfaceIpForwarding_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_GetInterfaceIpForwarding_Result'>Stack_GetInterfaceIpForwarding_Result</a></code>
            </td>
        </tr></table>

### ListInterfaces {#Stack.ListInterfaces}

<p>List all the interfaces available in the network stack.</p>
<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces/Watcher</p>

#### Request {#Stack.ListInterfaces_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Stack.ListInterfaces_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ifs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InterfaceInfo'>InterfaceInfo</a>&gt;[255]</code>
            </td>
        </tr></table>

### SetInterfaceIpForwarding {#Stack.SetInterfaceIpForwarding}

<p>Sets the IP forwarding state for an interface.</p>


#### Request {#Stack.SetInterfaceIpForwarding_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>ip_version</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpVersion'>IpVersion</a></code>
            </td>
        </tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Stack.SetInterfaceIpForwarding_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Stack_SetInterfaceIpForwarding_Result'>Stack_SetInterfaceIpForwarding_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### EthernetDeviceDefinition [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EthernetDeviceDefinition data-text="EthernetDeviceDefinition"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=111)*

<p>An Ethernet device.
The provided <code>network_device</code> is expected to support <code>Ethernet</code> frames.
Its MAC address and MAC filtering is controlled by the provided <code>mac</code> channel.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EthernetDeviceDefinition.network_device">
            <td><code>network_device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a></code>
            </td>
            <td><p>The connection to the device's data plane.</p>

</td>
            <td>No default</td>
        </tr><tr id="EthernetDeviceDefinition.mac">
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a></code>
            </td>
            <td><p>The connection to the device's addressing control plane.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ForwardingEntry  {#ForwardingEntry data-text="ForwardingEntry"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=89)*

<p>An entry in the forwarding table for the network stack.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ForwardingEntry.subnet">
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
            <td><p>The subnet is the key for the entry in the table.</p>

</td>
            <td>No default</td>
        </tr><tr id="ForwardingEntry.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='#ForwardingDestination'>ForwardingDestination</a></code>
            </td>
            <td><p>The destination that will receive the forwarded packet.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InterfaceInfo  {#InterfaceInfo data-text="InterfaceInfo"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=35)*

<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces/Watcher</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InterfaceInfo.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td><p>An opaque identifier for the interface, assigned by the stack.
This identifier will never be 0, and will not be reused even if the device is removed and
subsequently re-added. It is not stable across netstack instances.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceInfo.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#InterfaceProperties'>InterfaceProperties</a></code>
            </td>
            <td><p>All info of an interface except the interface name.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InterfaceProperties  {#InterfaceProperties data-text="InterfaceProperties"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=47)*

<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces/Watcher</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InterfaceProperties.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td><p>Human-readable name of the interface. eg. eth001, wlanx35.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.topopath">
            <td><code>topopath</code></td>
            <td>
                <code><a class='link' href='#device_path'>device_path</a></code>
            </td>
            <td><p>The topological path to the device, representing a stable identifier for the interface
hardware.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.filepath">
            <td><code>filepath</code></td>
            <td>
                <code><a class='link' href='#device_path'>device_path</a></code>
            </td>
            <td><p>An unstable file path corresponding to the interface. Used in watching the creation
and destruction of the interface, or in accessing the interface using netdump.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.mac">
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#MacAddress'>MacAddress</a>?</code>
            </td>
            <td><p>The MAC address of the interface, if available.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.mtu">
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum transmission unit for the interface in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.features">
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#Features'>Features</a></code>
            </td>
            <td><p>The features present on the interface.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.administrative_status">
            <td><code>administrative_status</code></td>
            <td>
                <code><a class='link' href='#AdministrativeStatus'>AdministrativeStatus</a></code>
            </td>
            <td><p>The administrative status of the interface.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.physical_status">
            <td><code>physical_status</code></td>
            <td>
                <code><a class='link' href='#PhysicalStatus'>PhysicalStatus</a></code>
            </td>
            <td><p>The physical link status of the interface.</p>

</td>
            <td>No default</td>
        </tr><tr id="InterfaceProperties.addresses">
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>&gt;</code>
            </td>
            <td><p>The list of addresses currently assigned to the interface.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Stack_AddEthernetInterface_Response  {#Stack_AddEthernetInterface_Response data-text="Stack_AddEthernetInterface_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=148)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stack_AddEthernetInterface_Response.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Stack_AddForwardingEntry_Response  {#Stack_AddForwardingEntry_Response data-text="Stack_AddForwardingEntry_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=219)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_AddInterfaceAddress_Response  {#Stack_AddInterfaceAddress_Response data-text="Stack_AddInterfaceAddress_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=197)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_AddInterface_Response  {#Stack_AddInterface_Response data-text="Stack_AddInterface_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=157)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stack_AddInterface_Response.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Stack_DelEthernetInterface_Response  {#Stack_DelEthernetInterface_Response data-text="Stack_DelEthernetInterface_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=164)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_DelForwardingEntry_Response  {#Stack_DelForwardingEntry_Response data-text="Stack_DelForwardingEntry_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=226)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_DelInterfaceAddress_Response  {#Stack_DelInterfaceAddress_Response data-text="Stack_DelInterfaceAddress_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=204)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_DisableInterface_Response  {#Stack_DisableInterface_Response data-text="Stack_DisableInterface_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=190)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_DisablePacketFilter_Response  {#Stack_DisablePacketFilter_Response data-text="Stack_DisablePacketFilter_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=236)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_EnableInterface_Response  {#Stack_EnableInterface_Response data-text="Stack_EnableInterface_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=185)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_EnablePacketFilter_Response  {#Stack_EnablePacketFilter_Response data-text="Stack_EnablePacketFilter_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=231)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stack_GetInterfaceInfo_Response  {#Stack_GetInterfaceInfo_Response data-text="Stack_GetInterfaceInfo_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=178)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stack_GetInterfaceInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#InterfaceInfo'>InterfaceInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Stack_GetInterfaceIpForwarding_Response  {#Stack_GetInterfaceIpForwarding_Response data-text="Stack_GetInterfaceIpForwarding_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=248)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stack_GetInterfaceIpForwarding_Response.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Stack_SetInterfaceIpForwarding_Response  {#Stack_SetInterfaceIpForwarding_Response data-text="Stack_SetInterfaceIpForwarding_Response"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=257)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### AdministrativeStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AdministrativeStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=26)*

<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces/Watcher</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AdministrativeStatus.DISABLED">
            <td><code>DISABLED</code></td>
            <td><code>1</code></td>
            <td><p>The interface is administratively disabled.</p>

</td>
        </tr><tr id="AdministrativeStatus.ENABLED">
            <td><code>ENABLED</code></td>
            <td><code>2</code></td>
            <td><p>The interface is administratively enabled.</p>

</td>
        </tr></table>

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=97)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Error.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Error.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Error.BAD_STATE">
            <td><code>BAD_STATE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Error.TIME_OUT">
            <td><code>TIME_OUT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Error.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="Error.ALREADY_EXISTS">
            <td><code>ALREADY_EXISTS</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="Error.IO">
            <td><code>IO</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>

### PhysicalStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PhysicalStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=17)*

<p><b>DEPRECATED </b>- Use fuchsia.net.interfaces/Watcher</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PhysicalStatus.DOWN">
            <td><code>DOWN</code></td>
            <td><code>1</code></td>
            <td><p>The link is not attached to the medium.</p>

</td>
        </tr><tr id="PhysicalStatus.UP">
            <td><code>UP</code></td>
            <td><code>2</code></td>
            <td><p>The link is attached to the medium.</p>

</td>
        </tr></table>



## **TABLES**

### InterfaceConfig  {#InterfaceConfig data-text="InterfaceConfig"}


*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=128)*

<p>Base configuration for <code>Stack</code> interfaces.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="InterfaceConfig.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td><p>Human-readable name of the interface. eg. eth001, wlanx35.
Will be set to a default generic name if not provided.</p>

</td>
        </tr><tr id="InterfaceConfig.topopath">
            <td>2</td>
            <td><code>topopath</code></td>
            <td>
                <code><a class='link' href='#device_path'>device_path</a></code>
            </td>
            <td><p>The topological path to the device, representing a stable identifier for the interface
hardware.</p>

</td>
        </tr><tr id="InterfaceConfig.metric">
            <td>3</td>
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The default metric value used for routes to this interface.</p>

</td>
        </tr></table>



## **UNIONS**

### DeviceDefinition [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DeviceDefinition data-text="DeviceDefinition"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=119)*

<p>Devices that can be used to back a <code>Stack</code> interface.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceDefinition.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a></code>
            </td>
            <td><p>A <code>fuchsia.hardware.network.Device</code> that exchanges only IP frames. It either doesn't have a
layer 2 or its layer 2 is irrelevant to the <code>Stack</code>.</p>

</td>
        </tr><tr id="DeviceDefinition.ethernet">
            <td><code>ethernet</code></td>
            <td>
                <code><a class='link' href='#EthernetDeviceDefinition'>EthernetDeviceDefinition</a></code>
            </td>
            <td><p>An Ethernet device.</p>

</td>
        </tr></table>

### ForwardingDestination [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ForwardingDestination data-text="ForwardingDestination"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=80)*

<p>A ForwardingDestination represents either the device that should transmit a packet or the address
of the next hop in the route.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ForwardingDestination.device_id">
            <td><code>device_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td><p>The opaque identifier of the device to which packets should be forwarded.</p>

</td>
        </tr><tr id="ForwardingDestination.next_hop">
            <td><code>next_hop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The IP address of the next hop, used to look up the next forwarding entry.</p>

</td>
        </tr></table>

### Stack_AddEthernetInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_AddEthernetInterface_Result data-text="Stack_AddEthernetInterface_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=148)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_AddEthernetInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_AddEthernetInterface_Response'>Stack_AddEthernetInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_AddEthernetInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_AddForwardingEntry_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_AddForwardingEntry_Result data-text="Stack_AddForwardingEntry_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=219)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_AddForwardingEntry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_AddForwardingEntry_Response'>Stack_AddForwardingEntry_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_AddForwardingEntry_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_AddInterfaceAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_AddInterfaceAddress_Result data-text="Stack_AddInterfaceAddress_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=197)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_AddInterfaceAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_AddInterfaceAddress_Response'>Stack_AddInterfaceAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_AddInterfaceAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_AddInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_AddInterface_Result data-text="Stack_AddInterface_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=157)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_AddInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_AddInterface_Response'>Stack_AddInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_AddInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_DelEthernetInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_DelEthernetInterface_Result data-text="Stack_DelEthernetInterface_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=164)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_DelEthernetInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_DelEthernetInterface_Response'>Stack_DelEthernetInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_DelEthernetInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_DelForwardingEntry_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_DelForwardingEntry_Result data-text="Stack_DelForwardingEntry_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=226)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_DelForwardingEntry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_DelForwardingEntry_Response'>Stack_DelForwardingEntry_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_DelForwardingEntry_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_DelInterfaceAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_DelInterfaceAddress_Result data-text="Stack_DelInterfaceAddress_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=204)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_DelInterfaceAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_DelInterfaceAddress_Response'>Stack_DelInterfaceAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_DelInterfaceAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_DisableInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_DisableInterface_Result data-text="Stack_DisableInterface_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=190)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_DisableInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_DisableInterface_Response'>Stack_DisableInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_DisableInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_DisablePacketFilter_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_DisablePacketFilter_Result data-text="Stack_DisablePacketFilter_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=236)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_DisablePacketFilter_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_DisablePacketFilter_Response'>Stack_DisablePacketFilter_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_DisablePacketFilter_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_EnableInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_EnableInterface_Result data-text="Stack_EnableInterface_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=185)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_EnableInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_EnableInterface_Response'>Stack_EnableInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_EnableInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_EnablePacketFilter_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_EnablePacketFilter_Result data-text="Stack_EnablePacketFilter_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=231)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_EnablePacketFilter_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_EnablePacketFilter_Response'>Stack_EnablePacketFilter_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_EnablePacketFilter_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_GetInterfaceInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_GetInterfaceInfo_Result data-text="Stack_GetInterfaceInfo_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=178)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_GetInterfaceInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_GetInterfaceInfo_Response'>Stack_GetInterfaceInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_GetInterfaceInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_GetInterfaceIpForwarding_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_GetInterfaceIpForwarding_Result data-text="Stack_GetInterfaceIpForwarding_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=248)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_GetInterfaceIpForwarding_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_GetInterfaceIpForwarding_Response'>Stack_GetInterfaceIpForwarding_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_GetInterfaceIpForwarding_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Stack_SetInterfaceIpForwarding_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Stack_SetInterfaceIpForwarding_Result data-text="Stack_SetInterfaceIpForwarding_Result"}
*Defined in [fuchsia.net.stack/stack.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=257)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Stack_SetInterfaceIpForwarding_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Stack_SetInterfaceIpForwarding_Response'>Stack_SetInterfaceIpForwarding_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Stack_SetInterfaceIpForwarding_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="device_path">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stack/stack.fidl;l=13">device_path</a></td>
            <td>
                <code>string</code>[<code>255</code>]</td>
            <td><p>A path to a device node.</p>

</td>
        </tr></table>

