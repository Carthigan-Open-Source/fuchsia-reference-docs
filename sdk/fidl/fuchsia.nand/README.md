<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.nand


## **PROTOCOLS**

## Broker {#Broker}
*Defined in [fuchsia.nand/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand/broker.fidl;l=25)*

<p>The Broker allows for serialized entry to the raw nand, which ensures only a single client is
ever talking to the nand device, and all higher level clients have disconnected. In addition,
access to raw nand is restricted from the system during production where nand-broker is not
present.</p>

### Erase {#Broker.Erase}


#### Request {#Broker.Erase_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#BrokerRequest'>BrokerRequest</a></code>
            </td>
        </tr></table>


#### Response {#Broker.Erase_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInfo {#Broker.GetInfo}


#### Request {#Broker.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Broker.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.nand/'>fuchsia.hardware.nand</a>/<a class='link' href='../fuchsia.hardware.nand/#Info'>Info</a>?</code>
            </td>
        </tr></table>

### Read {#Broker.Read}


#### Request {#Broker.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#BrokerRequest'>BrokerRequest</a></code>
            </td>
        </tr></table>


#### Response {#Broker.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>corrected_bit_flips</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Write {#Broker.Write}


#### Request {#Broker.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#BrokerRequest'>BrokerRequest</a></code>
            </td>
        </tr></table>


#### Response {#Broker.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BrokerRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BrokerRequest data-text="BrokerRequest"}
*Defined in [fuchsia.nand/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand/broker.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BrokerRequest.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BrokerRequest.length">
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BrokerRequest.offset_nand">
            <td><code>offset_nand</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BrokerRequest.offset_data_vmo">
            <td><code>offset_data_vmo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BrokerRequest.offset_oob_vmo">
            <td><code>offset_oob_vmo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BrokerRequest.data_vmo">
            <td><code>data_vmo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BrokerRequest.oob_vmo">
            <td><code>oob_vmo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













