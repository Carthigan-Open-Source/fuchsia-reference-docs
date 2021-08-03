<link rel="stylesheet" href="../style.css" />

[TOC]

# bindingstest



## **PROTOCOLS**

## Test1 {#Test1}
*Defined in [bindingstest/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/component/test.test.fidl;l=8)*



### Echo {#Test1.Echo}



#### Request {#Test1.Echo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response {#Test1.Echo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### EchoHandleRights {#Test1.EchoHandleRights}



#### Request {#Test1.EchoHandleRights_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;port&gt;</code>
            </td>
        </tr></table>


#### Response {#Test1.EchoHandleRights_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### EmptyResponse {#Test1.EmptyResponse}



#### Request {#Test1.EmptyResponse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test1.EmptyResponse_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NoResponse {#Test1.NoResponse}



#### Request {#Test1.NoResponse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Surprise {#Test1.Surprise}





#### Response {#Test1.Surprise_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### TooManyBytesInResponse {#Test1.TooManyBytesInResponse}



#### Request {#Test1.TooManyBytesInResponse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test1.TooManyBytesInResponse_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### TooManyHandlesInResponse {#Test1.TooManyHandlesInResponse}



#### Request {#Test1.TooManyHandlesInResponse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test1.TooManyHandlesInResponse_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













