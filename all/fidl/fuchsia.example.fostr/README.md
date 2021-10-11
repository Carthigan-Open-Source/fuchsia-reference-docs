<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.example.fostr





## **STRUCTS**

### MyStruct  {#MyStruct data-text="MyStruct"}
*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MyStruct.nums">
            <td><code>nums</code></td>
            <td>
                <code>vector&lt;int32&gt;[10]?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MyStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MyStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#MyXunion'>MyXunion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MyStruct.my_uint8">
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MyStruct.my_int8">
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ExampleEnum [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleEnum}
Type: <code>uint32</code>

*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleEnum.FOO">
            <td><code>FOO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ExampleEnum.BAR_BAZ">
            <td><code>BAR_BAZ</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### SimpleTable  {#SimpleTable data-text="SimpleTable"}


*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=41)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.y">
            <td>3</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#MyStruct'>MyStruct</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.z">
            <td>4</td>
            <td><code>z</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.my_uint8">
            <td>5</td>
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.my_int8">
            <td>6</td>
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### MyUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MyUnion data-text="MyUnion"}
*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MyUnion.i">
            <td>1</td>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="MyUnion.b">
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="MyUnion.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="MyUnion.my_uint8">
            <td>4</td>
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="MyUnion.my_int8">
            <td>5</td>
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
        </tr></table>

### MyXunion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MyXunion data-text="MyXunion"}
*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=25)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MyXunion.i">
            <td>1</td>
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="MyXunion.b">
            <td>2</td>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="MyXunion.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="MyXunion.my_uint8">
            <td>4</td>
            <td><code>my_uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="MyXunion.my_int8">
            <td>5</td>
            <td><code>my_int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### ExampleBits [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleBits}
Type: <code>uint32</code>

*Defined in [fuchsia.example.fostr/fostr.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:garnet/public/lib/fostr/test/fuchsia.example.fostr/fostr.test.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleBits.A">
            <td>A</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="ExampleBits.B">
            <td>B</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="ExampleBits.C">
            <td>C</td>
            <td>4</td>
            <td>
</td>
        </tr></table>





