<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.llcpp.types.test



## **PROTOCOLS**

## Baz {#Baz}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=91)*



### Foo {#Baz.Foo}



#### Request {#Baz.Foo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#FooRequest'>FooRequest</a></code>
            </td>
        </tr></table>


#### Response {#Baz.Foo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='#FooResponse'>FooResponse</a></code>
            </td>
        </tr></table>

## MsgWrapper {#MsgWrapper}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=153)*

<p>Certain traits are only implemented for top level (i.e. request/response struct)
types, since LLCPP only calls encode/decode on those top level types.
Types used in tests that exercise these codepaths (e.g. involving HasFlexibleEnvelope)
should be put in a request/response struct instead of a regular struct in order
to reflect the actual paths exercised within a protocol.</p>
<p>For example, to test a union MyUnion, instead of:</p>
<ul>
<li>declaring wrapper struct <code>struct MyUnionStruct { MyUnion xu };</code></li>
<li>writing encode/decode tests in C++ using MyUnionStruct
do:</li>
<li>add method <code>MyUnion() -&gt; (MyUnion result);</code></li>
<li>write tests in C++ using MsgWrapper::MyUnionResponse</li>
</ul>


### TestNonResourceXUnion {#MsgWrapper.TestNonResourceXUnion}



#### Request {#MsgWrapper.TestNonResourceXUnion_Request}
&lt;EMPTY&gt;


#### Response {#MsgWrapper.TestNonResourceXUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestNonResourceXUnion'>TestNonResourceXUnion</a></code>
            </td>
        </tr></table>

### TestResourceTable {#MsgWrapper.TestResourceTable}



#### Request {#MsgWrapper.TestResourceTable_Request}
&lt;EMPTY&gt;


#### Response {#MsgWrapper.TestResourceTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResourceTable'>TestResourceTable</a></code>
            </td>
        </tr></table>

### TestTable {#MsgWrapper.TestTable}



#### Request {#MsgWrapper.TestTable_Request}
&lt;EMPTY&gt;


#### Response {#MsgWrapper.TestTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestTable'>TestTable</a></code>
            </td>
        </tr></table>

### TestXUnion {#MsgWrapper.TestXUnion}



#### Request {#MsgWrapper.TestXUnion_Request}
&lt;EMPTY&gt;


#### Response {#MsgWrapper.TestXUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestXUnion'>TestXUnion</a></code>
            </td>
        </tr></table>

## TestInterface {#TestInterface}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=74)*



### TestMethod {#TestInterface.TestMethod}



#### Request {#TestInterface.TestMethod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#TestUnion'>TestUnion</a></code>
            </td>
        </tr></table>


#### Response {#TestInterface.TestMethod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#TestUnion'>TestUnion</a></code>
            </td>
        </tr></table>

## TypesTest {#TypesTest}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=168)*



### NonNullableChannel {#TypesTest.NonNullableChannel}



#### Request {#TypesTest.NonNullableChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### RequestOf512Bytes {#TypesTest.RequestOf512Bytes}



#### Request {#TypesTest.RequestOf512Bytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[496]</code>
            </td>
        </tr></table>



### RequestOf513Bytes {#TypesTest.RequestOf513Bytes}



#### Request {#TypesTest.RequestOf513Bytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[497]</code>
            </td>
        </tr></table>



## UsesAnonymous {#UsesAnonymous}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=180)*



### FooMethod {#UsesAnonymous.FooMethod}



#### Request {#UsesAnonymous.FooMethod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req_member</code></td>
            <td>
                <code><a class='link' href='#ReqMember'>ReqMember</a></code>
            </td>
        </tr></table>


#### Response {#UsesAnonymous.FooMethod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#UsesAnonymous_FooMethod_Result'>UsesAnonymous_FooMethod_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CopyableStruct  {#CopyableStruct data-text="CopyableStruct"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CopyableStruct.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EmptyStruct  {#EmptyStruct data-text="EmptyStruct"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=119)*




&lt;EMPTY&gt;

### FooRequest  {#FooRequest data-text="FooRequest"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=83)*

<p>Verifies that method argument types don't conflict with user-defined types.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FooRequest.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FooResponse  {#FooResponse data-text="FooResponse"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=87)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FooResponse.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleStruct data-text="HandleStruct"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=133)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MoveOnlyStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MoveOnlyStruct data-text="MoveOnlyStruct"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=12)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MoveOnlyStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestStrictXUnionInStruct  {#TestStrictXUnionInStruct data-text="TestStrictXUnionInStruct"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=38)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestStrictXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#TestStrictXUnion'>TestStrictXUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsesAnonymous_FooMethod_Response  {#UsesAnonymous_FooMethod_Response data-text="UsesAnonymous_FooMethod_Response"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=187)*




&lt;EMPTY&gt;

### VectorStruct  {#VectorStruct data-text="VectorStruct"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=16)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorStruct.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FlexibleEnum [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleEnum}
Type: <code>uint32</code>

*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=111)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnum.B">
            <td><code>B</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnum.D">
            <td><code>D</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnum.E">
            <td><code>E</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnum.CUSTOM">
            <td><code>CUSTOM</code></td>
            <td><code>56</code></td>
            <td>
</td>
        </tr></table>

### StrictEnum [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StrictEnum}
Type: <code>uint32</code>

*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=105)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictEnum.B">
            <td><code>B</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StrictEnum.D">
            <td><code>D</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="StrictEnum.E">
            <td><code>E</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>

### UsesAnonymous_FooMethod_Error [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UsesAnonymous_FooMethod_Error}
Type: <code>uint32</code>

*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=187)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsesAnonymous_FooMethod_Error.FOO">
            <td><code>FOO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### ReqMember  {#ReqMember data-text="ReqMember"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=182)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ReqMember.inner_table">
            <td>1</td>
            <td><code>inner_table</code></td>
            <td>
                <code><a class='link' href='#InnerTable'>InnerTable</a></code>
            </td>
            <td>
</td>
        </tr></table>

### SampleEmptyTable  {#SampleEmptyTable data-text="SampleEmptyTable"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=72)*

<p>Verifies that an empty table compiles.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### SampleTable  {#SampleTable data-text="SampleTable"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=65)*

<p>Verifies that user code can build and access tables.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SampleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="SampleTable.y">
            <td>2</td>
            <td><code>y</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="SampleTable.vector_of_struct">
            <td>3</td>
            <td><code>vector_of_struct</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CopyableStruct'>CopyableStruct</a>&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### TableWithSubTables  {#TableWithSubTables data-text="TableWithSubTables"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=99)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TableWithSubTables.t">
            <td>1</td>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#SampleTable'>SampleTable</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TableWithSubTables.vt">
            <td>2</td>
            <td><code>vt</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleTable'>SampleTable</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TableWithSubTables.at">
            <td>3</td>
            <td><code>at</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
        </tr></table>

### TestHandleTable [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TestHandleTable data-text="TestHandleTable"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=137)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TestHandleTable.hs">
            <td>1</td>
            <td><code>hs</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestResourceTable [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TestResourceTable data-text="TestResourceTable"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=129)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TestResourceTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>

### TestTable  {#TestTable data-text="TestTable"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=121)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TestTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>

### Uint64Table  {#Uint64Table data-text="Uint64Table"}


*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=125)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Uint64Table.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### InnerTable [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#InnerTable data-text="InnerTable"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=183)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="InnerTable.data">
            <td>1</td>
            <td><code>data</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>

### TestNonResourceXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestNonResourceXUnion data-text="TestNonResourceXUnion"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=42)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestNonResourceXUnion.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### TestStrictXUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestStrictXUnion data-text="TestStrictXUnion"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestStrictXUnion.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="TestStrictXUnion.copyable">
            <td>2</td>
            <td><code>copyable</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TestUnion data-text="TestUnion"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=21)*

<p>Verifies that user code can manipulate these union payloads.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestUnion.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="TestUnion.copyable">
            <td>2</td>
            <td><code>copyable</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestUnion.move_only">
            <td>3</td>
            <td><code>move_only</code></td>
            <td>
                <code><a class='link' href='#MoveOnlyStruct'>MoveOnlyStruct</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TestXUnion data-text="TestXUnion"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=27)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestXUnion.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="TestXUnion.copyable">
            <td>2</td>
            <td><code>copyable</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestXUnion.h">
            <td>3</td>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### UsesAnonymous_FooMethod_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UsesAnonymous_FooMethod_Result data-text="UsesAnonymous_FooMethod_Result"}
*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=187)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="UsesAnonymous_FooMethod_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsesAnonymous_FooMethod_Response'>UsesAnonymous_FooMethod_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UsesAnonymous_FooMethod_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#UsesAnonymous_FooMethod_Error'>UsesAnonymous_FooMethod_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### FlexibleBits [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleBits}
Type: <code>uint8</code>

*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=58)*

<p>The members should be kept in sync with those in <a class='link' href='#StrictBits'>StrictBits</a>, as we have
tests parameterized on both bits types.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleBits.B">
            <td>B</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="FlexibleBits.D">
            <td>D</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="FlexibleBits.E">
            <td>E</td>
            <td>8</td>
            <td>
</td>
        </tr></table>

### StrictBits [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StrictBits}
Type: <code>uint8</code>

*Defined in [fidl.llcpp.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/wire_types/types.test.fidl;l=50)*

<p>Verifies that user code can manipulate these bits.</p>
<p>We use a uint8 since most bitwise operations will cast their operands to
int, and therefore special casting is required to properly compile.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictBits.B">
            <td>B</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="StrictBits.D">
            <td>D</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="StrictBits.E">
            <td>E</td>
            <td>8</td>
            <td>
</td>
        </tr></table>





