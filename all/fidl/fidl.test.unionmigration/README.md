<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.unionmigration





## **STRUCTS**

### BasicResourceXUnionStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BasicResourceXUnionStruct data-text="BasicResourceXUnionStruct"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=25)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BasicResourceXUnionStruct.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#BasicResourceXUnion'>BasicResourceXUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BasicUnionStruct  {#BasicUnionStruct data-text="BasicUnionStruct"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=29)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BasicUnionStruct.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#BasicUnion'>BasicUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BasicXUnionStruct  {#BasicXUnionStruct data-text="BasicXUnionStruct"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=21)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BasicXUnionStruct.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#BasicXUnion'>BasicXUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SingleVariantUnionStruct  {#SingleVariantUnionStruct data-text="SingleVariantUnionStruct"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=37)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SingleVariantUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleVariantUnion'>SingleVariantUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SingleVariantUnionStructWithHeader  {#SingleVariantUnionStructWithHeader data-text="SingleVariantUnionStructWithHeader"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=41)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SingleVariantUnionStructWithHeader.header">
            <td><code>header</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SingleVariantUnionStructWithHeader.body">
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#SingleVariantUnionStruct'>SingleVariantUnionStruct</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### BasicResourceXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BasicResourceXUnion data-text="BasicResourceXUnion"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=13)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BasicResourceXUnion.i32">
            <td>1</td>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### BasicUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BasicUnion data-text="BasicUnion"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=17)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BasicUnion.i32">
            <td>1</td>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### BasicXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BasicXUnion data-text="BasicXUnion"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BasicXUnion.i32">
            <td>1</td>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### SingleVariantUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#SingleVariantUnion data-text="SingleVariantUnion"}
*Defined in [fidl.test.unionmigration/union_migration.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/cts/tests/pkg/fidl/cpp/union_migration.test.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="SingleVariantUnion.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>







