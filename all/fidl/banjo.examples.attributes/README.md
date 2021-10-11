<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.attributes





## **STRUCTS**

### none_struct  {#none_struct data-text="none_struct"}
*Defined in [banjo.examples.attributes/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/attributes.test.fidl;l=6)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="none_struct.foo">
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="none_struct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="none_struct.baz">
            <td><code>baz</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### packed_struct  {#packed_struct data-text="packed_struct"}
*Defined in [banjo.examples.attributes/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/attributes.test.fidl;l=13)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="packed_struct.foo">
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="packed_struct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="packed_struct.baz">
            <td><code>baz</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### none_union [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#none_union data-text="none_union"}
*Defined in [banjo.examples.attributes/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/attributes.test.fidl;l=19)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="none_union.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="none_union.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="none_union.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### packed_union [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#packed_union data-text="packed_union"}
*Defined in [banjo.examples.attributes/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/attributes.test.fidl;l=26)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="packed_union.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="packed_union.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="packed_union.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>







