[TOC]

# bindingstest


## **PROTOCOLS**

## Test1 {#Test1}
*Defined in [bindingstest/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/component/test.test.fidl;l=9)*


### Echo {#bindingstest/Test1.Echo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### EchoHandleRights {#bindingstest/Test1.EchoHandleRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;port&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### EmptyResponse {#bindingstest/Test1.EmptyResponse}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NoResponse {#bindingstest/Test1.NoResponse}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Surprise {#bindingstest/Test1.Surprise}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**













