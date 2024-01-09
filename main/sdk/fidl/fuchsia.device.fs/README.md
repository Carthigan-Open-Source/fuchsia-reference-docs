<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.device.fs

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.device.fs/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/connector.fidl;l=20)*
<p>A connector lets a client forward the server end of a protocol.</p>


### Connect {#Connector.Connect}

<p>Forward a server end of a protocol so that it can be connected.
+ request <code>server</code> the server end of the protocol to be served. The FIDL protocol that
this speaks is determined out-of-band.</p>
<ul>
<li>response This function has no response. The function is one-way to match the pipelining
behaviors of other virtual filesystems.</li>
</ul>



#### Request {#Connector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>







## **BITS**

### ConnectionType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionType data-text="ConnectionType"}
Type: <code>uint8</code>

*Defined in [fuchsia.device.fs/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/connector.fidl;l=10)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectionType.NODE">
<td><h3 id="ConnectionType.NODE" class="add-link hide-from-toc">NODE</h3></td>
            <td>1</td>
            <td><p>Represents the fuchsia.io/Node protocol.</p>
</td>
        </tr>
        <tr id="ConnectionType.CONTROLLER">
<td><h3 id="ConnectionType.CONTROLLER" class="add-link hide-from-toc">CONTROLLER</h3></td>
            <td>2</td>
            <td><p>Represents the fuchsia.device/Controller protocol.</p>
</td>
        </tr>
        <tr id="ConnectionType.DEVICE">
<td><h3 id="ConnectionType.DEVICE" class="add-link hide-from-toc">DEVICE</h3></td>
            <td>4</td>
            <td><p>Represents the device specific FIDL.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="DEVICE_CONTROLLER_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/names.fidl;l=12">DEVICE_CONTROLLER_NAME</a></td>
                    <td><code>device_controller</code></td>
                    <td><code>String</code></td>
            <td><p>This name is reserved for accessing the fuchsia.device/Controller protocol
within /dev/. No devices can be created with this name.</p>
</td>
        </tr>
        <tr id="DEVICE_PROTOCOL_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/names.fidl;l=8">DEVICE_PROTOCOL_NAME</a></td>
                    <td><code>device_protocol</code></td>
                    <td><code>String</code></td>
            <td><p>This name is reserved for accessing the device specific protocol
within /dev/. No devices can be created with this name.</p>
</td>
        </tr>
</table>
