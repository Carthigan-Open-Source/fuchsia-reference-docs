[TOC]

# fidl.types.test


## **PROTOCOLS**

## Baz {#Baz}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#67)*


### Foo {#fidl.types.test/Baz.Foo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#FooRequest'>FooRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='#FooResponse'>FooResponse</a></code>
            </td>
        </tr></table>

## TestInterface {#TestInterface}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#54)*


### TestMethod {#fidl.types.test/TestInterface.TestMethod}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#TestUnion'>TestUnion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#TestUnion'>TestUnion</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CopyableStruct {#CopyableStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#8)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CopyableStruct.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CopyableStruct {#CopyableStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CopyableStruct.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EmptyStruct {#EmptyStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### EmptyStruct {#EmptyStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FooRequest {#FooRequest}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#59)*

<p>Verifies that method argument types don't conflict with user-defined types.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FooRequest.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FooResponse {#FooResponse}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FooResponse.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MoveOnlyStruct {#MoveOnlyStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MoveOnlyStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MoveOnlyStruct {#MoveOnlyStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MoveOnlyStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithArrays {#StructWithArrays}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithArrays.array_of_struct">
            <td><code>array_of_struct</code></td>
            <td>
                <code>[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithArrays.array_of_int">
            <td><code>array_of_int</code></td>
            <td>
                <code>int32[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithArrays.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithSubStruct {#StructWithSubStruct}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithSubStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Enum {#Enum}
Type: <code>uint32</code>

*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#77)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Enum.VALUE_0">
            <td><code>VALUE_0</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### SampleEmptyTable {#SampleEmptyTable}


*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#51)*

<p>Verifies that an empty table compiles.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### SampleTable {#SampleTable}


*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#44)*

<p>Verifies that user code can build and access tables.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SampleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="SampleTable.y">
            <td>2</td>
            <td><code>y</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="SampleTable.vector_of_struct">
            <td>3</td>
            <td><code>vector_of_struct</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CopyableStruct'>CopyableStruct</a>&gt;</code>
            </td>
            <td></td>
        </tr></table>

### TableWithSubTables {#TableWithSubTables}


*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#71)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TableWithSubTables.t">
            <td>1</td>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#SampleTable'>SampleTable</a></code>
            </td>
            <td></td>
        </tr><tr id="TableWithSubTables.vt">
            <td>2</td>
            <td><code>vt</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleTable'>SampleTable</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="TableWithSubTables.at">
            <td>3</td>
            <td><code>at</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### TestStrictXUnion {#TestStrictXUnion}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestStrictXUnion.primitive">
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="TestStrictXUnion.copyable">
            <td><code>copyable</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### TestUnion {#TestUnion}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#16)*

<p>Verifies that user code can manipulate these union payloads.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestUnion.primitive">
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="TestUnion.copyable">
            <td><code>copyable</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="TestUnion.move_only">
            <td><code>move_only</code></td>
            <td>
                <code><a class='link' href='#MoveOnlyStruct'>MoveOnlyStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### TestXUnion {#TestXUnion}
*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestXUnion.primitive">
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="TestXUnion.copyable">
            <td><code>copyable</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="TestXUnion.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### SampleBits {#SampleBits}
Type: <code>uint8</code>

*Defined in [fidl.types.test/types.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/sysmem-make-tracking/test/types.test.fidl#37)*

<p>Verifies that user code can manipulate these bits.</p>
<p>We use a uint8 since most bitwise operations will cast their operands to
int, and therefore special casting is required to properly compile.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SampleBits.B">
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr><tr id="SampleBits.D">
            <td>D</td>
            <td>4</td>
            <td></td>
        </tr><tr id="SampleBits.E">
            <td>E</td>
            <td>8</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ARRAY_OF_INT_COUNT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#18">ARRAY_OF_INT_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="ARRAY_OF_STRUCT_COUNT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/ulib/fidl-async-2/test/types.test.fidl#17">ARRAY_OF_STRUCT_COUNT</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



