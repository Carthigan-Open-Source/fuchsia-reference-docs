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













