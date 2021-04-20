[TOC]

# llcpptest.handlerights.test


## **PROTOCOLS**

## HandleRights {#HandleRights}
*Defined in [llcpptest.handlerights.test/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/handle_rights.test.fidl;l=9)*


### AsyncGetHandleWithTooFewRights {#llcpptest.handlerights.test/HandleRights.AsyncGetHandleWithTooFewRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### AsyncGetHandleWithTooManyRights {#llcpptest.handlerights.test/HandleRights.AsyncGetHandleWithTooManyRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### AsyncGetHandleWithWrongType {#llcpptest.handlerights.test/HandleRights.AsyncGetHandleWithWrongType}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### SendChannel {#llcpptest.handlerights.test/HandleRights.SendChannel}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SendEventWithTransferAndSignal {#llcpptest.handlerights.test/HandleRights.SendEventWithTransferAndSignal}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SyncGetHandleWithTooFewRights {#llcpptest.handlerights.test/HandleRights.SyncGetHandleWithTooFewRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### SyncGetHandleWithTooManyRights {#llcpptest.handlerights.test/HandleRights.SyncGetHandleWithTooManyRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### SyncGetHandleWithWrongType {#llcpptest.handlerights.test/HandleRights.SyncGetHandleWithWrongType}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













