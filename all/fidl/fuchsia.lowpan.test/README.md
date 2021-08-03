<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.lowpan.test



## **PROTOCOLS**

## DeviceTest {#DeviceTest}
*Defined in [fuchsia.lowpan.test/device_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=11)*



### GetCurrentChannel {#DeviceTest.GetCurrentChannel}

<p>Returns the current channel index for the radio.</p>


#### Request {#DeviceTest.GetCurrentChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetCurrentChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_index</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#ChannelIndex'>ChannelIndex</a></code>
            </td>
        </tr></table>

### GetCurrentMacAddress {#DeviceTest.GetCurrentMacAddress}

<p>Returns the currently used MAC address, which can
differ from the static factory-assigned MAC address.</p>


#### Request {#DeviceTest.GetCurrentMacAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetCurrentMacAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
        </tr></table>

### GetCurrentRssi {#DeviceTest.GetCurrentRssi}

<p>Returns the current RSSI measured by the radio.</p>


#### Request {#DeviceTest.GetCurrentRssi_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetCurrentRssi_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rssi</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetFactoryMacAddress {#DeviceTest.GetFactoryMacAddress}

<p>Returns the factory-assigned static MAC address.</p>


#### Request {#DeviceTest.GetFactoryMacAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetFactoryMacAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
        </tr></table>

### GetMacAddressFilterSettings {#DeviceTest.GetMacAddressFilterSettings}

<p>Returns the current address filter settings.</p>


#### Request {#DeviceTest.GetMacAddressFilterSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetMacAddressFilterSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#MacAddressFilterSettings'>MacAddressFilterSettings</a></code>
            </td>
        </tr></table>

### GetNcpVersion {#DeviceTest.GetNcpVersion}

<p>Returns the version string describing the firmware/stack
version that is in use.</p>


#### Request {#DeviceTest.GetNcpVersion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetNcpVersion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>version</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>

### GetNeighborTable {#DeviceTest.GetNeighborTable}

<p>Returns a snapshot of the current neighbor table.</p>


#### Request {#DeviceTest.GetNeighborTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetNeighborTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>neighbor_table</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NeighborInfo'>NeighborInfo</a>&gt;[1024]</code>
            </td>
        </tr></table>

### GetPartitionId {#DeviceTest.GetPartitionId}

<p>Returns the partition ID of the currently associated
network partition.</p>


#### Request {#DeviceTest.GetPartitionId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetPartitionId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetThreadRloc16 {#DeviceTest.GetThreadRloc16}



#### Request {#DeviceTest.GetThreadRloc16_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetThreadRloc16_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rloc</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### GetThreadRouterId {#DeviceTest.GetThreadRouterId}



#### Request {#DeviceTest.GetThreadRouterId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.GetThreadRouterId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>router_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### ReplaceMacAddressFilterSettings {#DeviceTest.ReplaceMacAddressFilterSettings}

<p>Updates the address filter settings.</p>
<p>Responds once the filter settings have taken effect.</p>


#### Request {#DeviceTest.ReplaceMacAddressFilterSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#MacAddressFilterSettings'>MacAddressFilterSettings</a></code>
            </td>
        </tr></table>


#### Response {#DeviceTest.ReplaceMacAddressFilterSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Reset {#DeviceTest.Reset}

<p>Resets this network interface, returning
all volatile state to default values. Any
information stored in non-volatile memory
is preserved. If the interface was attached
to a network, this method will cause the
interface to detach. In that case, once the
interface has finished initialization the
interface will attempt to reattach to the
previous network.</p>


#### Request {#DeviceTest.Reset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceTest.Reset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### MacAddressFilterMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MacAddressFilterMode}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan.test/device_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=117)*

<p>Describes the address filtering mode of the interface.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacAddressFilterMode.DISABLED">
            <td><code>DISABLED</code></td>
            <td><code>0</code></td>
            <td><p>Address filtering is disabled. All packets that are
received are processed normally.</p>

</td>
        </tr><tr id="MacAddressFilterMode.ALLOW">
            <td><code>ALLOW</code></td>
            <td><code>1</code></td>
            <td><p>Only packets that have addresses matching an address
in the filter list will be allowed to be processed.
All other packets are dropped as if they were never
received.</p>
<p>Additionally, if an RSSI value was associated
with an item, that value will be substituted for internal
routing considerations.</p>

</td>
        </tr><tr id="MacAddressFilterMode.DENY">
            <td><code>DENY</code></td>
            <td><code>2</code></td>
            <td><p>All packets from addresses in the filter list will be
dropped.</p>

</td>
        </tr></table>



## **TABLES**

### MacAddressFilterItem  {#MacAddressFilterItem data-text="MacAddressFilterItem"}


*Defined in [fuchsia.lowpan.test/device_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=86)*

<p>An item in the MAC filter list.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MacAddressFilterItem.mac_address">
            <td>1</td>
            <td><code>mac_address</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>The MAC address of the item. This field is required.</p>

</td>
        </tr><tr id="MacAddressFilterItem.rssi">
            <td>2</td>
            <td><code>rssi</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Replacement RSSI value for packets received from this address.</p>
<p>This field is ignored unless the mode is set to <code>MacAddressFilterMode::ALLOW</code>.</p>
<p>This value is substituted for all received packets. This can affect
what the mesh topology ultimately looks like.</p>

</td>
        </tr></table>

### MacAddressFilterSettings  {#MacAddressFilterSettings data-text="MacAddressFilterSettings"}


*Defined in [fuchsia.lowpan.test/device_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=102)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MacAddressFilterSettings.mode">
            <td>1</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#MacAddressFilterMode'>MacAddressFilterMode</a></code>
            </td>
            <td><p>Address filter mode.</p>
<p>This field is required. If this field is absent when passed to
<code>ReplaceMacAddressFilterSettings</code>, the channel will be closed with
the epitaph <code>ZX_ERR_INVALID_ARGUMENT</code>.</p>

</td>
        </tr><tr id="MacAddressFilterSettings.items">
            <td>2</td>
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MacAddressFilterItem'>MacAddressFilterItem</a>&gt;[100]</code>
            </td>
            <td><p>Addresses to be filtered.</p>
<p>If this field is absent it is assumed to be empty.</p>

</td>
        </tr></table>

### NeighborInfo  {#NeighborInfo data-text="NeighborInfo"}


*Defined in [fuchsia.lowpan.test/device_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=140)*

<p>Neighbor Table Entry</p>
<p>See also: https://github.com/openthread/wpantund/blob/8db2a71c9597e08949dfc38d8c10f830e3de565c/third_party/openthread/src/ncp/spinel.h#L2356-L2373</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NeighborInfo.mac_address">
            <td>1</td>
            <td><code>mac_address</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>The MAC address of the neighbor.</p>
<p>Note that this is the only field guaranteed to be present.</p>

</td>
        </tr><tr id="NeighborInfo.short_address">
            <td>2</td>
            <td><code>short_address</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>802.15.4 short address of neighbor.</p>
<p>On Thread networks, this is also the RLOC16.</p>

</td>
        </tr><tr id="NeighborInfo.age">
            <td>3</td>
            <td><code>age</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The age of this entry in the neighbor table.</p>
<p>Roughly (+/- 1sec) describes how long this device has been a neighbor.</p>

</td>
        </tr><tr id="NeighborInfo.is_child">
            <td>4</td>
            <td><code>is_child</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if this neighbor is considered a child and is thus
entirely dependent on this device for routing.</p>
<p>If absent, assumed to be false.</p>

</td>
        </tr><tr id="NeighborInfo.link_frame_count">
            <td>5</td>
            <td><code>link_frame_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of link (non-management) frames received from this neighbor.</p>

</td>
        </tr><tr id="NeighborInfo.mgmt_frame_count">
            <td>6</td>
            <td><code>mgmt_frame_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of management (MLE, etc) frames received from this neighbor.</p>

</td>
        </tr><tr id="NeighborInfo.last_rssi_in">
            <td>7</td>
            <td><code>last_rssi_in</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>RSSI of the most recent packet received from the neighbor.</p>

</td>
        </tr><tr id="NeighborInfo.avg_rssi_in">
            <td>8</td>
            <td><code>avg_rssi_in</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Average/typical RSSI of packets received from the neighbor.</p>

</td>
        </tr><tr id="NeighborInfo.lqi_in">
            <td>9</td>
            <td><code>lqi_in</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>LQI of the most recent packet received from the neighbor.</p>
<p>Value is between 1 and 255, with 1 being the worst possible
link quality (any worse and it would not have been decoded)
and 255 being perfect reception. All values in between
are a roughly linear (but not well defined) extrapolation
between these two extremes.</p>
<p>Zero values must not be encoded, but if encountered should be
interpreted as if the LQI field were absent.</p>
<p>In 802.15.4 networks, LQI is typically determined by the number of
&quot;chip errors&quot; when decoding the packets.</p>

</td>
        </tr><tr id="NeighborInfo.thread_mode">
            <td>10</td>
            <td><code>thread_mode</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Thread Mode TLV. Only present on Thread networks.</p>
<p>Defined by section 4.5.2 of the Thread 1.1.1 specification (&quot;Mode TLV&quot;).</p>

</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_FILTERED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=100">MAX_FILTERED</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of addresses that can be in the address filter list.</p>

</td>
        </tr>
    <tr id="MAX_NEIGHBORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=9">MAX_NEIGHBORS</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacAddress">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.test/device_test.fidl;l=83">MacAddress</a></td>
            <td>
                <code>vector</code>[<code>8</code>]</td>
            <td><p>LoWPAN MAC address</p>

</td>
        </tr></table>

