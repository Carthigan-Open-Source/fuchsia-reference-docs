<link rel="stylesheet" href="../style.css" />

[TOC]

# llcpptest.handlerights.test



## **PROTOCOLS**

## HandleRights {#HandleRights}
*Defined in [llcpptest.handlerights.test/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_rights.test.fidl;l=8)*



### AsyncGetHandleWithTooFewRights {#HandleRights.AsyncGetHandleWithTooFewRights}



#### Request {#HandleRights.AsyncGetHandleWithTooFewRights_Request}
&lt;EMPTY&gt;


#### Response {#HandleRights.AsyncGetHandleWithTooFewRights_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### AsyncGetHandleWithTooManyRights {#HandleRights.AsyncGetHandleWithTooManyRights}



#### Request {#HandleRights.AsyncGetHandleWithTooManyRights_Request}
&lt;EMPTY&gt;


#### Response {#HandleRights.AsyncGetHandleWithTooManyRights_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### AsyncGetHandleWithWrongType {#HandleRights.AsyncGetHandleWithWrongType}



#### Request {#HandleRights.AsyncGetHandleWithWrongType_Request}
&lt;EMPTY&gt;


#### Response {#HandleRights.AsyncGetHandleWithWrongType_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### SendChannel {#HandleRights.SendChannel}



#### Request {#HandleRights.SendChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SendEventWithTransferAndSignal {#HandleRights.SendEventWithTransferAndSignal}



#### Request {#HandleRights.SendEventWithTransferAndSignal_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SyncGetHandleWithTooFewRights {#HandleRights.SyncGetHandleWithTooFewRights}



#### Request {#HandleRights.SyncGetHandleWithTooFewRights_Request}
&lt;EMPTY&gt;


#### Response {#HandleRights.SyncGetHandleWithTooFewRights_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### SyncGetHandleWithTooManyRights {#HandleRights.SyncGetHandleWithTooManyRights}



#### Request {#HandleRights.SyncGetHandleWithTooManyRights_Request}
&lt;EMPTY&gt;


#### Response {#HandleRights.SyncGetHandleWithTooManyRights_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### SyncGetHandleWithWrongType {#HandleRights.SyncGetHandleWithWrongType}



#### Request {#HandleRights.SyncGetHandleWithWrongType_Request}
&lt;EMPTY&gt;


#### Response {#HandleRights.SyncGetHandleWithWrongType_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













