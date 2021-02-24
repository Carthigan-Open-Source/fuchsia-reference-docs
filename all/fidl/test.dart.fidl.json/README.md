[TOC]

# test.dart.fidl.json




## **STRUCTS**

### ExampleStruct {#ExampleStruct}
*Defined in [test.dart.fidl.json/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:topaz/bin/dart_fidl_json/test/fidl/dart.fidl.json.test/types.test.fidl;l=3)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.structs">
            <td><code>structs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExampleStruct2'>ExampleStruct2</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.vals">
            <td><code>vals</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.integers">
            <td><code>integers</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ExampleStruct2 {#ExampleStruct2}
*Defined in [test.dart.fidl.json/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:topaz/bin/dart_fidl_json/test/fidl/dart.fidl.json.test/types.test.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleStruct2.baz">
            <td><code>baz</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ExampleEnum {#ExampleEnum}
Type: <code>uint32</code>

*Defined in [test.dart.fidl.json/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:topaz/bin/dart_fidl_json/test/fidl/dart.fidl.json.test/types.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleEnum.val1">
            <td><code>val1</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ExampleEnum.val2">
            <td><code>val2</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="ExampleEnum.val3">
            <td><code>val3</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### ExampleTable {#ExampleTable}


*Defined in [test.dart.fidl.json/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:topaz/bin/dart_fidl_json/test/fidl/dart.fidl.json.test/types.test.fidl;l=32)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExampleTable.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="ExampleTable.">
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="ExampleTable.bar">
            <td>3</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### ExampleUnion {#ExampleUnion}
*Defined in [test.dart.fidl.json/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:topaz/bin/dart_fidl_json/test/fidl/dart.fidl.json.test/types.test.fidl;l=15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExampleUnion.struct1">
            <td><code>struct1</code></td>
            <td>
                <code><a class='link' href='#ExampleStruct'>ExampleStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="ExampleUnion.struct2">
            <td><code>struct2</code></td>
            <td>
                <code><a class='link' href='#ExampleStruct2'>ExampleStruct2</a></code>
            </td>
            <td></td>
        </tr></table>

### ExampleXUnion {#ExampleXUnion}
*Defined in [test.dart.fidl.json/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:topaz/bin/dart_fidl_json/test/fidl/dart.fidl.json.test/types.test.fidl;l=20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExampleXUnion.struct1">
            <td><code>struct1</code></td>
            <td>
                <code><a class='link' href='#ExampleStruct'>ExampleStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="ExampleXUnion.struct2">
            <td><code>struct2</code></td>
            <td>
                <code><a class='link' href='#ExampleStruct2'>ExampleStruct2</a></code>
            </td>
            <td></td>
        </tr><tr id="ExampleXUnion.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>







