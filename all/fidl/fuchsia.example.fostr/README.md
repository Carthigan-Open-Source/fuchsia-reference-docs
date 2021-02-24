[TOC]

# fuchsia.example.fostr




## **STRUCTS**

### MyStruct {#MyStruct}
*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MyStruct.nums">
            <td><code>nums</code></td>
            <td>
                <code>vector&lt;int32&gt;[10]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MyStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MyStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#MyXunion'>MyXunion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MyStruct.my_uint8">
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MyStruct.my_int8">
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ExampleEnum {#ExampleEnum}
Type: <code>uint32</code>

*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleEnum.FOO">
            <td><code>FOO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ExampleEnum.BAR_BAZ">
            <td><code>BAR_BAZ</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### SimpleTable {#SimpleTable}


*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=38)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.y">
            <td>3</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#MyStruct'>MyStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.z">
            <td>4</td>
            <td><code>z</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.my_uint8">
            <td>5</td>
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.my_int8">
            <td>6</td>
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### MyUnion {#MyUnion}
*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MyUnion.i">
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="MyUnion.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="MyUnion.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="MyUnion.my_uint8">
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="MyUnion.my_int8">
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr></table>

### MyXunion {#MyXunion}
*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MyXunion.i">
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="MyXunion.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="MyXunion.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="MyXunion.my_uint8">
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="MyXunion.my_int8">
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### ExampleBits {#ExampleBits}
Type: <code>uint32</code>

*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=3)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleBits.A">
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr id="ExampleBits.B">
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr><tr id="ExampleBits.C">
            <td>C</td>
            <td>4</td>
            <td></td>
        </tr></table>





