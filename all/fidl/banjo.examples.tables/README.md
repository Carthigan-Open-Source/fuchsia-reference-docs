[TOC]

# banjo.examples.tables




## **STRUCTS**

### A {#A}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="A.foo">
            <td><code>foo</code></td>
            <td>
                <code><a class='link' href='#B'>B</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### B {#B}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="B.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#A'>A</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### C {#C}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="C.baz">
            <td><code>baz</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### D {#D}
*Defined in [banjo.examples.tables/tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/tables.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="D.qux">
            <td><code>qux</code></td>
            <td>
                <code><a class='link' href='#C'>C</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













