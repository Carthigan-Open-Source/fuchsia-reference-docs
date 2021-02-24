[TOC]

# fidl.test.example.codingtables


## **PROTOCOLS**

## Coding {#Coding}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=96)*


### ForeignXUnions {#fidl.test.example.codingtables/Coding.ForeignXUnions}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tx</code></td>
            <td>
                <code><a class='link' href='../fidl.test.example.codingtablesdeps/'>fidl.test.example.codingtablesdeps</a>/<a class='link' href='../fidl.test.example.codingtablesdeps/#MyXUnionA'>MyXUnionA</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rx</code></td>
            <td>
                <code><a class='link' href='../fidl.test.example.codingtablesdeps/'>fidl.test.example.codingtablesdeps</a>/<a class='link' href='../fidl.test.example.codingtablesdeps/#MyXUnionA'>MyXUnionA</a>?</code>
            </td>
        </tr></table>

### MyBits {#fidl.test.example.codingtables/Coding.MyBits}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#MyBits'>MyBits</a></code>
            </td>
        </tr></table>



### MyEnum {#fidl.test.example.codingtables/Coding.MyEnum}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#MyEnum'>MyEnum</a></code>
            </td>
        </tr></table>



### MyStrictXUnion {#fidl.test.example.codingtables/Coding.MyStrictXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#MyStrictXUnion'>MyStrictXUnion</a>?</code>
            </td>
        </tr></table>



### MyStrictXUnion2 {#fidl.test.example.codingtables/Coding.MyStrictXUnion2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#MyStrictXUnion'>MyStrictXUnion</a>?</code>
            </td>
        </tr></table>



### MyXUnion {#fidl.test.example.codingtables/Coding.MyXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#MyXUnion'>MyXUnion</a>?</code>
            </td>
        </tr></table>



### MyXUnion2 {#fidl.test.example.codingtables/Coding.MyXUnion2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#MyXUnion'>MyXUnion</a>?</code>
            </td>
        </tr></table>



### NumberCollision {#fidl.test.example.codingtables/Coding.NumberCollision}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#NumberCollision'>NumberCollision</a></code>
            </td>
        </tr></table>



### SomeStruct {#fidl.test.example.codingtables/Coding.SomeStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#SomeStruct'>SomeStruct</a></code>
            </td>
        </tr></table>



### StructWithSomeFieldsRemovedFromCodingTables {#fidl.test.example.codingtables/Coding.StructWithSomeFieldsRemovedFromCodingTables}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#StructWithSomeFieldsRemovedFromCodingTables'>StructWithSomeFieldsRemovedFromCodingTables</a></code>
            </td>
        </tr></table>



### VectorOfMyStrictXUnion {#fidl.test.example.codingtables/Coding.VectorOfMyStrictXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MyStrictXUnion'>MyStrictXUnion</a>&gt;</code>
            </td>
        </tr></table>



### VectorOfMyTable {#fidl.test.example.codingtables/Coding.VectorOfMyTable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MyTable'>MyTable</a>&gt;</code>
            </td>
        </tr></table>



### VectorOfMyXUnion {#fidl.test.example.codingtables/Coding.VectorOfMyXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MyXUnion'>MyXUnion</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### A {#A}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### A1 {#A1}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### NumberCollision {#NumberCollision}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=84)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NumberCollision.a">
            <td><code>a</code></td>
            <td>
                <code>[11]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberCollision.b">
            <td><code>b</code></td>
            <td>
                <code>[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberCollision.c">
            <td><code>c</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#A'>A</a>&gt;[11]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberCollision.d">
            <td><code>d</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#A1'>A1</a>&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberCollision.e">
            <td><code>e</code></td>
            <td>
                <code>string[11]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberCollision.f">
            <td><code>f</code></td>
            <td>
                <code>string[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingAtEndStruct {#PaddingAtEndStruct}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PaddingAtEndStruct.a">
            <td><code>a</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PaddingAtEndStruct.b">
            <td><code>b</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeStruct {#SomeStruct}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SomeStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SomeStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithAllFieldsRemovedFromCodingTables {#StructWithAllFieldsRemovedFromCodingTables}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithAllFieldsRemovedFromCodingTables.a">
            <td><code>a</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithAllFieldsRemovedFromCodingTables.b">
            <td><code>b</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithAllFieldsRemovedFromCodingTables.c">
            <td><code>c</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithPadding {#StructWithPadding}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithPadding.a">
            <td><code>a</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithPadding.c">
            <td><code>c</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithSomeFieldsRemovedFromCodingTables {#StructWithSomeFieldsRemovedFromCodingTables}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.padding_struct">
            <td><code>padding_struct</code></td>
            <td>
                <code><a class='link' href='#StructWithPadding'>StructWithPadding</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.padding_at_end_struct">
            <td><code>padding_at_end_struct</code></td>
            <td>
                <code><a class='link' href='#PaddingAtEndStruct'>PaddingAtEndStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.reset_alignment">
            <td><code>reset_alignment</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.foo">
            <td><code>foo</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.arr">
            <td><code>arr</code></td>
            <td>
                <code>[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.bool_array">
            <td><code>bool_array</code></td>
            <td>
                <code>bool[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StructWithSomeFieldsRemovedFromCodingTables.bar">
            <td><code>bar</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### MyEnum {#MyEnum}
Type: <code>uint32</code>

*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyEnum.FOO">
            <td><code>FOO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MyEnum.BAR">
            <td><code>BAR</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### MyTable {#MyTable}


*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=59)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MyTable.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="MyTable.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="MyTable.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="MyTable.baz">
            <td>4</td>
            <td><code>baz</code></td>
            <td>
                <code>uint64[42]</code>
            </td>
            <td></td>
        </tr><tr id="MyTable.qux">
            <td>5</td>
            <td><code>qux</code></td>
            <td>
                <code>vector&lt;uint64&gt;[42]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### MyStrictXUnion {#MyStrictXUnion}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MyStrictXUnion.foo">
            <td><code>foo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="MyStrictXUnion.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### MyXUnion {#MyXUnion}
*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MyXUnion.foo">
            <td><code>foo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="MyXUnion.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### MyBits {#MyBits}
Type: <code>uint8</code>

*Defined in [fidl.test.example.codingtables/coding_tables.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/coding_tables_tests/coding_tables.test.fidl;l=67)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyBits.HELLO">
            <td>HELLO</td>
            <td>1</td>
            <td></td>
        </tr><tr id="MyBits.WORLD">
            <td>WORLD</td>
            <td>16</td>
            <td></td>
        </tr></table>





