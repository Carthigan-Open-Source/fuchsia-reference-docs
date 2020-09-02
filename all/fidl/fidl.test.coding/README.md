[TOC]

# fidl.test.coding


## **PROTOCOLS**

## Arrays {#Arrays}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#23)*


### ArrayOfArrayOfNonnullableHandles {#fidl.test.coding/Arrays.ArrayOfArrayOfNonnullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>



### ArrayOfNonnullableHandles {#fidl.test.coding/Arrays.ArrayOfNonnullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
        </tr></table>



### ArrayOfNullableHandles {#fidl.test.coding/Arrays.ArrayOfNullableHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
        </tr></table>



### OutOfLineArrayOfNonnullableHandles {#fidl.test.coding/Arrays.OutOfLineArrayOfNonnullableHandles}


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
*Defined in [fidl.test.coding/llcpp.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/llcpp.test.fidl#16)*


### OnEvent {#fidl.test.coding/Example.OnEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OneWay {#fidl.test.coding/Example.OneWay}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### TwoWay {#fidl.test.coding/Example.TwoWay}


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
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#10)*


### MultipleNonnullableHandles {#fidl.test.coding/Handles.MultipleNonnullableHandles}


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



### MultipleNullableHandles {#fidl.test.coding/Handles.MultipleNullableHandles}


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



### NonnullableHandle {#fidl.test.coding/Handles.NonnullableHandle}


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
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#12)*


### VectorOfString {#fidl.test.coding/LinearizerTest.VectorOfString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>



### VectorOfUint32 {#fidl.test.coding/LinearizerTest.VectorOfUint32}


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
*Defined in [fidl.test.coding/llcpp.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/llcpp.test.fidl#11)*


### Action {#fidl.test.coding/Llcpp.Action}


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

### EnumAction {#fidl.test.coding/Llcpp.EnumAction}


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
*Defined in [fidl.test.coding/llcpp.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/llcpp.test.fidl#22)*


### Close {#fidl.test.coding/Simple.Close}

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

### Echo {#fidl.test.coding/Simple.Echo}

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
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#30)*


### Bounded32NonnullableString {#fidl.test.coding/Strings.Bounded32NonnullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>



### Bounded32NullableString {#fidl.test.coding/Strings.Bounded32NullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>



### MultipleNonnullableStrings {#fidl.test.coding/Strings.MultipleNonnullableStrings}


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



### MultipleNullableStrings {#fidl.test.coding/Strings.MultipleNullableStrings}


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



### UnboundedNonnullableString {#fidl.test.coding/Strings.UnboundedNonnullableString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s0</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### UnboundedNullableString {#fidl.test.coding/Strings.UnboundedNullableString}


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
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#133)*


### Inline {#fidl.test.coding/Structs.Inline}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>l0</code></td>
            <td>
                <code><a class='link' href='#Inline0'>Inline0</a></code>
            </td>
        </tr></table>



### OutOfLine {#fidl.test.coding/Structs.OutOfLine}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>l0</code></td>
            <td>
                <code><a class='link' href='#OutOfLine0'>OutOfLine0</a></code>
            </td>
        </tr></table>



## Unions {#Unions}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#74)*


### MultipleHandlesUnion {#fidl.test.coding/Unions.MultipleHandlesUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MultipleHandlesUnion'>MultipleHandlesUnion</a></code>
            </td>
        </tr></table>



### MultipleHandlesUnionPointer {#fidl.test.coding/Unions.MultipleHandlesUnionPointer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MultipleHandlesUnion'>MultipleHandlesUnion</a>?</code>
            </td>
        </tr></table>



### Recursion {#fidl.test.coding/Unions.Recursion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurse'>MaybeRecurse</a></code>
            </td>
        </tr></table>



### SingleHandleUnion {#fidl.test.coding/Unions.SingleHandleUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleHandleUnion'>SingleHandleUnion</a></code>
            </td>
        </tr></table>



### SingleHandleUnionPointer {#fidl.test.coding/Unions.SingleHandleUnionPointer}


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
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#39)*


### Bounded32NonnullableVectorOfHandles {#fidl.test.coding/Vectors.Bounded32NonnullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;[32]</code>
            </td>
        </tr></table>



### Bounded32NonnullableVectorOfUint32s {#fidl.test.coding/Vectors.Bounded32NonnullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[32]</code>
            </td>
        </tr></table>



### Bounded32NullableVectorOfHandles {#fidl.test.coding/Vectors.Bounded32NullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;[32]?</code>
            </td>
        </tr></table>



### Bounded32NullableVectorOfUint32s {#fidl.test.coding/Vectors.Bounded32NullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[32]?</code>
            </td>
        </tr></table>



### MultipleNonnullableVectorsOfHandles {#fidl.test.coding/Vectors.MultipleNonnullableVectorsOfHandles}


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



### MultipleNonnullableVectorsOfUint32s {#fidl.test.coding/Vectors.MultipleNonnullableVectorsOfUint32s}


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



### MultipleNullableVectorsOfHandles {#fidl.test.coding/Vectors.MultipleNullableVectorsOfHandles}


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



### MultipleNullableVectorsOfUint32s {#fidl.test.coding/Vectors.MultipleNullableVectorsOfUint32s}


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



### UnboundedNonnullableVectorOfHandles {#fidl.test.coding/Vectors.UnboundedNonnullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
        </tr></table>



### UnboundedNonnullableVectorOfUint32s {#fidl.test.coding/Vectors.UnboundedNonnullableVectorOfUint32s}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vu0</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>



### UnboundedNullableVectorOfHandles {#fidl.test.coding/Vectors.UnboundedNullableVectorOfHandles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vh0</code></td>
            <td>
                <code>vector&lt;handle&gt;?</code>
            </td>
        </tr></table>



### UnboundedNullableVectorOfUint32s {#fidl.test.coding/Vectors.UnboundedNullableVectorOfUint32s}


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

### BoolStruct {#BoolStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#224)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>val</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline0 {#Inline0}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#99)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>L1</code></td>
            <td>
                <code><a class='link' href='#Inline1'>Inline1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline1 {#Inline1}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#93)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l2</code></td>
            <td>
                <code><a class='link' href='#Inline2'>Inline2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline2 {#Inline2}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l3</code></td>
            <td>
                <code><a class='link' href='#Inline3'>Inline3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Inline3 {#Inline3}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int16BitsStruct {#Int16BitsStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>bits</code></td>
            <td>
                <code><a class='link' href='#Int16Bits'>Int16Bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int16EnumStruct {#Int16EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#154)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int16Enum'>Int16Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int32BitsStruct {#Int32BitsStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#119)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>bits</code></td>
            <td>
                <code><a class='link' href='#Int32Bits'>Int32Bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int32EnumStruct {#Int32EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#174)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int32Enum'>Int32Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int64EnumStruct {#Int64EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#194)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int64Enum'>Int64Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int8EnumStruct {#Int8EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#134)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int8Enum'>Int8Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### IntStruct {#IntStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LLCPPStyleUnionStruct {#LLCPPStyleUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#99)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#LLCPPStyleUnion'>LLCPPStyleUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MaybeRecurseHelper {#MaybeRecurseHelper}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>more</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurse'>MaybeRecurse</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NonnullableHandleArray {#NonnullableHandleArray}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine0 {#OutOfLine0}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#125)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l1_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l1_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l1_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine1'>OutOfLine1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine1 {#OutOfLine1}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l2_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l2_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l2_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine2'>OutOfLine2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine2 {#OutOfLine2}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#110)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l3_present</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l3_absent</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>l3_inline</code></td>
            <td>
                <code><a class='link' href='#OutOfLine3'>OutOfLine3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLine3 {#OutOfLine3}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptional {#RecursiveOptional}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#216)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptional'>RecursiveOptional</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleNullableXUnionStruct {#SampleNullableXUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#91)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>opt_xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleStrictXUnionStruct {#SampleStrictXUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleStrictXUnion'>SampleStrictXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleXUnionStruct {#SampleXUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringStruct {#StringStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#212)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithHandle {#StructWithHandle}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithManyHandles {#StructWithManyHandles}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>hs</code></td>
            <td>
                <code>vector&lt;handle&gt;[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint16EnumStruct {#Uint16EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#164)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint16Enum'>Uint16Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint32EnumStruct {#Uint32EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#184)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint32Enum'>Uint32Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint32VectorStruct {#Uint32VectorStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#208)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vec</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint64EnumStruct {#Uint64EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#204)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint64Enum'>Uint64Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint8EnumStruct {#Uint8EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#144)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint8Enum'>Uint8Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Int16Enum {#Int16Enum}
Type: <code>int16</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#148)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>-32768</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>32767</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Int32Enum {#Int32Enum}
Type: <code>int32</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#168)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>-2147483648</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>2147483647</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Int64Enum {#Int64Enum}
Type: <code>int64</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#188)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>-9223372036854775808</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>9223372036854775807</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Int8Enum {#Int8Enum}
Type: <code>int8</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#128)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>-128</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>127</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### TestEnum {#TestEnum}
Type: <code>uint32</code>

*Defined in [fidl.test.coding/llcpp.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/llcpp.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### Uint16Enum {#Uint16Enum}
Type: <code>uint16</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#158)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>65535</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint32Enum {#Uint32Enum}
Type: <code>uint32</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#178)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>4294967295</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint64Enum {#Uint64Enum}
Type: <code>uint64</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#198)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>18446744073709551615</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint8Enum {#Uint8Enum}
Type: <code>uint8</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#138)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_MAX</code></td>
            <td><code>255</code></td>
            <td></td>
        </tr><tr>
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### NewerSimpleTable {#NewerSimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#34)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>6</td>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>7</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### OlderSimpleTable {#OlderSimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#29)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### RecursiveTable {#RecursiveTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#220)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptional'>RecursiveOptional</a></code>
            </td>
            <td></td>
        </tr></table>

### SimpleTable {#SimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#21)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### SmallerTableOfStructWithHandle {#SmallerTableOfStructWithHandle}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#60)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StructWithManyHandles'>StructWithManyHandles</a></code>
            </td>
            <td></td>
        </tr></table>

### TableOfStructWithHandle {#TableOfStructWithHandle}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#55)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#StructWithHandle'>StructWithHandle</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StructWithManyHandles'>StructWithManyHandles</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### LLCPPStyleUnion {#LLCPPStyleUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#95)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### MaybeRecurse {#MaybeRecurse}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#64)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>more</code></td>
            <td>
                <code><a class='link' href='#MaybeRecurseHelper'>MaybeRecurseHelper</a></code>
            </td>
            <td></td>
        </tr></table>

### MultipleHandlesUnion {#MultipleHandlesUnion}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#58)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>hs</code></td>
            <td>
                <code>handle[2]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>hss</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
        </tr></table>

### SampleStrictXUnion {#SampleStrictXUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#77)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>i</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>raw_int</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SampleUnion {#SampleUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#65)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>i</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>raw_int</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SampleXUnion {#SampleXUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#71)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>i</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>raw_int</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SingleHandleUnion {#SingleHandleUnion}
*Defined in [fidl.test.coding/messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/messages.test.fidl#54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>h0</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### Int16Bits {#Int16Bits}
Type: <code>uint16</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#103)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>BIT_1</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>BIT_3</td>
            <td>4</td>
            <td></td>
        </tr><tr>
            <td>BIT_5</td>
            <td>16</td>
            <td></td>
        </tr></table>

### Int32Bits {#Int32Bits}
Type: <code>uint32</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/fidl/c/walker_tests/extra_messages.test.fidl#113)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>BIT_7</td>
            <td>64</td>
            <td></td>
        </tr><tr>
            <td>BIT_12</td>
            <td>2048</td>
            <td></td>
        </tr><tr>
            <td>BIT_27</td>
            <td>67108864</td>
            <td></td>
        </tr></table>





