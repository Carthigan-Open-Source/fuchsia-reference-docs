<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.coding.fuchsia

<p>This library is for types only supported on fuchsia.
Where possible, new definitions should go into extra_messages.test.fidl
instead.</p>


## **PROTOCOLS**

## Arrays {#Arrays}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=40)*



### ArrayOfArrayOfNonnullableHandles {#Arrays.ArrayOfArrayOfNonnullableHandles}



#### Request {#Arrays.ArrayOfArrayOfNonnullableHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>



### ArrayOfNonnullableHandles {#Arrays.ArrayOfNonnullableHandles}



#### Request {#Arrays.ArrayOfNonnullableHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
        </tr></table>



### ArrayOfNullableHandles {#Arrays.ArrayOfNullableHandles}



#### Request {#Arrays.ArrayOfNullableHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
        </tr></table>



### OutOfLineArrayOfNonnullableHandles {#Arrays.OutOfLineArrayOfNonnullableHandles}



#### Request {#Arrays.OutOfLineArrayOfNonnullableHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code><a class='link' href='#NonnullableHandleArray'>NonnullableHandleArray</a>?</code>
            </td>
        </tr></table>



## Example {#Example}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=21)*



### OnEvent {#Example.OnEvent}





#### Response {#Example.OnEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OnResourceEvent {#Example.OnResourceEvent}





#### Response {#Example.OnResourceEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>

### OneWay {#Example.OneWay}



#### Request {#Example.OneWay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### TwoWay {#Example.TwoWay}



#### Request {#Example.TwoWay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Example.TwoWay_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## Handles {#Handles}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=11)*



### MultipleNonnullableHandles {#Handles.MultipleNonnullableHandles}



#### Request {#Handles.MultipleNonnullableHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data0</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>data1</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>data2</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### MultipleNullableHandles {#Handles.MultipleNullableHandles}



#### Request {#Handles.MultipleNullableHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data0</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr><tr>
            <td><code>data1</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr><tr>
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr><tr>
            <td><code>data2</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### NonnullableHandle {#Handles.NonnullableHandle}



#### Request {#Handles.NonnullableHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>



## LinearizerTest {#LinearizerTest}
*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=11)*



### VectorOfString {#LinearizerTest.VectorOfString}



#### Request {#LinearizerTest.VectorOfString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>



### VectorOfUint32 {#LinearizerTest.VectorOfUint32}



#### Request {#LinearizerTest.VectorOfUint32_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>



## Llcpp {#Llcpp}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=12)*



### Action {#Llcpp.Action}



#### Request {#Llcpp.Action_Request}
&lt;EMPTY&gt;


#### Response {#Llcpp.Action_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### EnumAction {#Llcpp.EnumAction}



#### Request {#Llcpp.EnumAction_Request}
&lt;EMPTY&gt;


#### Response {#Llcpp.EnumAction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#TestEnum'>TestEnum</a></code>
            </td>
        </tr></table>

## Simple {#Simple}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=38)*



### Close {#Simple.Close}

<p>Never actually replies.  Just closes instead.</p>


#### Request {#Simple.Close_Request}
&lt;EMPTY&gt;


#### Response {#Simple.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### Echo {#Simple.Echo}

<p>Replies with the value requested.</p>


#### Request {#Simple.Echo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#Simple.Echo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reply</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

## Strings {#Strings}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=55)*



### Bounded32NonnullableString {#Strings.Bounded32NonnullableString}



#### Request {#Strings.Bounded32NonnullableString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>



### Bounded32NullableString {#Strings.Bounded32NullableString}



#### Request {#Strings.Bounded32NullableString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>



### MultipleNonnullableStrings {#Strings.MultipleNonnullableStrings}



#### Request {#Strings.MultipleNonnullableStrings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>s1</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### MultipleNullableStrings {#Strings.MultipleNullableStrings}



#### Request {#Strings.MultipleNullableStrings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr><tr>
            <td><code>s1</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>



### UnboundedNonnullableString {#Strings.UnboundedNonnullableString}



#### Request {#Strings.UnboundedNonnullableString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### UnboundedNullableString {#Strings.UnboundedNullableString}



#### Request {#Strings.UnboundedNullableString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>



## Structs {#Structs}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=210)*



### Inline {#Structs.Inline}



#### Request {#Structs.Inline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>l0</code></td>
            <td>
                <code><a class='link' href='#Inline0'>Inline0</a></code>
            </td>
        </tr></table>



### OutOfLine {#Structs.OutOfLine}



#### Request {#Structs.OutOfLine_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>l0</code></td>
            <td>
                <code><a class='link' href='#OutOfLine0'>OutOfLine0</a></code>
            </td>
        </tr></table>



## Unions {#Unions}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=141)*



### MultipleHandlesUnion {#Unions.MultipleHandlesUnion}



#### Request {#Unions.MultipleHandlesUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MultipleHandlesUnion'>MultipleHandlesUnion</a></code>
            </td>
        </tr></table>



### MultipleHandlesUnionPointer {#Unions.MultipleHandlesUnionPointer}



#### Request {#Unions.MultipleHandlesUnionPointer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MultipleHandlesUnion'>MultipleHandlesUnion</a>?</code>
            </td>
        </tr></table>



### Recursion {#Unions.Recursion}



#### Request {#Unions.Recursion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurse'>MaybeRecurse</a></code>
            </td>
        </tr></table>



### SingleHandleUnion {#Unions.SingleHandleUnion}



#### Request {#Unions.SingleHandleUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleHandleUnion'>SingleHandleUnion</a></code>
            </td>
        </tr></table>



### SingleHandleUnionPointer {#Unions.SingleHandleUnionPointer}



#### Request {#Unions.SingleHandleUnionPointer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleHandleUnion'>SingleHandleUnion</a></code>
            </td>
        </tr></table>



## Vectors {#Vectors}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=78)*



### Bounded32NonnullableVectorOfHandles {#Vectors.Bounded32NonnullableVectorOfHandles}



#### Request {#Vectors.Bounded32NonnullableVectorOfHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;[32]</code>
            </td>
        </tr></table>



### Bounded32NonnullableVectorOfUint32s {#Vectors.Bounded32NonnullableVectorOfUint32s}



#### Request {#Vectors.Bounded32NonnullableVectorOfUint32s_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[32]</code>
            </td>
        </tr></table>



### Bounded32NullableVectorOfHandles {#Vectors.Bounded32NullableVectorOfHandles}



#### Request {#Vectors.Bounded32NullableVectorOfHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;[32]?</code>
            </td>
        </tr></table>



### Bounded32NullableVectorOfUint32s {#Vectors.Bounded32NullableVectorOfUint32s}



#### Request {#Vectors.Bounded32NullableVectorOfUint32s_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[32]?</code>
            </td>
        </tr></table>



### MultipleNonnullableVectorsOfHandles {#Vectors.MultipleNonnullableVectorsOfHandles}



#### Request {#Vectors.MultipleNonnullableVectorsOfHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>vh1</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr></table>



### MultipleNonnullableVectorsOfUint32s {#Vectors.MultipleNonnullableVectorsOfUint32s}



#### Request {#Vectors.MultipleNonnullableVectorsOfUint32s_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr><tr>
            <td><code>vu1</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>



### MultipleNullableVectorsOfHandles {#Vectors.MultipleNullableVectorsOfHandles}



#### Request {#Vectors.MultipleNullableVectorsOfHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;?</code>
            </td>
        </tr><tr>
            <td><code>vh1</code></td>
            <td>
                <code>vector&lt;handle&gt;?</code>
            </td>
        </tr></table>



### MultipleNullableVectorsOfUint32s {#Vectors.MultipleNullableVectorsOfUint32s}



#### Request {#Vectors.MultipleNullableVectorsOfUint32s_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;?</code>
            </td>
        </tr><tr>
            <td><code>vu1</code></td>
            <td>
                <code>vector&lt;uint32&gt;?</code>
            </td>
        </tr></table>



### UnboundedNonnullableVectorOfHandles {#Vectors.UnboundedNonnullableVectorOfHandles}



#### Request {#Vectors.UnboundedNonnullableVectorOfHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr></table>



### UnboundedNonnullableVectorOfUint32s {#Vectors.UnboundedNonnullableVectorOfUint32s}



#### Request {#Vectors.UnboundedNonnullableVectorOfUint32s_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>



### UnboundedNullableVectorOfHandles {#Vectors.UnboundedNullableVectorOfHandles}



#### Request {#Vectors.UnboundedNullableVectorOfHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;?</code>
            </td>
        </tr></table>



### UnboundedNullableVectorOfUint32s {#Vectors.UnboundedNullableVectorOfUint32s}



#### Request {#Vectors.UnboundedNullableVectorOfUint32s_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;?</code>
            </td>
        </tr></table>





## **STRUCTS**

### Inline0 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Inline0 data-text="Inline0"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=176)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline0.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline0.L1">
            <td><code>L1</code></td>
            <td>
                <code><a class='link' href='#Inline1'>Inline1</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline0.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Inline1 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Inline1 data-text="Inline1"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=170)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline1.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline1.l2">
            <td><code>l2</code></td>
            <td>
                <code><a class='link' href='#Inline2'>Inline2</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline1.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Inline2 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Inline2 data-text="Inline2"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=164)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline2.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline2.l3">
            <td><code>l3</code></td>
            <td>
                <code><a class='link' href='#Inline3'>Inline3</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline2.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Inline3 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Inline3 data-text="Inline3"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=159)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline3.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Inline3.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MaybeRecurseHelper [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MaybeRecurseHelper data-text="MaybeRecurseHelper"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=137)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MaybeRecurseHelper.more">
            <td><code>more</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurse'>MaybeRecurse</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NonnullableHandleArray [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NonnullableHandleArray data-text="NonnullableHandleArray"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=36)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NonnullableHandleArray.handles">
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine0 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#OutOfLine0 data-text="OutOfLine0"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=202)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine0.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.l1_absent">
            <td><code>l1_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.l1_inline">
            <td><code>l1_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.l1_present">
            <td><code>l1_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine1 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#OutOfLine1 data-text="OutOfLine1"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=194)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine1.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.l2_present">
            <td><code>l2_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.l2_inline">
            <td><code>l2_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.l2_absent">
            <td><code>l2_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine2 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#OutOfLine2 data-text="OutOfLine2"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=187)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine2.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine2.l3_present">
            <td><code>l3_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine2.l3_absent">
            <td><code>l3_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine2.l3_inline">
            <td><code>l3_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine3 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#OutOfLine3 data-text="OutOfLine3"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=182)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine3.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="OutOfLine3.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithHandle [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StructWithHandle data-text="StructWithHandle"}
*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=20)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithHandle.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithHandle.foo">
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithManyHandles [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StructWithManyHandles data-text="StructWithManyHandles"}
*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=25)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithManyHandles.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithManyHandles.h2">
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithManyHandles.hs">
            <td><code>hs</code></td>
            <td>
                <code>vector&lt;handle&gt;[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### TestEnum [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TestEnum}
Type: <code>uint32</code>

*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TestEnum.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### SmallerTableOfStructWithHandle [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SmallerTableOfStructWithHandle data-text="SmallerTableOfStructWithHandle"}


*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=36)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SmallerTableOfStructWithHandle.">
            <td>1</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SmallerTableOfStructWithHandle.b">
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StructWithManyHandles'>StructWithManyHandles</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TableOfStructWithHandle [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TableOfStructWithHandle data-text="TableOfStructWithHandle"}


*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=31)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TableOfStructWithHandle.a">
            <td>1</td>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#StructWithHandle'>StructWithHandle</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TableOfStructWithHandle.b">
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StructWithManyHandles'>StructWithManyHandles</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### MaybeRecurse [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MaybeRecurse data-text="MaybeRecurse"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=131)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MaybeRecurse.h">
            <td>1</td>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="MaybeRecurse.more">
            <td>2</td>
            <td><code>more</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurseHelper'>MaybeRecurseHelper</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MultipleHandlesUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MultipleHandlesUnion data-text="MultipleHandlesUnion"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=125)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MultipleHandlesUnion.h">
            <td>1</td>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="MultipleHandlesUnion.hs">
            <td>2</td>
            <td><code>hs</code></td>
            <td>
                <code>handle[2]</code>
            </td>
            <td>
</td>
        </tr><tr id="MultipleHandlesUnion.hss">
            <td>3</td>
            <td><code>hss</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td>
</td>
        </tr></table>

### SingleHandleUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SingleHandleUnion data-text="SingleHandleUnion"}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/messages.test.fidl;l=121)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="SingleHandleUnion.h0">
            <td>1</td>
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr></table>







