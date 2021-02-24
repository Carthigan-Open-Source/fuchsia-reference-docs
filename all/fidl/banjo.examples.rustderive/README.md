[TOC]

# banjo.examples.rustderive




## **STRUCTS**

### Bar {#Bar}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Bar.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Foo'>Foo</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Bar.baz">
            <td><code>baz</code></td>
            <td>
                <code><a class='link' href='#Baz'>Baz</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Bar2 {#Bar2}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Bar2.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Foo2'>Foo2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Bar2.baz">
            <td><code>baz</code></td>
            <td>
                <code><a class='link' href='#Baz2'>Baz2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Baz {#Baz}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=60)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Baz.foo">
            <td><code>foo</code></td>
            <td>
                <code><a class='link' href='#Foo'>Foo</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Baz.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Bar'>Bar</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Baz.baz">
            <td><code>baz</code></td>
            <td>
                <code><a class='link' href='#Baz'>Baz</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Baz2 {#Baz2}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Baz2.foo">
            <td><code>foo</code></td>
            <td>
                <code><a class='link' href='#Foo2'>Foo2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Baz2.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Bar2'>Bar2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Baz2.baz">
            <td><code>baz</code></td>
            <td>
                <code><a class='link' href='#Baz2'>Baz2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Baz2.some_union">
            <td><code>some_union</code></td>
            <td>
                <code><a class='link' href='#SomeUnion'>SomeUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BigArrayStruct {#BigArrayStruct}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BigArrayStruct.big_array">
            <td><code>big_array</code></td>
            <td>
                <code>uint8[2048]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EnumGrandParentStruct {#EnumGrandParentStruct}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnumGrandParentStruct.field">
            <td><code>field</code></td>
            <td>
                <code><a class='link' href='#EnumParentStruct'>EnumParentStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EnumParentStruct {#EnumParentStruct}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnumParentStruct.some_enum">
            <td><code>some_enum</code></td>
            <td>
                <code><a class='link' href='#SomeEnum'>SomeEnum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Foo {#Foo}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Foo.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Bar'>Bar</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Foo2 {#Foo2}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=68)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Foo2.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Bar2'>Bar2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SmallArrayStruct {#SmallArrayStruct}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SmallArrayStruct.small_array">
            <td><code>small_array</code></td>
            <td>
                <code>uint8[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnionGrandParentStruct {#UnionGrandParentStruct}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UnionGrandParentStruct.field">
            <td><code>field</code></td>
            <td>
                <code><a class='link' href='#UnionParentStruct'>UnionParentStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnionParentStruct {#UnionParentStruct}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UnionParentStruct.some_union">
            <td><code>some_union</code></td>
            <td>
                <code><a class='link' href='#SomeUnion'>SomeUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SomeEnum {#SomeEnum}
Type: <code>uint32</code>

*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SomeEnum.v1">
            <td><code>v1</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SomeEnum.v2">
            <td><code>v2</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### SomeUnion {#SomeUnion}
*Defined in [banjo.examples.rustderive/rustderive.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=12)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SomeUnion.bytes1">
            <td><code>bytes1</code></td>
            <td>
                <code>uint8[8]</code>
            </td>
            <td></td>
        </tr><tr id="SomeUnion.bytes2">
            <td><code>bytes2</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LARGE_ARRAY_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=8">LARGE_ARRAY_SIZE</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SMALL_ARRAY_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/rustderive.test.fidl;l=7">SMALL_ARRAY_SIZE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



