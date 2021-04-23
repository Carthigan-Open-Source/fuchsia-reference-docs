[TOC]

# llcpptest.dispatcher.handle.ownership.test


## **PROTOCOLS**

## Protocol {#Protocol}
*Defined in [llcpptest.dispatcher.handle.ownership.test/dispatcher_handle_ownership.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/dispatcher_handle_ownership.test.fidl;l=13)*


### GetResource {#llcpptest.dispatcher.handle.ownership.test/Protocol.GetResource}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#Resource'>Resource</a></code>
            </td>
        </tr></table>

### ResourceEvent {#llcpptest.dispatcher.handle.ownership.test/Protocol.ResourceEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#Resource'>Resource</a></code>
            </td>
        </tr></table>

### SendResource {#llcpptest.dispatcher.handle.ownership.test/Protocol.SendResource}


#### Request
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

### Resource {#Resource}


*Defined in [llcpptest.dispatcher.handle.ownership.test/dispatcher_handle_ownership.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/dispatcher_handle_ownership.test.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Resource.handle">
            <td>1</td>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr></table>









