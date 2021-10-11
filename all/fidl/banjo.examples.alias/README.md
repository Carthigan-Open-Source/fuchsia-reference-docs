<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.alias





## **STRUCTS**

### SomeStruct  {#SomeStruct data-text="SomeStruct"}
*Defined in [banjo.examples.alias/alias.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/alias.test.fidl;l=11)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SomeStruct.one">
            <td><code>one</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SomeStruct.two">
            <td><code>two</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SomeStruct.primitive">
            <td><code>primitive</code></td>
            <td>
                <code><a class='link' href='#FirstPrimitive'>FirstPrimitive</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SomeStruct.vector_alias">
            <td><code>vector_alias</code></td>
            <td>
                <code><a class='link' href='#VectorAlias'>VectorAlias</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SomeStruct.array_alias">
            <td><code>array_alias</code></td>
            <td>
                <code><a class='link' href='#ArrayAlias'>ArrayAlias</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SomeStruct.nested_alias">
            <td><code>nested_alias</code></td>
            <td>
                <code><a class='link' href='#NestedArrayAlias'>NestedArrayAlias</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ArrayAlias">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/alias.test.fidl;l=8">ArrayAlias</a></td>
            <td>
                <code>array</code>[<code>32</code>]</td>
            <td>
</td>
        </tr><tr id="FirstPrimitive">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/alias.test.fidl;l=6">FirstPrimitive</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr><tr id="NestedArrayAlias">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/alias.test.fidl;l=9">NestedArrayAlias</a></td>
            <td>
                <code>array</code>[<code>32</code>]</td>
            <td>
</td>
        </tr><tr id="SecondStruct">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/alias.test.fidl;l=20">SecondStruct</a></td>
            <td>
                <code>banjo.examples.alias/SomeStruct</code></td>
            <td>
</td>
        </tr><tr id="VectorAlias">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/alias.test.fidl;l=7">VectorAlias</a></td>
            <td>
                <code>vector</code>[<code>32</code>]</td>
            <td>
</td>
        </tr></table>

