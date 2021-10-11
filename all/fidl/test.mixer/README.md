<link rel="stylesheet" href="../style.css" />

[TOC]

# test.mixer





## **STRUCTS**

### ExampleHandleStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExampleHandleStruct data-text="ExampleHandleStruct"}
*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=38)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleHandleStruct.channel">
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ExampleStruct  {#ExampleStruct data-text="ExampleStruct"}
*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=21)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleStruct.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ExampleFlexibleEnum [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleFlexibleEnum}
Type: <code>uint8</code>

*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleFlexibleEnum.E">
            <td><code>E</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### ExampleStrictEnum [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleStrictEnum}
Type: <code>uint8</code>

*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=17)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleStrictEnum.E">
            <td><code>E</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### ExampleTable  {#ExampleTable data-text="ExampleTable"}


*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=25)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ExampleTable.s">
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### ExampleFlexibleUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExampleFlexibleUnion data-text="ExampleFlexibleUnion"}
*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=34)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExampleFlexibleUnion.s">
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>

### ExampleStrictUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExampleStrictUnion data-text="ExampleStrictUnion"}
*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=30)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExampleStrictUnion.s">
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### ExampleFlexibleBits [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleFlexibleBits}
Type: <code>uint8</code>

*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=5)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleFlexibleBits.B">
            <td>B</td>
            <td>1</td>
            <td>
</td>
        </tr></table>

### ExampleStrictBits [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleStrictBits}
Type: <code>uint8</code>

*Defined in [test.mixer/mixer.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/gidl/mixer/testdata/mixer.test.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleStrictBits.B">
            <td>B</td>
            <td>1</td>
            <td>
</td>
        </tr></table>





