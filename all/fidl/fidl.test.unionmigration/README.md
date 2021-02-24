[TOC]

# fidl.test.unionmigration




## **STRUCTS**

### BasicResourceXUnionStruct {#BasicResourceXUnionStruct}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BasicResourceXUnionStruct.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#BasicResourceXUnion'>BasicResourceXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BasicUnionStruct {#BasicUnionStruct}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BasicUnionStruct.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#BasicUnion'>BasicUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BasicXUnionStruct {#BasicXUnionStruct}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BasicXUnionStruct.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#BasicXUnion'>BasicXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SingleVariantUnionStruct {#SingleVariantUnionStruct}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SingleVariantUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleVariantUnion'>SingleVariantUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SingleVariantUnionStructWithHeader {#SingleVariantUnionStructWithHeader}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SingleVariantUnionStructWithHeader.header">
            <td><code>header</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SingleVariantUnionStructWithHeader.body">
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#SingleVariantUnionStruct'>SingleVariantUnionStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### BasicResourceXUnion {#BasicResourceXUnion}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=14)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BasicResourceXUnion.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### BasicUnion {#BasicUnion}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=18)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BasicUnion.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### BasicXUnion {#BasicXUnion}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=10)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BasicXUnion.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SingleVariantUnion {#SingleVariantUnion}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=34)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SingleVariantUnion.x">
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>







