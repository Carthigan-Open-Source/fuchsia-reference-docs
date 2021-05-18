[TOC]

# fidl.rust.test.external


## **PROTOCOLS**

## EchoHandleProtocol {#EchoHandleProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=14)*


### EchoHandleRequestReducedRights {#EchoHandleProtocol.EchoHandleRequestReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleRequestResponseReducedRights {#EchoHandleProtocol.EchoHandleRequestResponseReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleRequestSameRights {#EchoHandleProtocol.EchoHandleRequestSameRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleResponseReducedRights {#EchoHandleProtocol.EchoHandleResponseReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleResponseSameRights {#EchoHandleProtocol.EchoHandleResponseSameRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

## ErrorSyntaxProtocol {#ErrorSyntaxProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=29)*


### TestErrorSyntax {#ErrorSyntaxProtocol.TestErrorSyntax}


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
                <code><a class='link' href='#ErrorSyntaxProtocol_TestErrorSyntax_Result'>ErrorSyntaxProtocol_TestErrorSyntax_Result</a></code>
            </td>
        </tr></table>

## PushEventProtocol {#PushEventProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=24)*


### PushEventReducedRights {#PushEventProtocol.PushEventReducedRights}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### PushEventSameRights {#PushEventProtocol.PushEventSameRights}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

## SendHandleProtocol {#SendHandleProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=9)*


### SendHandleReducedRights {#SendHandleProtocol.SendHandleReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SendHandleSameRights {#SendHandleProtocol.SendHandleSameRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### ErrorSyntaxProtocol_TestErrorSyntax_Response {#ErrorSyntaxProtocol_TestErrorSyntax_Response}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorSyntaxProtocol_TestErrorSyntax_Response.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### ErrorSyntaxProtocol_TestErrorSyntax_Result {#ErrorSyntaxProtocol_TestErrorSyntax_Result}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ErrorSyntaxProtocol_TestErrorSyntax_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxProtocol_TestErrorSyntax_Response'>ErrorSyntaxProtocol_TestErrorSyntax_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ErrorSyntaxProtocol_TestErrorSyntax_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>







