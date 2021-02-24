[TOC]

# fuchsia.device.inspect.test


## **PROTOCOLS**

## TestInspect {#TestInspect}
*Defined in [fuchsia.device.inspect.test/inspect.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/driver-inspect-test/inspect.test.fidl;l=9)*


### ModifyInspect {#fuchsia.device.inspect.test/TestInspect.ModifyInspect}

<p>Modify the device's inspect data</p>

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
                <code><a class='link' href='#TestInspect_ModifyInspect_Result'>TestInspect_ModifyInspect_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestInspect_ModifyInspect_Response {#TestInspect_ModifyInspect_Response}
*Defined in [fuchsia.device.inspect.test/inspect.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/driver-inspect-test/inspect.test.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### TestInspect_ModifyInspect_Result {#TestInspect_ModifyInspect_Result}
*Defined in [fuchsia.device.inspect.test/inspect.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/driver-inspect-test/inspect.test.fidl;l=11)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestInspect_ModifyInspect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestInspect_ModifyInspect_Response'>TestInspect_ModifyInspect_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestInspect_ModifyInspect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







