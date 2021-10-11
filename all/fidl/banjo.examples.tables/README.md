<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.tables





## **STRUCTS**

### A  {#A data-text="A"}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="A.foo">
            <td><code>foo</code></td>
            <td>
                <code><a class='link' href='#B'>B</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### B  {#B data-text="B"}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=12)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="B.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#A'>A</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### C [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#C data-text="C"}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=16)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="C.baz">
            <td><code>baz</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### D [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#D data-text="D"}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=20)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="D.qux">
            <td><code>qux</code></td>
            <td>
                <code><a class='link' href='#C'>C</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### F  {#F data-text="F"}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=29)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="F.quuz">
            <td><code>quuz</code></td>
            <td>
                <code><a class='link' href='#E'>E</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### E  {#E data-text="E"}


*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=24)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="E.quux">
            <td>1</td>
            <td><code>quux</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>









