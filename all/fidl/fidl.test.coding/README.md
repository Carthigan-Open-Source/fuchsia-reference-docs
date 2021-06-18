[TOC]

# fidl.test.coding




## **STRUCTS**

### BoolStruct {#BoolStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=207)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BoolStruct.val">
            <td><code>val</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int16BitsStruct {#Int16BitsStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=92)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int16BitsStruct.bits">
            <td><code>bits</code></td>
            <td>
                <code><a class='link' href='#Int16Bits'>Int16Bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int16EnumStruct {#Int16EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=137)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int16EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int16Enum'>Int16Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int32BitsStruct {#Int32BitsStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=102)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int32BitsStruct.bits">
            <td><code>bits</code></td>
            <td>
                <code><a class='link' href='#Int32Bits'>Int32Bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int32EnumStruct {#Int32EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=157)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int32EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int32Enum'>Int32Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int64EnumStruct {#Int64EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=177)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int64EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int64Enum'>Int64Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int8EnumStruct {#Int8EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int8EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Int8Enum'>Int8Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### IntStruct {#IntStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IntStruct.v">
            <td><code>v</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LLCPPStyleUnionStruct {#LLCPPStyleUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LLCPPStyleUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#LLCPPStyleUnion'>LLCPPStyleUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OptionalBoolStruct {#OptionalBoolStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=211)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OptionalBoolStruct.inner">
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#BoolStruct'>BoolStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptional {#RecursiveOptional}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=199)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RecursiveOptional.inner">
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptional'>RecursiveOptional</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleNullableXUnionStruct {#SampleNullableXUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SampleNullableXUnionStruct.opt_xu">
            <td><code>opt_xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleStrictXUnionStruct {#SampleStrictXUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=66)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SampleStrictXUnionStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleStrictXUnion'>SampleStrictXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleXUnionStruct {#SampleXUnionStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SampleXUnionStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringStruct {#StringStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=195)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StringStruct.str">
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint16EnumStruct {#Uint16EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=147)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uint16EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint16Enum'>Uint16Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint32EnumStruct {#Uint32EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=167)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uint32EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint32Enum'>Uint32Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint32VectorStruct {#Uint32VectorStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=191)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uint32VectorStruct.vec">
            <td><code>vec</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint64EnumStruct {#Uint64EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=187)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uint64EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint64Enum'>Uint64Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint8EnumStruct {#Uint8EnumStruct}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uint8EnumStruct.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Uint8Enum'>Uint8Enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Int16Enum {#Int16Enum}
Type: <code>int16</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=131)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Int16Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>-32768</code></td>
            <td></td>
        </tr><tr id="Int16Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>32767</code></td>
            <td></td>
        </tr><tr id="Int16Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Int32Enum {#Int32Enum}
Type: <code>int32</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=151)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Int32Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>-2147483648</code></td>
            <td></td>
        </tr><tr id="Int32Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>2147483647</code></td>
            <td></td>
        </tr><tr id="Int32Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Int64Enum {#Int64Enum}
Type: <code>int64</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=171)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Int64Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>-9223372036854775808</code></td>
            <td></td>
        </tr><tr id="Int64Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>9223372036854775807</code></td>
            <td></td>
        </tr><tr id="Int64Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Int8Enum {#Int8Enum}
Type: <code>int8</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=111)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Int8Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>-128</code></td>
            <td></td>
        </tr><tr id="Int8Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>127</code></td>
            <td></td>
        </tr><tr id="Int8Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint16Enum {#Uint16Enum}
Type: <code>uint16</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=141)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Uint16Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Uint16Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>65535</code></td>
            <td></td>
        </tr><tr id="Uint16Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint32Enum {#Uint32Enum}
Type: <code>uint32</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=161)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Uint32Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Uint32Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>4294967295</code></td>
            <td></td>
        </tr><tr id="Uint32Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint64Enum {#Uint64Enum}
Type: <code>uint64</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=181)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Uint64Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Uint64Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>18446744073709551615</code></td>
            <td></td>
        </tr><tr id="Uint64Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>

### Uint8Enum {#Uint8Enum}
Type: <code>uint8</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=121)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Uint8Enum.VALID_MIN">
            <td><code>VALID_MIN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Uint8Enum.VALID_MAX">
            <td><code>VALID_MAX</code></td>
            <td><code>255</code></td>
            <td></td>
        </tr><tr id="Uint8Enum.VALID_42">
            <td><code>VALID_42</code></td>
            <td><code>42</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### NewerSimpleTable {#NewerSimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=38)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NewerSimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.">
            <td>3</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.y">
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.z">
            <td>6</td>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.">
            <td>7</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### OlderSimpleTable {#OlderSimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OlderSimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="OlderSimpleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### RecursiveTable {#RecursiveTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=203)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RecursiveTable.inner">
            <td>1</td>
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptional'>RecursiveOptional</a></code>
            </td>
            <td></td>
        </tr></table>

### ResourceSimpleTable {#ResourceSimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=25)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ResourceSimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="ResourceSimpleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="ResourceSimpleTable.">
            <td>3</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="ResourceSimpleTable.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="ResourceSimpleTable.y">
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### SimpleTable {#SimpleTable}


*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=17)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>3</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.y">
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### LLCPPStyleUnion {#LLCPPStyleUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=78)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LLCPPStyleUnion.primitive">
            <td><code>primitive</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SampleStrictXUnion {#SampleStrictXUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=60)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SampleStrictXUnion.i">
            <td><code>i</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleStrictXUnion.st">
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleStrictXUnion.raw_int">
            <td><code>raw_int</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SampleUnion {#SampleUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=48)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SampleUnion.i">
            <td><code>i</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleUnion.st">
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleUnion.raw_int">
            <td><code>raw_int</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### SampleXUnion {#SampleXUnion}
*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SampleXUnion.i">
            <td><code>i</code></td>
            <td>
                <code><a class='link' href='#IntStruct'>IntStruct</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleXUnion.st">
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleXUnion.raw_int">
            <td><code>raw_int</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### Int16Bits {#Int16Bits}
Type: <code>uint16</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=86)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Int16Bits.BIT_1">
            <td>BIT_1</td>
            <td>1</td>
            <td></td>
        </tr><tr id="Int16Bits.BIT_3">
            <td>BIT_3</td>
            <td>4</td>
            <td></td>
        </tr><tr id="Int16Bits.BIT_5">
            <td>BIT_5</td>
            <td>16</td>
            <td></td>
        </tr></table>

### Int32Bits {#Int32Bits}
Type: <code>uint32</code>

*Defined in [fidl.test.coding/extra_messages.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/walker_tests/extra_messages.test.fidl;l=96)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Int32Bits.BIT_7">
            <td>BIT_7</td>
            <td>64</td>
            <td></td>
        </tr><tr id="Int32Bits.BIT_12">
            <td>BIT_12</td>
            <td>2048</td>
            <td></td>
        </tr><tr id="Int32Bits.BIT_27">
            <td>BIT_27</td>
            <td>67108864</td>
            <td></td>
        </tr></table>





