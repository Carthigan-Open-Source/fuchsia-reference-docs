[TOC]

# fuchsia.driver.development


## **PROTOCOLS**

## DriverDevelopment {#DriverDevelopment}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=21)*

<p>Interface for developing and debugging drivers.
This interface should only be used for development and disabled in release builds.</p>

### GetBindRules {#DriverDevelopment.GetBindRules}

<p>Returns the bind program of the given driver.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path.
ZX_ERR_BUFFER_TOO_SMALL indicates that the driver's bind program is longer than the
maximum number of instructions (BIND_PROGRAM_INSTRUCTIONS_MAX).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_GetBindRules_Result'>DriverDevelopment_GetBindRules_Result</a></code>
            </td>
        </tr></table>

### GetDeviceProperties {#DriverDevelopment.GetDeviceProperties}

<p>Returns the list of properties of the given device.
ZX_ERR_NOT_FOUND indicates that there is no device matching the given path.
ZX_ERR_BAD_PATH indicates that the given path is not valid.
ZX_ERR_BUFFER_TOO_SMALL indicates either that the given path is too long,
or that the device has more than the maximum number of properties (PROPERTIES_MAX).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_GetDeviceProperties_Result'>DriverDevelopment_GetDeviceProperties_Result</a></code>
            </td>
        </tr></table>

### RestartDriverHosts {#DriverDevelopment.RestartDriverHosts}

<p>Restart all Driver Hosts containing the driver specified by <code>driver path</code>.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_RestartDriverHosts_Result'>DriverDevelopment_RestartDriverHosts_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DriverDevelopment_GetBindRules_Response {#DriverDevelopment_GetBindRules_Response}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverDevelopment_GetBindRules_Response.bind_rules">
            <td><code>bind_rules</code></td>
            <td>
                <code><a class='link' href='#BindRulesBytecode'>BindRulesBytecode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DriverDevelopment_GetDeviceProperties_Response {#DriverDevelopment_GetDeviceProperties_Response}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverDevelopment_GetDeviceProperties_Response.property_list">
            <td><code>property_list</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device.manager/'>fuchsia.device.manager</a>/<a class='link' href='../fuchsia.device.manager/#DevicePropertyList'>DevicePropertyList</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DriverDevelopment_RestartDriverHosts_Response {#DriverDevelopment_RestartDriverHosts_Response}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### BindRulesBytecode {#BindRulesBytecode}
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

### DriverDevelopment_GetBindRules_Result {#DriverDevelopment_GetBindRules_Result}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=31)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverDevelopment_GetBindRules_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_GetBindRules_Response'>DriverDevelopment_GetBindRules_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DriverDevelopment_GetBindRules_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DriverDevelopment_GetDeviceProperties_Result {#DriverDevelopment_GetDeviceProperties_Result}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=40)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverDevelopment_GetDeviceProperties_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_GetDeviceProperties_Response'>DriverDevelopment_GetDeviceProperties_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DriverDevelopment_GetDeviceProperties_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DriverDevelopment_RestartDriverHosts_Result {#DriverDevelopment_RestartDriverHosts_Result}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=24)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverDevelopment_RestartDriverHosts_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverDevelopment_RestartDriverHosts_Response'>DriverDevelopment_RestartDriverHosts_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DriverDevelopment_RestartDriverHosts_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







