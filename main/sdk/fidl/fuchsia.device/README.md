<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.device

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=45)*
<p>Interface for manipulating a device in a devhost</p>
<h1>Deprecation</h1>
<p>This interface is moving to fuchsia.device.fs.
Tracking bug: https://fxbug.dev/340316138
Please use that version of this protocol.
Also, see //sdk/fidl/fuchsia.device.fs/README.md
for future plans for DevFS.</p>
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

## NameProvider {#NameProvider}
*Defined in [fuchsia.device/name-provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=19)*
<p>Interface for getting device names.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


### GetDeviceName {#NameProvider.GetDeviceName}

<p>Return the name of this Fuchsia device.</p>



#### Request {#NameProvider.GetDeviceName_Request}

&lt;EMPTY&gt;


#### Response {#NameProvider.GetDeviceName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NameProvider_GetDeviceName_Result'>NameProvider_GetDeviceName_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Controller_Bind_Response  {#Controller_Bind_Response data-text="Controller_Bind_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=64)*

&lt;EMPTY&gt;

### Controller_GetTopologicalPath_Response  {#Controller_GetTopologicalPath_Response data-text="Controller_GetTopologicalPath_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=84)*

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
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=73)*

&lt;EMPTY&gt;

### Controller_ScheduleUnbind_Response  {#Controller_ScheduleUnbind_Response data-text="Controller_ScheduleUnbind_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=81)*

&lt;EMPTY&gt;

### Controller_UnbindChildren_Response  {#Controller_UnbindChildren_Response data-text="Controller_UnbindChildren_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=77)*

&lt;EMPTY&gt;

### NameProvider_GetDeviceName_Response  {#NameProvider_GetDeviceName_Response data-text="NameProvider_GetDeviceName_Response"}
*Defined in [fuchsia.device/name-provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=21)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NameProvider_GetDeviceName_Response.name">
            <td><code>name</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Controller_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_Bind_Result data-text="Controller_Bind_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=64)*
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
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=84)*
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
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=73)*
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
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=81)*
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
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=77)*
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

### NameProvider_GetDeviceName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#NameProvider_GetDeviceName_Result data-text="NameProvider_GetDeviceName_Result"}
*Defined in [fuchsia.device/name-provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=21)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NameProvider_GetDeviceName_Result.response">
<td><h3 id="NameProvider_GetDeviceName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NameProvider_GetDeviceName_Response'>NameProvider_GetDeviceName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NameProvider_GetDeviceName_Result.err">
<td><h3 id="NameProvider_GetDeviceName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### DeviceSignal [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceSignal data-text="DeviceSignal"}
Type: <code>uint32</code>

*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=22)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 7</span> <span class="fidl-attribute fidl-version">Added: 7</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceSignal.READABLE">
<td><h3 id="DeviceSignal.READABLE" class="add-link hide-from-toc">READABLE</h3></td>
            <td>16777216</td>
            <td><p>Indicates the device is ready for reading.</p>
</td>
        </tr>
        <tr id="DeviceSignal.OOB">
<td><h3 id="DeviceSignal.OOB" class="add-link hide-from-toc">OOB</h3></td>
            <td>33554432</td>
            <td><p>Indicates an out-of-band state transition has occurred.</p>
</td>
        </tr>
        <tr id="DeviceSignal.WRITABLE">
<td><h3 id="DeviceSignal.WRITABLE" class="add-link hide-from-toc">WRITABLE</h3></td>
            <td>67108864</td>
            <td><p>Indicates the device is ready for writing.</p>
</td>
        </tr>
        <tr id="DeviceSignal.ERROR">
<td><h3 id="DeviceSignal.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td>134217728</td>
            <td><p>Indicates the device has encountered an error state.</p>
</td>
        </tr>
        <tr id="DeviceSignal.HANGUP">
<td><h3 id="DeviceSignal.HANGUP" class="add-link hide-from-toc">HANGUP</h3></td>
            <td>268435456</td>
            <td><p>Indicates the device has hung up on the current connection.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="DEFAULT_DEVICE_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=9">DEFAULT_DEVICE_NAME</a></td>
                    <td><code>fuchsia</code></td>
                    <td><code>String</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DEVICE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=14">DEVICE_NAME_MAX</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a device name (without a null byte), based on
HOST_NAME_MAX as defined by &lt;limits.h&gt;.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>
</td>
        </tr>
        <tr id="MAX_DEVICE_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=10">MAX_DEVICE_NAME_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maxmium length for a device name</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DEVICE_PATH_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=13">MAX_DEVICE_PATH_LEN</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length of a device path</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DRIVER_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=16">MAX_DRIVER_NAME_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maxmium length for a driver name</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DRIVER_PATH_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=19">MAX_DRIVER_PATH_LEN</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length for a driver path</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
