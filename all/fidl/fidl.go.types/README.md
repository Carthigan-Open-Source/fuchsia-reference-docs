<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.go.types







## **ENUMS**

### EmptyFlexibleEnum [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EmptyFlexibleEnum}
Type: <code>uint32</code>

*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=33)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr></table>

### FlexibleEnum [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleEnum}
Type: <code>uint32</code>

*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnum.MEMBER_A">
            <td><code>MEMBER_A</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnum.MEMBER_B">
            <td><code>MEMBER_B</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnum.MEMBER_C">
            <td><code>MEMBER_C</code></td>
            <td><code>45</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnum.MEMBER_CUSTOM_UNKNOWN">
            <td><code>MEMBER_CUSTOM_UNKNOWN</code></td>
            <td><code>89</code></td>
            <td>
</td>
        </tr></table>

### StrictEnum [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StrictEnum}
Type: <code>uint32</code>

*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictEnum.MEMBER_A">
            <td><code>MEMBER_A</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="StrictEnum.MEMBER_B">
            <td><code>MEMBER_B</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="StrictEnum.MEMBER_C">
            <td><code>MEMBER_C</code></td>
            <td><code>45</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### SimpleTable  {#SimpleTable data-text="SimpleTable"}


*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=35)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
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
        </tr><tr id="SimpleTable.">
            <td>3</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.y">
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### ExampleFlexibleUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExampleFlexibleUnion data-text="ExampleFlexibleUnion"}
*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=49)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExampleFlexibleUnion.">
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.">
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.foo">
            <td>4</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.bar">
            <td>5</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.baz">
            <td>6</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.a">
            <td>7</td>
            <td><code>a</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleFlexibleUnion.d">
            <td>8</td>
            <td><code>d</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
        </tr></table>

### ExampleStrictUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExampleStrictUnion data-text="ExampleStrictUnion"}
*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=43)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExampleStrictUnion.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleStrictUnion.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleStrictUnion.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### FlexibleBits [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleBits}
Type: <code>uint32</code>

*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleBits.MEMBER_A">
            <td>MEMBER_A</td>
            <td>8</td>
            <td>
</td>
        </tr><tr id="FlexibleBits.MEMBER_B">
            <td>MEMBER_B</td>
            <td>16</td>
            <td>
</td>
        </tr><tr id="FlexibleBits.MEMBER_C">
            <td>MEMBER_C</td>
            <td>32</td>
            <td>
</td>
        </tr></table>

### StrictBits [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StrictBits}
Type: <code>uint32</code>

*Defined in [fidl.go.types/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/go_bindings_test/types.test.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictBits.MEMBER_A">
            <td>MEMBER_A</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="StrictBits.MEMBER_B">
            <td>MEMBER_B</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="StrictBits.MEMBER_C">
            <td>MEMBER_C</td>
            <td>4</td>
            <td>
</td>
        </tr></table>





