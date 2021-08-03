<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.environment.test



## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.environment.test/environment.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-environment-test/environment.test.fidl;l=6)*



### GetServiceList {#TestDevice.GetServiceList}

<p>Returns a list of all services available under /svc/.</p>


#### Request {#TestDevice.GetServiceList_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TestDevice.GetServiceList_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













