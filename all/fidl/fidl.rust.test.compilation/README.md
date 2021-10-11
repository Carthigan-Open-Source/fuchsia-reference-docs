<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.rust.test.compilation



## **PROTOCOLS**

## TestInterface {#TestInterface}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=19)*



### TestErrorMethod {#TestInterface.TestErrorMethod}



#### Request {#TestInterface.TestErrorMethod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>arg</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#TestInterface.TestErrorMethod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestInterface_TestErrorMethod_Result'>TestInterface_TestErrorMethod_Result</a></code>
            </td>
        </tr></table>

### TestMethod {#TestInterface.TestMethod}



#### Request {#TestInterface.TestMethod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>


#### Response {#TestInterface.TestMethod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>

### TestNameClashesEvent {#TestInterface.TestNameClashesEvent}





#### Response {#TestInterface.TestNameClashesEvent_Response}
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

### TestNameClashesOneWay {#TestInterface.TestNameClashesOneWay}



#### Request {#TestInterface.TestNameClashesOneWay_Request}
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



### TestNameClashesTwoWay {#TestInterface.TestNameClashesTwoWay}



#### Request {#TestInterface.TestNameClashesTwoWay_Request}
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


#### Response {#TestInterface.TestNameClashesTwoWay_Response}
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

### TestNullableXUnion {#TestInterface.TestNullableXUnion}



#### Request {#TestInterface.TestNullableXUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='#TestXUnion'>TestXUnion</a>?</code>
            </td>
        </tr></table>


#### Response {#TestInterface.TestNullableXUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_x_union</code></td>
            <td>
                <code><a class='link' href='#TestXUnion'>TestXUnion</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**

### HasBigArray  {#HasBigArray data-text="HasBigArray"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=55)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HasBigArray.big_arr">
            <td><code>big_arr</code></td>
            <td>
                <code>uint8[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HasHostFidlHandleStubbing [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HasHostFidlHandleStubbing data-text="HasHostFidlHandleStubbing"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=68)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HasHostFidlHandleStubbing.log">
            <td><code>log</code></td>
            <td>
                <code>handle&lt;debuglog&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Result  {#Result data-text="Result"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=64)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Result.ensure_that_type_named_result_compiles">
            <td><code>ensure_that_type_named_result_compiles</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestInterface_TestErrorMethod_Response  {#TestInterface_TestErrorMethod_Response data-text="TestInterface_TestErrorMethod_Response"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=32)*




&lt;EMPTY&gt;



## **ENUMS**

### ErrorReturn [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ErrorReturn}
Type: <code>uint32</code>

*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorReturn.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ErrorReturn.CHANGED">
            <td><code>CHANGED</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### HasStructWithBigArray [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#HasStructWithBigArray data-text="HasStructWithBigArray"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=59)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="HasStructWithBigArray.variant">
            <td>1</td>
            <td><code>variant</code></td>
            <td>
                <code><a class='link' href='#HasBigArray'>HasBigArray</a></code>
            </td>
            <td>
</td>
        </tr><tr id="HasStructWithBigArray.variant2">
            <td>2</td>
            <td><code>variant2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>

### TestInterface_TestErrorMethod_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestInterface_TestErrorMethod_Result data-text="TestInterface_TestErrorMethod_Result"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=32)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestInterface_TestErrorMethod_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestInterface_TestErrorMethod_Response'>TestInterface_TestErrorMethod_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestInterface_TestErrorMethod_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ErrorReturn'>ErrorReturn</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestXUnion data-text="TestXUnion"}
*Defined in [fidl.rust.test.compilation/compilation.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=8)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestXUnion.variant">
            <td>1</td>
            <td><code>variant</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ERROR_RETURN_CONST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/compilation_tests/compilation.test.fidl;l=17">ERROR_RETURN_CONST</a></td>
            
            <td>
</td>
        </tr>
    
</table>



