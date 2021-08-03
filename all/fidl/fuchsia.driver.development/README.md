<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.driver.development



## **PROTOCOLS**

## DriverDevelopment {#DriverDevelopment}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=120)*

<p>Interface for developing and debugging drivers.
This interface should only be used for development and disabled in release builds.</p>


### GetDeviceInfo {#DriverDevelopment.GetDeviceInfo}

<p>Returns the list of devices that are running on the system.
If a |device_filter| is provided, the returned list will be filtered to
only include devices specified in the filter.
ZX_ERR_NOT_FOUND indicates that there is no device matching the given path for at least one
device in |device_filter|.
ZX_ERR_BAD_PATH indicates that the given path is not valid.
ZX_ERR_BUFFER_TOO_SMALL indicates either that the given path is too long,
or that the device has more than the maximum number of properties (PROPERTIES_MAX).</p>


#### Request {#DriverDevelopment.GetDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_filter</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>


#### Response {#DriverDevelopment.GetDeviceInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_GetDeviceInfo_Result'>DriverDevelopment_GetDeviceInfo_Result</a></code>
            </td>
        </tr></table>

### GetDriverInfo {#DriverDevelopment.GetDriverInfo}

<p>Returns a list of all drivers that are known to the system.
If a |driver_filter| is provided, the returned list will be filtered to
only include drivers specified in the filter.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path for at least
one driver in |driver_filter|.
ZX_ERR_BUFFER_TOO_SMALL indicates that the driver's bind program is longer than the
maximum number of instructions (BIND_PROGRAM_INSTRUCTIONS_MAX).</p>


#### Request {#DriverDevelopment.GetDriverInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_filter</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>


#### Response {#DriverDevelopment.GetDriverInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_GetDriverInfo_Result'>DriverIndex_GetDriverInfo_Result</a></code>
            </td>
        </tr></table>

### RestartDriverHosts {#DriverDevelopment.RestartDriverHosts}

<p>Restart all Driver Hosts containing the driver specified by <code>driver path</code>.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path.</p>


#### Request {#DriverDevelopment.RestartDriverHosts_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#DriverDevelopment.RestartDriverHosts_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_RestartDriverHosts_Result'>DriverDevelopment_RestartDriverHosts_Result</a></code>
            </td>
        </tr></table>

## DriverIndex {#DriverIndex}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=102)*

<p>Interface for developing and debugging drivers.
This interface should only be used for development and disabled in release builds.</p>


### GetDriverInfo {#DriverIndex.GetDriverInfo}

<p>Returns a list of all drivers that are known to the system.
If a |driver_filter| is provided, the returned list will be filtered to
only include drivers specified in the filter.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path for at least
one driver in |driver_filter|.
ZX_ERR_BUFFER_TOO_SMALL indicates that the driver's bind program is longer than the
maximum number of instructions (BIND_PROGRAM_INSTRUCTIONS_MAX).</p>


#### Request {#DriverIndex.GetDriverInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_filter</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>


#### Response {#DriverIndex.GetDriverInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_GetDriverInfo_Result'>DriverIndex_GetDriverInfo_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DriverDevelopment_GetDeviceInfo_Response  {#DriverDevelopment_GetDeviceInfo_Response data-text="DriverDevelopment_GetDeviceInfo_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=139)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverDevelopment_GetDeviceInfo_Response.devices">
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceInfo'>DeviceInfo</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DriverDevelopment_RestartDriverHosts_Response  {#DriverDevelopment_RestartDriverHosts_Response data-text="DriverDevelopment_RestartDriverHosts_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=127)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DriverIndex_GetDriverInfo_Response  {#DriverIndex_GetDriverInfo_Response data-text="DriverIndex_GetDriverInfo_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=112)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverIndex_GetDriverInfo_Response.drivers">
            <td><code>drivers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverInfo'>DriverInfo</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### DeviceInfo  {#DeviceInfo data-text="DeviceInfo"}


*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=71)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceInfo.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID identifying the device.</p>

</td>
        </tr><tr id="DeviceInfo.parent_ids">
            <td>2</td>
            <td><code>parent_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>List of ids representing parents. If more than one, this device is a
composite device node.</p>

</td>
        </tr><tr id="DeviceInfo.child_ids">
            <td>3</td>
            <td><code>child_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>List of ids representing children.</p>

</td>
        </tr><tr id="DeviceInfo.driver_host_koid">
            <td>4</td>
            <td><code>driver_host_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>The process KOID of the driver host the driver resides within.</p>

</td>
        </tr><tr id="DeviceInfo.topological_path">
            <td>5</td>
            <td><code>topological_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The topological path of the driver. Once drivers are components, this
will also be the collection relative moniker.</p>

</td>
        </tr><tr id="DeviceInfo.bound_driver_libname">
            <td>6</td>
            <td><code>bound_driver_libname</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path to the driver shared library.</p>

</td>
        </tr><tr id="DeviceInfo.bound_driver_url">
            <td>7</td>
            <td><code>bound_driver_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceInfo.property_list">
            <td>8</td>
            <td><code>property_list</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device.manager/'>fuchsia.device.manager</a>/<a class='link' href='../fuchsia.device.manager/#DevicePropertyList'>DevicePropertyList</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceInfo.flags">
            <td>9</td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#DeviceFlags'>DeviceFlags</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DriverInfo  {#DriverInfo data-text="DriverInfo"}


*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=19)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DriverInfo.libname">
            <td>1</td>
            <td><code>libname</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path to the driver shared library.</p>

</td>
        </tr><tr id="DriverInfo.name">
            <td>2</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name of the driver, taken from the first field of the <code>ZIRCON_DRIVER</code>
macro in the driver.</p>

</td>
        </tr><tr id="DriverInfo.url">
            <td>3</td>
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>URL of the driver component's manifest. This will only be populated if
the driver is a component.</p>

</td>
        </tr><tr id="DriverInfo.bind_rules">
            <td>4</td>
            <td><code>bind_rules</code></td>
            <td>
                <code><a class='link' href='#BindRulesBytecode'>BindRulesBytecode</a></code>
            </td>
            <td><p>Bind rules which declare set of constraints to evaluate in order to
determine whether the driver indexer should bind this driver to a
device.</p>

</td>
        </tr></table>



## **UNIONS**

### BindRulesBytecode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BindRulesBytecode data-text="BindRulesBytecode"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BindRulesBytecode.bytecode_v1">
            <td><code>bytecode_v1</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.device.manager/'>fuchsia.device.manager</a>/<a class='link' href='../fuchsia.device.manager/#BindInstruction'>BindInstruction</a>&gt;[256]</code>
            </td>
            <td><p>Bind rules in the old bytecode format.</p>

</td>
        </tr><tr id="BindRulesBytecode.bytecode_v2">
            <td><code>bytecode_v2</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Bind rules in the new bytecode format.</p>

</td>
        </tr></table>

### DriverDevelopment_GetDeviceInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DriverDevelopment_GetDeviceInfo_Result data-text="DriverDevelopment_GetDeviceInfo_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=139)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverDevelopment_GetDeviceInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_GetDeviceInfo_Response'>DriverDevelopment_GetDeviceInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DriverDevelopment_GetDeviceInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DriverDevelopment_RestartDriverHosts_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DriverDevelopment_RestartDriverHosts_Result data-text="DriverDevelopment_RestartDriverHosts_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverDevelopment_RestartDriverHosts_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_RestartDriverHosts_Response'>DriverDevelopment_RestartDriverHosts_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DriverDevelopment_RestartDriverHosts_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DriverIndex_GetDriverInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DriverIndex_GetDriverInfo_Result data-text="DriverIndex_GetDriverInfo_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=112)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverIndex_GetDriverInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_GetDriverInfo_Response'>DriverIndex_GetDriverInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DriverIndex_GetDriverInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### DeviceFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DeviceFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=37)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DeviceFlags.IMMORTAL">
            <td>IMMORTAL</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="DeviceFlags.MUST_ISOLATE">
            <td>MUST_ISOLATE</td>
            <td>2</td>
            <td><p>This device requires that children are created in a
new driver_host attached to a proxy device</p>

</td>
        </tr><tr id="DeviceFlags.MULTI_BIND">
            <td>MULTI_BIND</td>
            <td>4</td>
            <td><p>This device may be bound multiple times</p>

</td>
        </tr><tr id="DeviceFlags.BOUND">
            <td>BOUND</td>
            <td>8</td>
            <td><p>This device is bound and not eligible for binding
again until unbound.  Not allowed on MULTI_BIND ctx.</p>

</td>
        </tr><tr id="DeviceFlags.DEAD">
            <td>DEAD</td>
            <td>16</td>
            <td><p>Device has been remove()'d</p>

</td>
        </tr><tr id="DeviceFlags.ALLOW_MULTI_COMPOSITE">
            <td>ALLOW_MULTI_COMPOSITE</td>
            <td>32</td>
            <td><p>This device is a fragment of a composite device and
can be part of multiple composite devices.</p>

</td>
        </tr><tr id="DeviceFlags.PROXY">
            <td>PROXY</td>
            <td>64</td>
            <td><p>Device is a proxy -- its &quot;parent&quot; is the device it's
a proxy to.</p>

</td>
        </tr><tr id="DeviceFlags.INVISIBLE">
            <td>INVISIBLE</td>
            <td>128</td>
            <td><p>Device is not visible in devfs or bindable.
Devices may be created in this state, but may not
return to this state once made visible.</p>

</td>
        </tr><tr id="DeviceFlags.SKIP_AUTOBIND">
            <td>SKIP_AUTOBIND</td>
            <td>256</td>
            <td><p>Device should not go through auto-bind process.</p>

</td>
        </tr></table>





