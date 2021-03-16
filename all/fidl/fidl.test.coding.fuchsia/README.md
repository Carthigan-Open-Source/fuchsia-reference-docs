[TOC]

# fidl.test.coding.fuchsia

<p>This library is for types only supported on fuchsia.
Where possible, new definitions should go into extra_messages.test.fidl
instead.</p>

## **PROTOCOLS**

## Arrays {#Arrays}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=25)*


### ArrayOfArrayOfNonnullableHandles {#fidl.test.coding.fuchsia/Arrays.ArrayOfArrayOfNonnullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>



### ArrayOfNonnullableHandles {#fidl.test.coding.fuchsia/Arrays.ArrayOfNonnullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
        </tr></table>



### ArrayOfNullableHandles {#fidl.test.coding.fuchsia/Arrays.ArrayOfNullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
        </tr></table>



### OutOfLineArrayOfNonnullableHandles {#fidl.test.coding.fuchsia/Arrays.OutOfLineArrayOfNonnullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code><a class='link' href='#NonnullableHandleArray'>NonnullableHandleArray</a>?</code>
            </td>
        </tr></table>



## Example {#Example}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=18)*


### OnEvent {#fidl.test.coding.fuchsia/Example.OnEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OneWay {#fidl.test.coding.fuchsia/Example.OneWay}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### TwoWay {#fidl.test.coding.fuchsia/Example.TwoWay}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## Handles {#Handles}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=12)*


### MultipleNonnullableHandles {#fidl.test.coding.fuchsia/Handles.MultipleNonnullableHandles}


#### Request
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



### MultipleNullableHandles {#fidl.test.coding.fuchsia/Handles.MultipleNullableHandles}


#### Request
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



### NonnullableHandle {#fidl.test.coding.fuchsia/Handles.NonnullableHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>



## LinearizerTest {#LinearizerTest}
*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=12)*


### VectorOfString {#fidl.test.coding.fuchsia/LinearizerTest.VectorOfString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>



### VectorOfUint32 {#fidl.test.coding.fuchsia/LinearizerTest.VectorOfUint32}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>



## Llcpp {#Llcpp}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=13)*


### Action {#fidl.test.coding.fuchsia/Llcpp.Action}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### EnumAction {#fidl.test.coding.fuchsia/Llcpp.EnumAction}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#TestEnum'>TestEnum</a></code>
            </td>
        </tr></table>

## Simple {#Simple}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=24)*


### Close {#fidl.test.coding.fuchsia/Simple.Close}

<p>Never actually replies.  Just closes instead.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### Echo {#fidl.test.coding.fuchsia/Simple.Echo}

<p>Replies with the value requested.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reply</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

## Strings {#Strings}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=32)*


### Bounded32NonnullableString {#fidl.test.coding.fuchsia/Strings.Bounded32NonnullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>



### Bounded32NullableString {#fidl.test.coding.fuchsia/Strings.Bounded32NullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>



### MultipleNonnullableStrings {#fidl.test.coding.fuchsia/Strings.MultipleNonnullableStrings}


#### Request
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



### MultipleNullableStrings {#fidl.test.coding.fuchsia/Strings.MultipleNullableStrings}


#### Request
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



### UnboundedNonnullableString {#fidl.test.coding.fuchsia/Strings.UnboundedNonnullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### UnboundedNullableString {#fidl.test.coding.fuchsia/Strings.UnboundedNullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>



## Structs {#Structs}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=135)*


### Inline {#fidl.test.coding.fuchsia/Structs.Inline}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>l0</code></td>
            <td>
                <code><a class='link' href='#Inline0'>Inline0</a></code>
            </td>
        </tr></table>



### OutOfLine {#fidl.test.coding.fuchsia/Structs.OutOfLine}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>l0</code></td>
            <td>
                <code><a class='link' href='#OutOfLine0'>OutOfLine0</a></code>
            </td>
        </tr></table>



## TypesTest {#TypesTest}
*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=32)*


### NonNullableChannel {#fidl.test.coding.fuchsia/TypesTest.NonNullableChannel}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### RequestOf512Bytes {#fidl.test.coding.fuchsia/TypesTest.RequestOf512Bytes}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[496]</code>
            </td>
        </tr></table>



### RequestOf513Bytes {#fidl.test.coding.fuchsia/TypesTest.RequestOf513Bytes}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[497]</code>
            </td>
        </tr></table>



## Unions {#Unions}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=76)*


### MultipleHandlesUnion {#fidl.test.coding.fuchsia/Unions.MultipleHandlesUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MultipleHandlesUnion'>MultipleHandlesUnion</a></code>
            </td>
        </tr></table>



### MultipleHandlesUnionPointer {#fidl.test.coding.fuchsia/Unions.MultipleHandlesUnionPointer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MultipleHandlesUnion'>MultipleHandlesUnion</a>?</code>
            </td>
        </tr></table>



### Recursion {#fidl.test.coding.fuchsia/Unions.Recursion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurse'>MaybeRecurse</a></code>
            </td>
        </tr></table>



### SingleHandleUnion {#fidl.test.coding.fuchsia/Unions.SingleHandleUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleHandleUnion'>SingleHandleUnion</a></code>
            </td>
        </tr></table>



### SingleHandleUnionPointer {#fidl.test.coding.fuchsia/Unions.SingleHandleUnionPointer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleHandleUnion'>SingleHandleUnion</a></code>
            </td>
        </tr></table>



## Vectors {#Vectors}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=41)*


### Bounded32NonnullableVectorOfHandles {#fidl.test.coding.fuchsia/Vectors.Bounded32NonnullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;[32]</code>
            </td>
        </tr></table>



### Bounded32NonnullableVectorOfUint32s {#fidl.test.coding.fuchsia/Vectors.Bounded32NonnullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[32]</code>
            </td>
        </tr></table>



### Bounded32NullableVectorOfHandles {#fidl.test.coding.fuchsia/Vectors.Bounded32NullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;[32]?</code>
            </td>
        </tr></table>



### Bounded32NullableVectorOfUint32s {#fidl.test.coding.fuchsia/Vectors.Bounded32NullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[32]?</code>
            </td>
        </tr></table>



### MultipleNonnullableVectorsOfHandles {#fidl.test.coding.fuchsia/Vectors.MultipleNonnullableVectorsOfHandles}


#### Request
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



### MultipleNonnullableVectorsOfUint32s {#fidl.test.coding.fuchsia/Vectors.MultipleNonnullableVectorsOfUint32s}


#### Request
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



### MultipleNullableVectorsOfHandles {#fidl.test.coding.fuchsia/Vectors.MultipleNullableVectorsOfHandles}


#### Request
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



### MultipleNullableVectorsOfUint32s {#fidl.test.coding.fuchsia/Vectors.MultipleNullableVectorsOfUint32s}


#### Request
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



### UnboundedNonnullableVectorOfHandles {#fidl.test.coding.fuchsia/Vectors.UnboundedNonnullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr></table>



### UnboundedNonnullableVectorOfUint32s {#fidl.test.coding.fuchsia/Vectors.UnboundedNonnullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>



### UnboundedNullableVectorOfHandles {#fidl.test.coding.fuchsia/Vectors.UnboundedNullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;?</code>
            </td>
        </tr></table>



### UnboundedNullableVectorOfUint32s {#fidl.test.coding.fuchsia/Vectors.UnboundedNullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;?</code>
            </td>
        </tr></table>





## **STRUCTS**

### Inline0 {#Inline0}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=101)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline0.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline0.L1">
            <td><code>L1</code></td>
            <td>
                <code><a class='link' href='#Inline1'>Inline1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline0.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline1 {#Inline1}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=95)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline1.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline1.l2">
            <td><code>l2</code></td>
            <td>
                <code><a class='link' href='#Inline2'>Inline2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline1.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline2 {#Inline2}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=89)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline2.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline2.l3">
            <td><code>l3</code></td>
            <td>
                <code><a class='link' href='#Inline3'>Inline3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline2.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline3 {#Inline3}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=84)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Inline3.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Inline3.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MaybeRecurseHelper {#MaybeRecurseHelper}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MaybeRecurseHelper.more">
            <td><code>more</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurse'>MaybeRecurse</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NonnullableHandleArray {#NonnullableHandleArray}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NonnullableHandleArray.handles">
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine0 {#OutOfLine0}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine0.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.l1_absent">
            <td><code>l1_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.l1_inline">
            <td><code>l1_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine0.l1_present">
            <td><code>l1_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine1 {#OutOfLine1}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=119)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine1.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.l2_present">
            <td><code>l2_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.l2_inline">
            <td><code>l2_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.l2_absent">
            <td><code>l2_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine1.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine2 {#OutOfLine2}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=112)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine2.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine2.l3_present">
            <td><code>l3_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine2.l3_absent">
            <td><code>l3_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine2.l3_inline">
            <td><code>l3_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine3 {#OutOfLine3}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=107)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLine3.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OutOfLine3.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithHandle {#StructWithHandle}
*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithHandle.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithHandle.foo">
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithManyHandles {#StructWithManyHandles}
*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithManyHandles.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithManyHandles.h2">
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithManyHandles.hs">
            <td><code>hs</code></td>
            <td>
                <code>vector&lt;handle&gt;[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### TestEnum {#TestEnum}
Type: <code>uint32</code>

*Defined in [fidl.test.coding.fuchsia/llcpp.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/llcpp.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TestEnum.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### SmallerTableOfStructWithHandle {#SmallerTableOfStructWithHandle}


*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SmallerTableOfStructWithHandle.">
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SmallerTableOfStructWithHandle.b">
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StructWithManyHandles'>StructWithManyHandles</a></code>
            </td>
            <td></td>
        </tr></table>

### TableOfStructWithHandle {#TableOfStructWithHandle}


*Defined in [fidl.test.coding.fuchsia/extra_messages_fuchsia.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/extra_messages_fuchsia.test.fidl;l=28)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TableOfStructWithHandle.a">
            <td>1</td>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#StructWithHandle'>StructWithHandle</a></code>
            </td>
            <td></td>
        </tr><tr id="TableOfStructWithHandle.b">
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StructWithManyHandles'>StructWithManyHandles</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### MaybeRecurse {#MaybeRecurse}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=66)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MaybeRecurse.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr><tr id="MaybeRecurse.more">
            <td><code>more</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurseHelper'>MaybeRecurseHelper</a></code>
            </td>
            <td></td>
        </tr></table>

### MultipleHandlesUnion {#MultipleHandlesUnion}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=60)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MultipleHandlesUnion.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr><tr id="MultipleHandlesUnion.hs">
            <td><code>hs</code></td>
            <td>
                <code>handle[2]</code>
            </td>
            <td></td>
        </tr><tr id="MultipleHandlesUnion.hss">
            <td><code>hss</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
        </tr></table>

### SingleHandleUnion {#SingleHandleUnion}
*Defined in [fidl.test.coding.fuchsia/messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/walker_tests/messages.test.fidl;l=56)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SingleHandleUnion.h0">
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr></table>







