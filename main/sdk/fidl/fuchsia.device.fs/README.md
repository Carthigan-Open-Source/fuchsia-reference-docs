<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.device.fs

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.device.fs/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/connector.fidl;l=21)*
<p>A connector lets a client forward the server end of a protocol.</p>


### Connect {#Connector.Connect}

<p>Forward a server end of a protocol so that it can be connected.</p>
<ul>
<li>request <code>server</code> the server end of the protocol to be served. The FIDL protocol that
this speaks is determined out-of-band.</li>
</ul>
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


## TopologicalPath {#TopologicalPath}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=18)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetTopologicalPath {#TopologicalPath.GetTopologicalPath}

<p>Return the topological path for this device</p>



#### Request {#TopologicalPath.GetTopologicalPath_Request}

&lt;EMPTY&gt;


#### Response {#TopologicalPath.GetTopologicalPath_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TopologicalPath_GetTopologicalPath_Result'>TopologicalPath_GetTopologicalPath_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### TopologicalPath_GetTopologicalPath_Response  {#TopologicalPath_GetTopologicalPath_Response data-text="TopologicalPath_GetTopologicalPath_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=20)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TopologicalPath_GetTopologicalPath_Response.path">
            <td><code>path</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### DevfsAddArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DevfsAddArgs data-text="DevfsAddArgs"}


*Defined in [fuchsia.device.fs/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/connector.fidl;l=34)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DevfsAddArgs.connector">
<td><h3 id="DevfsAddArgs.connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>connector</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td><p>This is the connector to be installed in devfs.
<code>Connect()</code> will be called when a client connects to this node in the filesystem.
Optional: If this is not provided then an empty node will appear in devfs.</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.class_name">
<td><h3 id="DevfsAddArgs.class_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>class_name</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td><p>Deprecated: Prefer exposing FIDL service capabilities instead of publishing to devfs.</p>
<p>Mirrors <code>fuchsia.driver.framework/DevfsAddArgs.class_name</code>. The owning driver component
must be permitted to use <code>class_name</code> via <code>program.devfs_class_names</code> (or
<code>capabilities[].devfs_class</code> in <code>.dml</code>; omitting it currently falls back to a transition
allowlist for unmigrated drivers), or adding the node fails with
<code>fuchsia.driver.framework/NodeError.UNSUPPORTED_ARGS</code>. When permitted and recognized in
<code>src/devices/bin/driver_manager/devfs/class_names.h</code>, the node is placed within
<code>/dev/class/{class_name}</code>; if permitted (for example via the transition allowlist or raw
<code>.cml</code>) but not recognized, only the topological path is added.
Optional: If this is not provided then the node will only be added via topological path.</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.inspect">
<td><h3 id="DevfsAddArgs.inspect" class="add-link hide-from-toc">3</h3></td>
            <td><code>inspect</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>This is a vmo of inspect data that will be installed in devfs.
Optional: If this is not provided then the devfs's inspect data will be empty.</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.connector_supports">
<td><h3 id="DevfsAddArgs.connector_supports" class="add-link hide-from-toc">4</h3></td>
            <td><code>connector_supports</code></td>
            <td>
                <code><a class='link' href='#ConnectionType'>ConnectionType</a></code>
            </td>
            <td><p>The connection types that are supported by the |connector| given.
The driver framework should handle connection types that are not supported by the
connector.
If not provided, only the device type is assumed as supported by the connector.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DevfsAddArgs.controller_connector">
<td><h3 id="DevfsAddArgs.controller_connector" class="add-link hide-from-toc">5</h3></td>
            <td><code>controller_connector</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td><p>This is the controller connector to be installed in devfs.
<code>Connect()</code> will be called when a client connects to the device_controller connection
for this node in the filesystem.
Optional: If this is not provided then the Node will handle the connection natively.
This option should only be used by the compat shim or in tests</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### TopologicalPath_GetTopologicalPath_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TopologicalPath_GetTopologicalPath_Result data-text="TopologicalPath_GetTopologicalPath_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=20)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TopologicalPath_GetTopologicalPath_Result.response">
<td><h3 id="TopologicalPath_GetTopologicalPath_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TopologicalPath_GetTopologicalPath_Response'>TopologicalPath_GetTopologicalPath_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TopologicalPath_GetTopologicalPath_Result.err">
<td><h3 id="TopologicalPath_GetTopologicalPath_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### ConnectionType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionType data-text="ConnectionType"}
Type: <code>uint8</code>

*Defined in [fuchsia.device.fs/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/connector.fidl;l=11)*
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
        <tr id="DEVICE_TOPOLOGY_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/names.fidl;l=17">DEVICE_TOPOLOGY_NAME</a></td>
                    <td><code>device_topology</code></td>
                    <td><code>String</code></td>
            <td><p>This name is reserved for accessing the fuchsia.device.fs/TopologicalPath protocol
within /dev/. No devices can be created with this name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DEVICE_PATH_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=10">MAX_DEVICE_PATH_LEN</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length of a device path</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DRIVER_PATH_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=13">MAX_DRIVER_PATH_LEN</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length for a driver path</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
