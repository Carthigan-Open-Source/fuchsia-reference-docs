<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.types.test





## **STRUCTS**

### CopyableStruct  {#CopyableStruct data-text="CopyableStruct"}
*Defined in [fidl.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CopyableStruct.x">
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
*Defined in [fidl.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=29)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### MoveOnlyStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MoveOnlyStruct data-text="MoveOnlyStruct"}
*Defined in [fidl.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MoveOnlyStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithArrays  {#StructWithArrays data-text="StructWithArrays"}
*Defined in [fidl.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithArrays.array_of_struct">
            <td><code>array_of_struct</code></td>
            <td>
                <code>[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithArrays.array_of_int">
            <td><code>array_of_int</code></td>
            <td>
                <code>int32[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithArrays.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithSubStruct  {#StructWithSubStruct data-text="StructWithSubStruct"}
*Defined in [fidl.types.test/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithSubStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#CopyableStruct'>CopyableStruct</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ARRAY_OF_INT_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=19">ARRAY_OF_INT_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ARRAY_OF_STRUCT_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async-2/test/types.test.fidl;l=18">ARRAY_OF_STRUCT_COUNT</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



