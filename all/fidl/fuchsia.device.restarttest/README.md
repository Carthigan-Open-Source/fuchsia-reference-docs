[TOC]

# fuchsia.device.restarttest


## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.restarttest/driver.host.restart.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/bin/driver_host/driver.host.restart.fidl;l=10)*

<p>Interface for communication between tests and the test device.</p>

### GetPid {#fuchsia.device.restarttest/TestDevice.GetPid}

<p>Get the pid of the driver.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetPid_Result'>TestDevice_GetPid_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_GetPid_Response {#TestDevice_GetPid_Response}
*Defined in [fuchsia.device.restarttest/driver.host.restart.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/bin/driver_host/driver.host.restart.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetPid_Response.pid">
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TestDevice_GetPid_Result {#TestDevice_GetPid_Result}
*Defined in [fuchsia.device.restarttest/driver.host.restart.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/bin/driver_host/driver.host.restart.fidl;l=12)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetPid_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetPid_Response'>TestDevice_GetPid_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetPid_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







