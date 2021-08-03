<link rel="stylesheet" href="../style.css" />

[TOC]

# llcpptest.dispatcher.handle.ownership.test



## **PROTOCOLS**

## Protocol {#Protocol}
*Defined in [llcpptest.dispatcher.handle.ownership.test/dispatcher_handle_ownership.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/dispatcher_handle_ownership.test.fidl;l=12)*



### GetResource {#Protocol.GetResource}



#### Request {#Protocol.GetResource_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Protocol.GetResource_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#Resource'>Resource</a></code>
            </td>
        </tr></table>

### ResourceEvent {#Protocol.ResourceEvent}





#### Response {#Protocol.ResourceEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#Resource'>Resource</a></code>
            </td>
        </tr></table>

### SendResource {#Protocol.SendResource}



#### Request {#Protocol.SendResource_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#Resource'>Resource</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### Resource [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Resource data-text="Resource"}


*Defined in [llcpptest.dispatcher.handle.ownership.test/dispatcher_handle_ownership.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/dispatcher_handle_ownership.test.fidl;l=8)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Resource.handle">
            <td>1</td>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td>
</td>
        </tr></table>









