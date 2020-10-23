[TOC]

# fuchsia.lowpan.test


## **PROTOCOLS**

## DeviceTest {#DeviceTest}
*Defined in [fuchsia.lowpan.test/device_test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.lowpan.test/device_test.fidl#9)*


### GetCurrentChannel {#fuchsia.lowpan.test/DeviceTest.GetCurrentChannel}

<p>Returns the current channel index for the radio.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_index</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#ChannelIndex'>ChannelIndex</a></code>
            </td>
        </tr></table>

### GetCurrentMacAddress {#fuchsia.lowpan.test/DeviceTest.GetCurrentMacAddress}

<p>Returns the currently used MAC address, which can
differ from the static factory-assigned MAC address.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
        </tr></table>

### GetCurrentRssi {#fuchsia.lowpan.test/DeviceTest.GetCurrentRssi}

<p>Returns the current RSSI measured by the radio.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rssi</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetFactoryMacAddress {#fuchsia.lowpan.test/DeviceTest.GetFactoryMacAddress}

<p>Returns the factory-assigned static MAC address.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
        </tr></table>

### GetMacAddressFilterSettings {#fuchsia.lowpan.test/DeviceTest.GetMacAddressFilterSettings}

<p>Returns the current address filter settings.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#MacAddressFilterSettings'>MacAddressFilterSettings</a></code>
            </td>
        </tr></table>

### GetNcpVersion {#fuchsia.lowpan.test/DeviceTest.GetNcpVersion}

<p>Returns the version string describing the firmware/stack
version that is in use.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>version</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>

### GetPartitionId {#fuchsia.lowpan.test/DeviceTest.GetPartitionId}

<p>Returns the partition ID of the currently associated
network partition.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetThreadRloc16 {#fuchsia.lowpan.test/DeviceTest.GetThreadRloc16}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rloc</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### GetThreadRouterId {#fuchsia.lowpan.test/DeviceTest.GetThreadRouterId}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>router_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### ReplaceMacAddressFilterSettings {#fuchsia.lowpan.test/DeviceTest.ReplaceMacAddressFilterSettings}

<p>Updates the address filter settings.</p>
<p>Responds once the filter settings have taken effect.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#MacAddressFilterSettings'>MacAddressFilterSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Reset {#fuchsia.lowpan.test/DeviceTest.Reset}

<p>Resets this network interface, returning
all volatile state to default values. Any
information stored in non-volatile memory
is preserved. If the interface was attached
to a network, this method will cause the
interface to detach. In that case, once the
interface has finished initialization the
interface will attempt to reattach to the
previous network.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### MacAddressFilterMode {#MacAddressFilterMode}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan.test/device_test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.lowpan.test/device_test.fidl#90)*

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

### MacAddressFilterItem {#MacAddressFilterItem}


*Defined in [fuchsia.lowpan.test/device_test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.lowpan.test/device_test.fidl#59)*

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

### MacAddressFilterSettings {#MacAddressFilterSettings}


*Defined in [fuchsia.lowpan.test/device_test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.lowpan.test/device_test.fidl#75)*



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







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_FILTERED">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.lowpan.test/device_test.fidl#73">MAX_FILTERED</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of addresses that can be in the address filter list.</p>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacAddress">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.lowpan.test/device_test.fidl#56">MacAddress</a></td>
            <td>
                <code>vector</code>[<code>8</code>]</td>
            <td><p>LoWPAN MAC address</p>
</td>
        </tr></table>

