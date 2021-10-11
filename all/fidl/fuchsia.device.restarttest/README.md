<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.restarttest



## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.restarttest/driver.host.restart.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/bin/driver_host/driver.host.restart.fidl;l=9)*

<p>Interface for communication between tests and the test device.</p>


### GetPid {#TestDevice.GetPid}

<p>Get the pid of the driver.</p>


#### Request {#TestDevice.GetPid_Request}
&lt;EMPTY&gt;


#### Response {#TestDevice.GetPid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetPid_Result'>TestDevice_GetPid_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_GetPid_Response  {#TestDevice_GetPid_Response data-text="TestDevice_GetPid_Response"}
*Defined in [fuchsia.device.restarttest/driver.host.restart.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/bin/driver_host/driver.host.restart.fidl;l=11)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetPid_Response.pid">
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TestDevice_GetPid_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_GetPid_Result data-text="TestDevice_GetPid_Result"}
*Defined in [fuchsia.device.restarttest/driver.host.restart.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/bin/driver_host/driver.host.restart.fidl;l=11)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetPid_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetPid_Response'>TestDevice_GetPid_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_GetPid_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







