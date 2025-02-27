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


## Controller {#Controller}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=17)*
<p>Interface for manipulating a device in a devhost</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Bind {#Controller.Bind}

<p>Attempt to bind a driver to this device.</p>
<ul>
<li>request <code>driver</code> This represents the suffix of a driver URL (e.g: &quot;fvm.cm&quot;).
If this is non-empty, then the only drivers that will try to bind
are ones that match this url suffix.</li>
</ul>



#### Request {#Controller.Bind_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver</code></td>
            <td>
                <code>string:1024</code>
            </td>
        </tr>
</table>


#### Response {#Controller.Bind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_Bind_Result'>Controller_Bind_Result</a></code>
            </td>
        </tr>
</table>

### ConnectToController {#Controller.ConnectToController}

<p>Connect to the same Controller FIDL protocol.</p>



#### Request {#Controller.ConnectToController_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#Controller'>Controller</a></code>
            </td>
        </tr>
</table>


### ConnectToDeviceFidl {#Controller.ConnectToDeviceFidl}

<p>Connect to the underlying device's FIDL protocol.
This connection will not be multiplexed with fuchsia.device.Controller
or fuchsia.io.Node.</p>



#### Request {#Controller.ConnectToDeviceFidl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


### GetTopologicalPath {#Controller.GetTopologicalPath}

<p>Return the topological path for this device</p>



#### Request {#Controller.GetTopologicalPath_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetTopologicalPath_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_GetTopologicalPath_Result'>Controller_GetTopologicalPath_Result</a></code>
            </td>
        </tr>
</table>

### Rebind {#Controller.Rebind}

<p>Unbind all the children of this device, and then attempt to bind a driver to the device.
This will not return until the bind completes.</p>
<ul>
<li>request <code>driver</code> This represents the suffix of a driver URL (e.g: &quot;fvm.cm&quot;).
If this is non-empty, then the only drivers that will try to bind
are ones that match this url suffix.</li>
</ul>



#### Request {#Controller.Rebind_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver</code></td>
            <td>
                <code>string:1024</code>
            </td>
        </tr>
</table>


#### Response {#Controller.Rebind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_Rebind_Result'>Controller_Rebind_Result</a></code>
            </td>
        </tr>
</table>

### ScheduleUnbind {#Controller.ScheduleUnbind}

<p>Disconnect this device and allow its parent to be bound again.
This may not complete before it returns.</p>



#### Request {#Controller.ScheduleUnbind_Request}

&lt;EMPTY&gt;


#### Response {#Controller.ScheduleUnbind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_ScheduleUnbind_Result'>Controller_ScheduleUnbind_Result</a></code>
            </td>
        </tr>
</table>

### UnbindChildren {#Controller.UnbindChildren}

<p>This api will unbind all the children of this device synchronously.
This will avoid watching for device removal by the clients.</p>



#### Request {#Controller.UnbindChildren_Request}

&lt;EMPTY&gt;


#### Response {#Controller.UnbindChildren_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_UnbindChildren_Result'>Controller_UnbindChildren_Result</a></code>
            </td>
        </tr>
</table>

## TopologicalPath {#TopologicalPath}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=64)*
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

### Controller_Bind_Response  {#Controller_Bind_Response data-text="Controller_Bind_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=36)*

&lt;EMPTY&gt;

### Controller_GetTopologicalPath_Response  {#Controller_GetTopologicalPath_Response data-text="Controller_GetTopologicalPath_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=56)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controller_GetTopologicalPath_Response.path">
            <td><code>path</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_Rebind_Response  {#Controller_Rebind_Response data-text="Controller_Rebind_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=45)*

&lt;EMPTY&gt;

### Controller_ScheduleUnbind_Response  {#Controller_ScheduleUnbind_Response data-text="Controller_ScheduleUnbind_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=53)*

&lt;EMPTY&gt;

### Controller_UnbindChildren_Response  {#Controller_UnbindChildren_Response data-text="Controller_UnbindChildren_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=49)*

&lt;EMPTY&gt;

### TopologicalPath_GetTopologicalPath_Response  {#TopologicalPath_GetTopologicalPath_Response data-text="TopologicalPath_GetTopologicalPath_Response"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=66)*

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
            <td><p>This is the class name for installing this node in devfs.
The node will be placed within /dev/class/{class_name}.
If <code>class_name</code> does not exist under /dev/class/ it will be created.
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

### Controller_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_Bind_Result data-text="Controller_Bind_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=36)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_Bind_Result.response">
<td><h3 id="Controller_Bind_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Bind_Response'>Controller_Bind_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Bind_Result.err">
<td><h3 id="Controller_Bind_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_GetTopologicalPath_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetTopologicalPath_Result data-text="Controller_GetTopologicalPath_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=56)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_GetTopologicalPath_Result.response">
<td><h3 id="Controller_GetTopologicalPath_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetTopologicalPath_Response'>Controller_GetTopologicalPath_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_GetTopologicalPath_Result.err">
<td><h3 id="Controller_GetTopologicalPath_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_Rebind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_Rebind_Result data-text="Controller_Rebind_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_Rebind_Result.response">
<td><h3 id="Controller_Rebind_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Rebind_Response'>Controller_Rebind_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Rebind_Result.err">
<td><h3 id="Controller_Rebind_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_ScheduleUnbind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_ScheduleUnbind_Result data-text="Controller_ScheduleUnbind_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=53)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_ScheduleUnbind_Result.response">
<td><h3 id="Controller_ScheduleUnbind_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ScheduleUnbind_Response'>Controller_ScheduleUnbind_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_ScheduleUnbind_Result.err">
<td><h3 id="Controller_ScheduleUnbind_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_UnbindChildren_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_UnbindChildren_Result data-text="Controller_UnbindChildren_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=49)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_UnbindChildren_Result.response">
<td><h3 id="Controller_UnbindChildren_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_UnbindChildren_Response'>Controller_UnbindChildren_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_UnbindChildren_Result.err">
<td><h3 id="Controller_UnbindChildren_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TopologicalPath_GetTopologicalPath_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TopologicalPath_GetTopologicalPath_Result data-text="TopologicalPath_GetTopologicalPath_Result"}
*Defined in [fuchsia.device.fs/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/controller.fidl;l=66)*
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
