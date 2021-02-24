[TOC]

# fidl.test.llcpp.basictypes


## **PROTOCOLS**

## TestInterface {#TestInterface}
*Defined in [fidl.test.llcpp.basictypes/basictypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/llcpp_interop_tests/basictypes.test.fidl;l=18)*

<p>Test interface implemented by both C and LLCPP</p>

### ConsumeSimpleStruct {#fidl.test.llcpp.basictypes/TestInterface.ConsumeSimpleStruct}

<p>Verifies that all the handles are valid channels, then returns
<code>ZX_OK</code> and loops back the field member. Otherwise, returns an error.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>arg</code></td>
            <td>
                <code><a class='link' href='#SimpleStruct'>SimpleStruct</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**

### SimpleStruct {#SimpleStruct}
*Defined in [fidl.test.llcpp.basictypes/basictypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/llcpp_interop_tests/basictypes.test.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SimpleStruct.field">
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SimpleStruct.ep">
            <td><code>ep</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SimpleStruct.arr">
            <td><code>arr</code></td>
            <td>
                <code>[5]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













