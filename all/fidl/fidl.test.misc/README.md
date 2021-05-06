[TOC]

# fidl.test.misc


## **PROTOCOLS**

## Echo {#Echo}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=148)*


### EchoString {#fidl.test.misc/Echo.EchoString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>



## **STRUCTS**

### Empty {#Empty}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### EmptyStructSandwich {#EmptyStructSandwich}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=46)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EmptyStructSandwich.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EmptyStructSandwich.e">
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EmptyStructSandwich.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Has2OptionalFieldStruct {#Has2OptionalFieldStruct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Has2OptionalFieldStruct.x">
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Has2OptionalFieldStruct.y">
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HasOptionalFieldStruct {#HasOptionalFieldStruct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HasOptionalFieldStruct.x">
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InlineXUnionInStruct {#InlineXUnionInStruct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=103)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InlineXUnionInStruct.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="InlineXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="InlineXUnionInStruct.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int64Struct {#Int64Struct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int64Struct.x">
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OptionalXUnionInStruct {#OptionalXUnionInStruct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OptionalXUnionInStruct.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OptionalXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="OptionalXUnionInStruct.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SampleXUnionInStruct {#SampleXUnionInStruct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=99)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SampleXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VariousDefaults {#VariousDefaults}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=140)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VariousDefaults.int64_with_default">
            <td><code>int64_with_default</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>5</td>
        </tr><tr id="VariousDefaults.string_with_default">
            <td><code>string_with_default</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>stuff</td>
        </tr><tr id="VariousDefaults.strict_enum_with_default">
            <td><code>strict_enum_with_default</code></td>
            <td>
                <code><a class='link' href='#StrictEnum'>StrictEnum</a></code>
            </td>
            <td></td>
            <td><a class='link' href='#StrictEnum.MEMBER_B'>StrictEnum.MEMBER_B</a></td>
        </tr><tr id="VariousDefaults.flexible_enum_with_default">
            <td><code>flexible_enum_with_default</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnum'>FlexibleEnum</a></code>
            </td>
            <td></td>
            <td><a class='link' href='#FlexibleEnum.MEMBER_B'>FlexibleEnum.MEMBER_B</a></td>
        </tr><tr id="VariousDefaults.bool_with_default">
            <td><code>bool_with_default</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr>
</table>



## **ENUMS**

### FlexibleEnum {#FlexibleEnum}
Type: <code>uint32</code>

*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=133)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnum.MEMBER_A">
            <td><code>MEMBER_A</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr><tr id="FlexibleEnum.MEMBER_B">
            <td><code>MEMBER_B</code></td>
            <td><code>34</code></td>
            <td></td>
        </tr><tr id="FlexibleEnum.MEMBER_C">
            <td><code>MEMBER_C</code></td>
            <td><code>45</code></td>
            <td></td>
        </tr><tr id="FlexibleEnum.MEMBER_CUSTOM_UNKNOWN">
            <td><code>MEMBER_CUSTOM_UNKNOWN</code></td>
            <td><code>89</code></td>
            <td></td>
        </tr></table>

### StrictEnum {#StrictEnum}
Type: <code>uint32</code>

*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=127)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictEnum.MEMBER_A">
            <td><code>MEMBER_A</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr><tr id="StrictEnum.MEMBER_B">
            <td><code>MEMBER_B</code></td>
            <td><code>34</code></td>
            <td></td>
        </tr><tr id="StrictEnum.MEMBER_C">
            <td><code>MEMBER_C</code></td>
            <td><code>45</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### ComplexTable {#ComplexTable}


*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=87)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ComplexTable.simple">
            <td>1</td>
            <td><code>simple</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr><tr id="ComplexTable.u">
            <td>2</td>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
        </tr><tr id="ComplexTable.strings">
            <td>3</td>
            <td><code>strings</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
        </tr></table>

### NewerSimpleTable {#NewerSimpleTable}


*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=77)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NewerSimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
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
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="NewerSimpleTable.z">
            <td>6</td>
            <td><code>z</code></td>
            <td>
                <code>int64</code>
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


*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=70)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OlderSimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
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

### PrimitiveArrayInTable {#PrimitiveArrayInTable}


*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=121)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PrimitiveArrayInTable.before">
            <td>1</td>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="PrimitiveArrayInTable.arr">
            <td>2</td>
            <td><code>arr</code></td>
            <td>
                <code>int32[9]</code>
            </td>
            <td></td>
        </tr><tr id="PrimitiveArrayInTable.after">
            <td>3</td>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### SimpleTable {#SimpleTable}


*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=60)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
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
                <code>int64</code>
            </td>
            <td></td>
        </tr></table>

### XUnionInTable {#XUnionInTable}


*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=115)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="XUnionInTable.before">
            <td>1</td>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="XUnionInTable.xu">
            <td>2</td>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
        </tr><tr id="XUnionInTable.after">
            <td>3</td>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### SampleXUnion {#SampleXUnion}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=93)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SampleXUnion.i">
            <td><code>i</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="SampleXUnion.su">
            <td><code>su</code></td>
            <td>
                <code><a class='link' href='#SimpleUnion'>SimpleUnion</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleXUnion.st">
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr></table>

### SimpleUnion {#SimpleUnion}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=52)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SimpleUnion.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.i64">
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a></code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.reserved_ordinal_3">
            <td><code>reserved_ordinal_3</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.str">
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### XUnionContainingEmptyStruct {#XUnionContainingEmptyStruct}
*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="XUnionContainingEmptyStruct.empty">
            <td><code>empty</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### FlexibleBits {#FlexibleBits}
Type: <code>uint8</code>

*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=20)*

<p>The members should be kept in sync with those in <a class='link' href='#StrictBits'>StrictBits</a>, as we have
tests parameterized on both bits types.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleBits.B">
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr><tr id="FlexibleBits.D">
            <td>D</td>
            <td>4</td>
            <td></td>
        </tr><tr id="FlexibleBits.E">
            <td>E</td>
            <td>8</td>
            <td></td>
        </tr></table>

### StrictBits {#StrictBits}
Type: <code>uint8</code>

*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictBits.B">
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr><tr id="StrictBits.D">
            <td>D</td>
            <td>4</td>
            <td></td>
        </tr><tr id="StrictBits.E">
            <td>E</td>
            <td>8</td>
            <td></td>
        </tr></table>

### Uint32Bits {#Uint32Bits}
Type: <code>uint32</code>

*Defined in [fidl.test.misc/fidl_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/lib/fidl/cpp/test/fidl_test.test.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Uint32Bits.ONE">
            <td>ONE</td>
            <td>1</td>
            <td></td>
        </tr><tr id="Uint32Bits.TWO">
            <td>TWO</td>
            <td>2</td>
            <td></td>
        </tr></table>





