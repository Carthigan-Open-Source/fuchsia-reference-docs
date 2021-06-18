[TOC]

# fidl.rust.test.compilation.compose


## **PROTOCOLS**

## TestComposeInterface {#TestComposeInterface}
*Defined in [fidl.rust.test.compilation.compose/compilation_compose.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation_compose.test.fidl;l=10)*


### TestErrorMethod {#TestComposeInterface.TestErrorMethod}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>arg</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestInterface_TestErrorMethod_Result'>TestInterface_TestErrorMethod_Result</a></code>
            </td>
        </tr></table>

### TestMethod {#TestComposeInterface.TestMethod}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>

### TestNameClashesEvent {#TestComposeInterface.TestNameClashesEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>header</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### TestNameClashesOneWay {#TestComposeInterface.TestNameClashesOneWay}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>header</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### TestNameClashesTwoWay {#TestComposeInterface.TestNameClashesTwoWay}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>header</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>header</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### TestNewMethod {#TestComposeInterface.TestNewMethod}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>

### TestNullableXUnion {#TestComposeInterface.TestNullableXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestXUnion'>TestXUnion</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='../fidl.rust.test.compilation/'>fidl.rust.test.compilation</a>/<a class='link' href='../fidl.rust.test.compilation/#TestXUnion'>TestXUnion</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**

### Result {#Result}
*Defined in [fidl.rust.test.compilation.compose/compilation_compose.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation_compose.test.fidl;l=18)*

<p>Same type name as the one we have a dep on.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Result.ensure_that_type_named_result_compiles">
            <td><code>ensure_that_type_named_result_compiles</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













