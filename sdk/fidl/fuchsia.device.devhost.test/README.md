[TOC]

# fuchsia.device.devhost.test


## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.devhost.test/test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/dev/test/devhost-test/test.fidl#9)*


### AddChildDevice {#AddChildDevice}

<p>Add child test device</p>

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
                <code><a class='link' href='#TestDevice_AddChildDevice_Result'>TestDevice_AddChildDevice_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_AddChildDevice_Response {#TestDevice_AddChildDevice_Response}
*Defined in [fuchsia.device.devhost.test/test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/dev/test/devhost-test/test.fidl#11)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.device.devhost.test/test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/dev/test/devhost-test/test.fidl#11)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddChildDevice_Result'>TestDevice_AddChildDevice_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TestDevice_AddChildDevice_Result {#TestDevice_AddChildDevice_Result}
*Defined in [fuchsia.device.devhost.test/test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/dev/test/devhost-test/test.fidl#11)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddChildDevice_Response'>TestDevice_AddChildDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>









