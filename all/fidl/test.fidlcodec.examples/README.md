[TOC]

# test.fidlcodec.examples


## **PROTOCOLS**

## Echo {#Echo}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=9)*


### EchoString {#test.fidlcodec.examples/Echo.EchoString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[100]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[100]?</code>
            </td>
        </tr></table>

## FidlCodecTestInterface {#FidlCodecTestInterface}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=13)*


### Array1 {#test.fidlcodec.examples/FidlCodecTestInterface.Array1}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>b_1</code></td>
            <td>
                <code>int32[1]</code>
            </td>
        </tr></table>



### Array2 {#test.fidlcodec.examples/FidlCodecTestInterface.Array2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>b_2</code></td>
            <td>
                <code>int32[2]</code>
            </td>
        </tr></table>



### ArrayNullableStruct {#test.fidlcodec.examples/FidlCodecTestInterface.ArrayNullableStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>



### ArrayNullableUnion {#test.fidlcodec.examples/FidlCodecTestInterface.ArrayNullableUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>



### ArrayStruct {#test.fidlcodec.examples/FidlCodecTestInterface.ArrayStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>



### ArrayStruct2 {#test.fidlcodec.examples/FidlCodecTestInterface.ArrayStruct2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>



### Bool {#test.fidlcodec.examples/FidlCodecTestInterface.Bool}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### BoolStruct {#test.fidlcodec.examples/FidlCodecTestInterface.BoolStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#BoolStructType'>BoolStructType</a></code>
            </td>
        </tr></table>



### Complex {#test.fidlcodec.examples/FidlCodecTestInterface.Complex}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>real</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>imaginary</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### DefaultBitsMessage {#test.fidlcodec.examples/FidlCodecTestInterface.DefaultBitsMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#DefaultBits'>DefaultBits</a></code>
            </td>
        </tr></table>



### DefaultEnumMessage {#test.fidlcodec.examples/FidlCodecTestInterface.DefaultEnumMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ev</code></td>
            <td>
                <code><a class='link' href='#DefaultEnum'>DefaultEnum</a></code>
            </td>
        </tr></table>



### Empty {#test.fidlcodec.examples/FidlCodecTestInterface.Empty}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Float32 {#test.fidlcodec.examples/FidlCodecTestInterface.Float32}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>f32</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### Float64 {#test.fidlcodec.examples/FidlCodecTestInterface.Float64}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>f64</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>



### Handle {#test.fidlcodec.examples/FidlCodecTestInterface.Handle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ch</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### HandleStructMessage {#test.fidlcodec.examples/FidlCodecTestInterface.HandleStructMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hs</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>



### HandleTableMessage {#test.fidlcodec.examples/FidlCodecTestInterface.HandleTableMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#HandleTable'>HandleTable</a></code>
            </td>
        </tr></table>



### I16BitsMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I16BitsMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#I16Bits'>I16Bits</a></code>
            </td>
        </tr></table>



### I16EnumMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I16EnumMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ev</code></td>
            <td>
                <code><a class='link' href='#I16Enum'>I16Enum</a></code>
            </td>
        </tr></table>



### I32BitsMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I32BitsMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#I32Bits'>I32Bits</a></code>
            </td>
        </tr></table>



### I32EnumMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I32EnumMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ev</code></td>
            <td>
                <code><a class='link' href='#I32Enum'>I32Enum</a></code>
            </td>
        </tr></table>



### I64BitsMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I64BitsMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#I64Bits'>I64Bits</a></code>
            </td>
        </tr></table>



### I64EnumMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I64EnumMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ev</code></td>
            <td>
                <code><a class='link' href='#I64Enum'>I64Enum</a></code>
            </td>
        </tr></table>



### I8BitsMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I8BitsMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#I8Bits'>I8Bits</a></code>
            </td>
        </tr></table>



### I8EnumMessage {#test.fidlcodec.examples/FidlCodecTestInterface.I8EnumMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ev</code></td>
            <td>
                <code><a class='link' href='#I8Enum'>I8Enum</a></code>
            </td>
        </tr></table>



### Int16 {#test.fidlcodec.examples/FidlCodecTestInterface.Int16}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>i16</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr></table>



### Int32 {#test.fidlcodec.examples/FidlCodecTestInterface.Int32}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### Int64 {#test.fidlcodec.examples/FidlCodecTestInterface.Int64}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>



### Int8 {#test.fidlcodec.examples/FidlCodecTestInterface.Int8}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>i8</code></td>
            <td>
                <code>int8</code>
            </td>
        </tr></table>



### NullableHandle {#test.fidlcodec.examples/FidlCodecTestInterface.NullableHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ch</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
        </tr></table>



### NullableStruct {#test.fidlcodec.examples/FidlCodecTestInterface.NullableStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>p</code></td>
            <td>
                <code><a class='link' href='#PrimitiveTypes'>PrimitiveTypes</a>?</code>
            </td>
        </tr></table>



### NullableStructAndInt {#test.fidlcodec.examples/FidlCodecTestInterface.NullableStructAndInt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>p</code></td>
            <td>
                <code><a class='link' href='#PrimitiveTypes'>PrimitiveTypes</a>?</code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### NullableUnion {#test.fidlcodec.examples/FidlCodecTestInterface.NullableUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>isu</code></td>
            <td>
                <code><a class='link' href='#IntStructUnion'>IntStructUnion</a>?</code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### NullableUnionIntFirst {#test.fidlcodec.examples/FidlCodecTestInterface.NullableUnionIntFirst}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>isu</code></td>
            <td>
                <code><a class='link' href='#IntStructUnion'>IntStructUnion</a>?</code>
            </td>
        </tr></table>



### NullableXUnion {#test.fidlcodec.examples/FidlCodecTestInterface.NullableXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>isu</code></td>
            <td>
                <code><a class='link' href='#IntStructXunion'>IntStructXunion</a>?</code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### NullableXUnionIntFirst {#test.fidlcodec.examples/FidlCodecTestInterface.NullableXUnionIntFirst}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>isu</code></td>
            <td>
                <code><a class='link' href='#IntStructXunion'>IntStructXunion</a>?</code>
            </td>
        </tr></table>



### Protocol {#test.fidlcodec.examples/FidlCodecTestInterface.Protocol}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ch</code></td>
            <td>
                <code><a class='link' href='#ParamProtocol'>ParamProtocol</a></code>
            </td>
        </tr></table>



### RecursiveUnion {#test.fidlcodec.examples/FidlCodecTestInterface.RecursiveUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#DataElement'>DataElement</a></code>
            </td>
        </tr></table>



### ShortUnion {#test.fidlcodec.examples/FidlCodecTestInterface.ShortUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#U8U16Union'>U8U16Union</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### ShortUnionReserved {#test.fidlcodec.examples/FidlCodecTestInterface.ShortUnionReserved}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#U8U16UnionReserved'>U8U16UnionReserved</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### ShortXUnion {#test.fidlcodec.examples/FidlCodecTestInterface.ShortXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#U8U16Xunion'>U8U16Xunion</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SmallStructAfterByte {#test.fidlcodec.examples/FidlCodecTestInterface.SmallStructAfterByte}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>s1</code></td>
            <td>
                <code><a class='link' href='#SmallStruct'>SmallStruct</a></code>
            </td>
        </tr><tr>
            <td><code>s2</code></td>
            <td>
                <code><a class='link' href='#SmallStruct'>SmallStruct</a></code>
            </td>
        </tr></table>



### String {#test.fidlcodec.examples/FidlCodecTestInterface.String}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[100]</code>
            </td>
        </tr></table>



### StringInt {#test.fidlcodec.examples/FidlCodecTestInterface.StringInt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[100]</code>
            </td>
        </tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### Struct {#test.fidlcodec.examples/FidlCodecTestInterface.Struct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>p</code></td>
            <td>
                <code><a class='link' href='#PrimitiveTypes'>PrimitiveTypes</a></code>
            </td>
        </tr></table>



### Table {#test.fidlcodec.examples/FidlCodecTestInterface.Table}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#ValueTable'>ValueTable</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### TraversalMainMessage {#test.fidlcodec.examples/FidlCodecTestInterface.TraversalMainMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TraversalMain'>TraversalMain</a>&gt;[3]</code>
            </td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#TraversalStruct'>TraversalStruct</a>?</code>
            </td>
        </tr></table>



### TraversalOrderMessage {#test.fidlcodec.examples/FidlCodecTestInterface.TraversalOrderMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#TraversalOrder'>TraversalOrder</a></code>
            </td>
        </tr></table>



### TwoStringArrayInt {#test.fidlcodec.examples/FidlCodecTestInterface.TwoStringArrayInt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>arr</code></td>
            <td>
                <code>[2]</code>
            </td>
        </tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### TwoStringNullableStructInt {#test.fidlcodec.examples/FidlCodecTestInterface.TwoStringNullableStructInt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#TwoStringStruct'>TwoStringStruct</a>?</code>
            </td>
        </tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### TwoStringStructInt {#test.fidlcodec.examples/FidlCodecTestInterface.TwoStringStructInt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#TwoStringStruct'>TwoStringStruct</a></code>
            </td>
        </tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### TwoStringVectorInt {#test.fidlcodec.examples/FidlCodecTestInterface.TwoStringVectorInt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vec</code></td>
            <td>
                <code>vector&lt;string&gt;[10]</code>
            </td>
        </tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### TwoStringVectors {#test.fidlcodec.examples/FidlCodecTestInterface.TwoStringVectors}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v_1</code></td>
            <td>
                <code>vector&lt;string&gt;[10]</code>
            </td>
        </tr><tr>
            <td><code>v_2</code></td>
            <td>
                <code>vector&lt;string&gt;[10]</code>
            </td>
        </tr></table>



### U8U16UnionStruct {#test.fidlcodec.examples/FidlCodecTestInterface.U8U16UnionStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#U8U16UnionStructType'>U8U16UnionStructType</a></code>
            </td>
        </tr></table>



### Uint16 {#test.fidlcodec.examples/FidlCodecTestInterface.Uint16}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ui16</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Uint32 {#test.fidlcodec.examples/FidlCodecTestInterface.Uint32}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ui32</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Uint64 {#test.fidlcodec.examples/FidlCodecTestInterface.Uint64}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ui64</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Uint8 {#test.fidlcodec.examples/FidlCodecTestInterface.Uint8}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ui8</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



### Union {#test.fidlcodec.examples/FidlCodecTestInterface.Union}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>isu</code></td>
            <td>
                <code><a class='link' href='#IntStructUnion'>IntStructUnion</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### Vector {#test.fidlcodec.examples/FidlCodecTestInterface.Vector}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v_1</code></td>
            <td>
                <code>vector&lt;int32&gt;[10]?</code>
            </td>
        </tr></table>



### VectorStruct {#test.fidlcodec.examples/FidlCodecTestInterface.VectorStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SmallStruct'>SmallStruct</a>&gt;[100]</code>
            </td>
        </tr></table>



### VectorStruct2 {#test.fidlcodec.examples/FidlCodecTestInterface.VectorStruct2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SmallUnevenStruct'>SmallUnevenStruct</a>&gt;[100]</code>
            </td>
        </tr></table>



### VectorUint32 {#test.fidlcodec.examples/FidlCodecTestInterface.VectorUint32}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint32&gt;[100]</code>
            </td>
        </tr></table>



### VectorUint8 {#test.fidlcodec.examples/FidlCodecTestInterface.VectorUint8}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint8&gt;[100]</code>
            </td>
        </tr></table>



### XUnion {#test.fidlcodec.examples/FidlCodecTestInterface.XUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>isu</code></td>
            <td>
                <code><a class='link' href='#IntStructXunion'>IntStructXunion</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## FidlCodecXUnion {#FidlCodecXUnion}
*Defined in [test.fidlcodec.examples/xunionmigration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/xunionmigration.fidl;l=7)*


### SendAfterMigration {#test.fidlcodec.examples/FidlCodecXUnion.SendAfterMigration}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#NowAsXUnion'>NowAsXUnion</a></code>
            </td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## ParamProtocol {#ParamProtocol}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=275)*


### Method {#test.fidlcodec.examples/ParamProtocol.Method}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### BoolStructType {#BoolStructType}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=96)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BoolStructType.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleStruct {#HandleStruct}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=243)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HandleStruct.h2">
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HandleStruct.h3">
            <td><code>h3</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OptHandleStruct {#OptHandleStruct}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=249)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OptHandleStruct.sh1">
            <td><code>sh1</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OptHandleStruct.sh2">
            <td><code>sh2</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PrimitiveTypes {#PrimitiveTypes}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=100)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PrimitiveTypes.s">
            <td><code>s</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.i8">
            <td><code>i8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.i16">
            <td><code>i16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.i64">
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.u8">
            <td><code>u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.u16">
            <td><code>u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.u32">
            <td><code>u32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.u64">
            <td><code>u64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.f32">
            <td><code>f32</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PrimitiveTypes.f64">
            <td><code>f64</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SmallStruct {#SmallStruct}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=115)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SmallStruct.a">
            <td><code>a</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SmallStruct.b">
            <td><code>b</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SmallStruct.c">
            <td><code>c</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SmallUnevenStruct {#SmallUnevenStruct}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=121)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SmallUnevenStruct.a">
            <td><code>a</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SmallUnevenStruct.b">
            <td><code>b</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TraversalMain {#TraversalMain}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=270)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TraversalMain.x">
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TraversalMain.y">
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#TraversalStruct'>TraversalStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TraversalOrder {#TraversalOrder}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=259)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TraversalOrder.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#OptHandleStruct'>OptHandleStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TraversalOrder.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TraversalOrder.h2">
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TraversalStruct {#TraversalStruct}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=265)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TraversalStruct.a">
            <td><code>a</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TraversalStruct.b">
            <td><code>b</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TwoStringStruct {#TwoStringStruct}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=126)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TwoStringStruct.value1">
            <td><code>value1</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TwoStringStruct.value2">
            <td><code>value2</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### U8U16UnionStructType {#U8U16UnionStructType}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=177)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="U8U16UnionStructType.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#U8U16Union'>U8U16Union</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### DefaultEnum {#DefaultEnum}
Type: <code>uint32</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=181)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DefaultEnum.X">
            <td><code>X</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr></table>

### I16Enum {#I16Enum}
Type: <code>int16</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=189)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I16Enum.X">
            <td><code>X</code></td>
            <td><code>-23</code></td>
            <td></td>
        </tr></table>

### I32Enum {#I32Enum}
Type: <code>int32</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=193)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I32Enum.X">
            <td><code>X</code></td>
            <td><code>-23</code></td>
            <td></td>
        </tr></table>

### I64Enum {#I64Enum}
Type: <code>int64</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=197)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I64Enum.X">
            <td><code>X</code></td>
            <td><code>-23</code></td>
            <td></td>
        </tr></table>

### I8Enum {#I8Enum}
Type: <code>int8</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=185)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I8Enum.X">
            <td><code>X</code></td>
            <td><code>-23</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### HandleTable {#HandleTable}


*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=254)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="HandleTable.h1">
            <td>1</td>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
        </tr><tr id="HandleTable.s1">
            <td>2</td>
            <td><code>s1</code></td>
            <td>
                <code><a class='link' href='#OptHandleStruct'>OptHandleStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### ReservedExample {#ReservedExample}


*Defined in [test.fidlcodec.examples/reserved_member.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/reserved_member.test.fidl;l=7)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ReservedExample.first_int16">
            <td>1</td>
            <td><code>first_int16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="ReservedExample.">
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### ValueTable {#ValueTable}


*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=236)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ValueTable.first_int16">
            <td>1</td>
            <td><code>first_int16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="ValueTable.second_struct">
            <td>2</td>
            <td><code>second_struct</code></td>
            <td>
                <code><a class='link' href='#TwoStringStruct'>TwoStringStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="ValueTable.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="ValueTable.third_union">
            <td>4</td>
            <td><code>third_union</code></td>
            <td>
                <code><a class='link' href='#IntStructUnion'>IntStructUnion</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### DataElement {#DataElement}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=162)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DataElement.int8">
            <td><code>int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.int16">
            <td><code>int16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.int32">
            <td><code>int32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.int64">
            <td><code>int64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.uint8">
            <td><code>uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.uint16">
            <td><code>uint16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.uint32">
            <td><code>uint32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.uint64">
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.str">
            <td><code>str</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.sequence">
            <td><code>sequence</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>&gt;[255]</code>
            </td>
            <td></td>
        </tr><tr id="DataElement.alternatives">
            <td><code>alternatives</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>&gt;[255]</code>
            </td>
            <td></td>
        </tr></table>

### IntStructUnion {#IntStructUnion}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=131)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="IntStructUnion.variant_i">
            <td><code>variant_i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="IntStructUnion.variant_tss">
            <td><code>variant_tss</code></td>
            <td>
                <code><a class='link' href='#TwoStringStruct'>TwoStringStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### IntStructXunion {#IntStructXunion}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=136)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="IntStructXunion.variant_i">
            <td><code>variant_i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="IntStructXunion.variant_tss">
            <td><code>variant_tss</code></td>
            <td>
                <code><a class='link' href='#TwoStringStruct'>TwoStringStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### NowAsXUnion {#NowAsXUnion}
*Defined in [test.fidlcodec.examples/xunionmigration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/xunionmigration.fidl;l=11)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NowAsXUnion.variant_u8">
            <td><code>variant_u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="NowAsXUnion.variant_u16">
            <td><code>variant_u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>

### OriginalUnion {#OriginalUnion}
*Defined in [test.fidlcodec.examples/xunionmigration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/xunionmigration.fidl;l=16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OriginalUnion.variant_u8">
            <td><code>variant_u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="OriginalUnion.variant_u16">
            <td><code>variant_u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>

### U8U16Union {#U8U16Union}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=141)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="U8U16Union.variant_u8">
            <td><code>variant_u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="U8U16Union.variant_u16">
            <td><code>variant_u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>

### U8U16UnionReserved {#U8U16UnionReserved}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=146)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="U8U16UnionReserved.variant_u8">
            <td><code>variant_u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="U8U16UnionReserved.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="U8U16UnionReserved.variant_u16">
            <td><code>variant_u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>

### U8U16Xunion {#U8U16Xunion}
*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=152)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="U8U16Xunion.variant_u8">
            <td><code>variant_u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="U8U16Xunion.variant_u16">
            <td><code>variant_u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### DefaultBits {#DefaultBits}
Type: <code>uint32</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=201)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DefaultBits.A">
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr id="DefaultBits.B">
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr><tr id="DefaultBits.C">
            <td>C</td>
            <td>4</td>
            <td></td>
        </tr><tr id="DefaultBits.D">
            <td>D</td>
            <td>8</td>
            <td></td>
        </tr></table>

### I16Bits {#I16Bits}
Type: <code>uint16</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=215)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I16Bits.A">
            <td>A</td>
            <td>256</td>
            <td></td>
        </tr><tr id="I16Bits.B">
            <td>B</td>
            <td>512</td>
            <td></td>
        </tr><tr id="I16Bits.C">
            <td>C</td>
            <td>1024</td>
            <td></td>
        </tr><tr id="I16Bits.D">
            <td>D</td>
            <td>2048</td>
            <td></td>
        </tr></table>

### I32Bits {#I32Bits}
Type: <code>uint64</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=222)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I32Bits.A">
            <td>A</td>
            <td>65536</td>
            <td></td>
        </tr><tr id="I32Bits.B">
            <td>B</td>
            <td>131072</td>
            <td></td>
        </tr><tr id="I32Bits.C">
            <td>C</td>
            <td>262144</td>
            <td></td>
        </tr><tr id="I32Bits.D">
            <td>D</td>
            <td>524288</td>
            <td></td>
        </tr></table>

### I64Bits {#I64Bits}
Type: <code>uint64</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=229)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I64Bits.A">
            <td>A</td>
            <td>4294967296</td>
            <td></td>
        </tr><tr id="I64Bits.B">
            <td>B</td>
            <td>8589934592</td>
            <td></td>
        </tr><tr id="I64Bits.C">
            <td>C</td>
            <td>17179869184</td>
            <td></td>
        </tr><tr id="I64Bits.D">
            <td>D</td>
            <td>34359738368</td>
            <td></td>
        </tr></table>

### I8Bits {#I8Bits}
Type: <code>uint8</code>

*Defined in [test.fidlcodec.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=208)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="I8Bits.A">
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr id="I8Bits.B">
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr><tr id="I8Bits.C">
            <td>C</td>
            <td>4</td>
            <td></td>
        </tr><tr id="I8Bits.D">
            <td>D</td>
            <td>8</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SEQUENCE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=159">MAX_SEQUENCE_LENGTH</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/types.test.fidl;l=160">MAX_STRING_LENGTH</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    
</table>



