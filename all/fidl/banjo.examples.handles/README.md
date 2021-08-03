<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.handles



## **PROTOCOLS**

## Doer {#Doer}
*Defined in [banjo.examples.handles/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/handles.test.fidl;l=14)*



### DoSomething {#Doer.DoSomething}



#### Request {#Doer.DoSomething_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>the_handle</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Doer.DoSomething_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DoSomethingElse {#Doer.DoSomethingElse}



#### Request {#Doer.DoSomethingElse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>the_handle_too</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Doer.DoSomethingElse_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Container [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Container data-text="Container"}
*Defined in [banjo.examples.handles/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/handles.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Container.a_handle">
            <td><code>a_handle</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Container.another_handle">
            <td><code>another_handle</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













