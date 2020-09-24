[TOC]

# conformance




## **STRUCTS**

### ArrayOfHandles {#ArrayOfHandles}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#20)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>handle[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ArrayOfOptionalHandles {#ArrayOfOptionalHandles}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>handle[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ArrayStruct {#ArrayStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#279)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>unions</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>optional_unions</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CompatTable {#CompatTable}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#598)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#CompatTableValue'>CompatTableValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>empty</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateComponentRequest {#CreateComponentRequest}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#562)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>launch_info</code></td>
            <td>
                <code><a class='link' href='#LaunchInfo'>LaunchInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EmptyStruct {#EmptyStruct}
*Defined in [conformance/structs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/structs.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### EmptyStructSandwich {#EmptyStructSandwich}
*Defined in [conformance/structs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/structs.test.fidl#9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>es</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EmptyStructUnionStruct {#EmptyStructUnionStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#292)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#EmptyStructUnion'>EmptyStructUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FileGetAttrResponse {#FileGetAttrResponse}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#46)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FiveByte {#FiveByte}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elem1</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FiveByteInArray {#FiveByteInArray}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elems</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FiveByteInStruct {#FiveByteInStruct}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elem1</code></td>
            <td>
                <code><a class='link' href='#FiveByte'>FiveByte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem2</code></td>
            <td>
                <code><a class='link' href='#FiveByte'>FiveByte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem3</code></td>
            <td>
                <code><a class='link' href='#FiveByte'>FiveByte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FiveByteInVector {#FiveByteInVector}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elems</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FiveByte'>FiveByte</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleBitsStruct {#FlexibleBitsStruct}
*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#53)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#FlexibleBits'>FlexibleBits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleBitsUint64Struct {#FlexibleBitsUint64Struct}
*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#FlexibleBitsUint64'>FlexibleBitsUint64</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumInt16Struct {#FlexibleEnumInt16Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumInt16'>FlexibleEnumInt16</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumInt32Struct {#FlexibleEnumInt32Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumInt32'>FlexibleEnumInt32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumInt64Struct {#FlexibleEnumInt64Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumInt64'>FlexibleEnumInt64</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumInt8Struct {#FlexibleEnumInt8Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumInt8'>FlexibleEnumInt8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumUint16Struct {#FlexibleEnumUint16Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#67)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumUint16'>FlexibleEnumUint16</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumUint32Struct {#FlexibleEnumUint32Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumUint32'>FlexibleEnumUint32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumUint64Struct {#FlexibleEnumUint64Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumUint64'>FlexibleEnumUint64</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlexibleEnumUint8Struct {#FlexibleEnumUint8Struct}
*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#FlexibleEnumUint8'>FlexibleEnumUint8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int64Struct {#Int64Struct}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InterfaceConfig {#InterfaceConfig}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ip_address_config</code></td>
            <td>
                <code><a class='link' href='#IpAddressConfig'>IpAddressConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LaunchInfo {#LaunchInfo}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#551)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>url</code></td>
            <td>
                <code>string[200]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>out</code></td>
            <td>
                <code><a class='link' href='#TransformerEmptyStruct'>TransformerEmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TransformerEmptyStruct'>TransformerEmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>flat_namespace</code></td>
            <td>
                <code><a class='link' href='#TransformerEmptyStruct'>TransformerEmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='#TransformerEmptyStruct'>TransformerEmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Length2StringWrapper {#Length2StringWrapper}
*Defined in [conformance/strings.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/strings.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>length_2_string</code></td>
            <td>
                <code>string[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MixedFieldsBody {#MixedFieldsBody}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#603)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>first_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>middle_start</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>middle_end</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MixedFieldsMessage {#MixedFieldsMessage}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#612)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#MixedFieldsBody'>MixedFieldsBody</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MultipleHandleSubtypes {#MultipleHandleSubtypes}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>untyped</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MutualRecursionUnionStruct {#MutualRecursionUnionStruct}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#MutualRecursionUnion'>MutualRecursionUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyBool {#MyBool}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyByte {#MyByte}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyFloat32 {#MyFloat32}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyFloat64 {#MyFloat64}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyInt16 {#MyInt16}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyInt32 {#MyInt32}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyInt64 {#MyInt64}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyInt8 {#MyInt8}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyUint16 {#MyUint16}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyUint32 {#MyUint32}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyUint64 {#MyUint64}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyUint8 {#MyUint8}
*Defined in [conformance/primitives.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/primitives.test.fidl#31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NoCodingTablesStressor {#NoCodingTablesStressor}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#300)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>u1</code></td>
            <td>
                <code><a class='link' href='#UnionSize36Align4'>UnionSize36Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>u2</code></td>
            <td>
                <code><a class='link' href='#UnionSize36Align4'>UnionSize36Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f5</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f6</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>u3</code></td>
            <td>
                <code><a class='link' href='#UnionSize36Align4'>UnionSize36Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f7</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>p1</code></td>
            <td>
                <code><a class='link' href='#Size8Align8'>Size8Align8</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f8</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>p2</code></td>
            <td>
                <code><a class='link' href='#Size8Align8'>Size8Align8</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f9</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NodeAttributes {#NodeAttributes}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>content_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>storage_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>link_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>creation_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>modification_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLinePaddingZeroed4 {#OutOfLinePaddingZeroed4}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Uint32Struct'>Uint32Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#Uint64Struct'>Uint64Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLinePaddingZeroed6 {#OutOfLinePaddingZeroed6}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Uint16Struct'>Uint16Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#Uint64Struct'>Uint64Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLinePaddingZeroed7 {#OutOfLinePaddingZeroed7}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Uint8Struct'>Uint8Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#Uint64Struct'>Uint64Struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLineSandwich1 {#OutOfLineSandwich1}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#317)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Sandwich1'>Sandwich1</a>&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLineSandwich1WithOptUnion {#OutOfLineSandwich1WithOptUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#323)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Sandwich1WithOptUnion'>Sandwich1WithOptUnion</a>&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddedTableStruct {#PaddedTableStruct}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#216)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#PaddedTable'>PaddedTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddedUnionStruct {#PaddedUnionStruct}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#206)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#PaddedUnion'>PaddedUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingBetweenFieldsInt16Int32 {#PaddingBetweenFieldsInt16Int32}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingBetweenFieldsInt16Int64 {#PaddingBetweenFieldsInt16Int64}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingBetweenFieldsInt32Int64 {#PaddingBetweenFieldsInt32Int64}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingBetweenFieldsInt8Int16 {#PaddingBetweenFieldsInt8Int16}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingBetweenFieldsInt8Int32 {#PaddingBetweenFieldsInt8Int32}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingBetweenFieldsInt8Int64 {#PaddingBetweenFieldsInt8Int64}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject1Byte {#PaddingEndOfInlineObject1Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct1Byte'>Struct1Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject2Byte {#PaddingEndOfInlineObject2Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct2Byte'>Struct2Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject3Byte {#PaddingEndOfInlineObject3Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct3Byte'>Struct3Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject4Byte {#PaddingEndOfInlineObject4Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#86)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct4Byte'>Struct4Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject5Byte {#PaddingEndOfInlineObject5Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#90)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct5Byte'>Struct5Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject6Byte {#PaddingEndOfInlineObject6Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#94)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct6Byte'>Struct6Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObject7Byte {#PaddingEndOfInlineObject7Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#98)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Struct7Byte'>Struct7Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject1Byte {#PaddingEndOfInlineObjectBeforeNextObject1Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#102)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct1Byte'>Struct1Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject2Byte {#PaddingEndOfInlineObjectBeforeNextObject2Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#107)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct2Byte'>Struct2Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject3Byte {#PaddingEndOfInlineObjectBeforeNextObject3Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#112)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct3Byte'>Struct3Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject4Byte {#PaddingEndOfInlineObjectBeforeNextObject4Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct4Byte'>Struct4Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject5Byte {#PaddingEndOfInlineObjectBeforeNextObject5Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#122)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct5Byte'>Struct5Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject6Byte {#PaddingEndOfInlineObjectBeforeNextObject6Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct6Byte'>Struct6Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfInlineObjectBeforeNextObject7Byte {#PaddingEndOfInlineObjectBeforeNextObject7Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#132)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>in_line</code></td>
            <td>
                <code><a class='link' href='#Struct7Byte'>Struct7Byte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject1Byte {#PaddingEndOfOutOfLineObject1Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#137)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct1Byte'>Struct1Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject2Byte {#PaddingEndOfOutOfLineObject2Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#141)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct2Byte'>Struct2Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject3Byte {#PaddingEndOfOutOfLineObject3Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct3Byte'>Struct3Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject4Byte {#PaddingEndOfOutOfLineObject4Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#149)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct4Byte'>Struct4Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject5Byte {#PaddingEndOfOutOfLineObject5Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#153)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct5Byte'>Struct5Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject6Byte {#PaddingEndOfOutOfLineObject6Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#157)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct6Byte'>Struct6Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingEndOfOutOfLineObject7Byte {#PaddingEndOfOutOfLineObject7Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#161)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>out_of_line</code></td>
            <td>
                <code><a class='link' href='#Struct7Byte'>Struct7Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects1Byte {#PaddingInBetweenOutOfLineObjects1Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#165)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct1Byte'>Struct1Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects2Byte {#PaddingInBetweenOutOfLineObjects2Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#170)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct2Byte'>Struct2Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects3Byte {#PaddingInBetweenOutOfLineObjects3Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#175)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct3Byte'>Struct3Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects4Byte {#PaddingInBetweenOutOfLineObjects4Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#180)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct4Byte'>Struct4Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects5Byte {#PaddingInBetweenOutOfLineObjects5Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#185)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct5Byte'>Struct5Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects6Byte {#PaddingInBetweenOutOfLineObjects6Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#190)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct6Byte'>Struct6Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PaddingInBetweenOutOfLineObjects7Byte {#PaddingInBetweenOutOfLineObjects7Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#195)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>first</code></td>
            <td>
                <code><a class='link' href='#Struct7Byte'>Struct7Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>second</code></td>
            <td>
                <code><a class='link' href='#Struct8Byte'>Struct8Byte</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Persistent1Message {#Persistent1Message}
*Defined in [conformance/persistent.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/persistent.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#PersistentHeader'>PersistentHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Table_PersistentMessage'>Table_PersistentMessage</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PersistentHeader {#PersistentHeader}
*Defined in [conformance/persistent.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/persistent.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>magic_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptionalAndTableStruct {#RecursiveOptionalAndTableStruct}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptionalAndTable'>RecursiveOptionalAndTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptionalAndUnionStruct {#RecursiveOptionalAndUnionStruct}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptionalAndUnion'>RecursiveOptionalAndUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptionalAndVectorStruct {#RecursiveOptionalAndVectorStruct}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vec</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RecursiveOptionalStruct'>RecursiveOptionalStruct</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptionalStruct {#RecursiveOptionalStruct}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#8)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptionalStruct'>RecursiveOptionalStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptionalStructArrayWrapper {#RecursiveOptionalStructArrayWrapper}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>arr</code></td>
            <td>
                <code>[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveOptionalStructWithString {#RecursiveOptionalStructWithString}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>inner</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptionalStructWithString'>RecursiveOptionalStructWithString</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>str</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RecursiveVectorUnionStruct {#RecursiveVectorUnionStruct}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#RecursiveVectorUnion'>RecursiveVectorUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression1 {#Regression1}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#151)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f5</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f6</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression10V1 {#Regression10V1}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#496)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Regression10TableV1'>Regression10TableV1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression10V2 {#Regression10V2}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#500)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Regression10TableV2'>Regression10TableV2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression10V3 {#Regression10V3}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#504)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Regression10TableV3'>Regression10TableV3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression11 {#Regression11}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#514)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table_of_table</code></td>
            <td>
                <code><a class='link' href='#UnionWithRegression10Table'>UnionWithRegression10Table</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression2 {#Regression2}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#160)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>head</code></td>
            <td>
                <code><a class='link' href='#Regression1'>Regression1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f7</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression3 {#Regression3}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#165)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>opt_value</code></td>
            <td>
                <code><a class='link' href='#Regression2'>Regression2</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression4 {#Regression4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#330)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>s1</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f5</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f6</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression5 {#Regression5}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#349)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code><a class='link' href='#EnumUint32'>EnumUint32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code><a class='link' href='#EnumUint8'>EnumUint8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f5</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f6</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression6 {#Regression6}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#370)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code><a class='link' href='#BitsUint32'>BitsUint32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code><a class='link' href='#BitsUint8'>BitsUint8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f5</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f6</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression7TableUnionXUnion {#Regression7TableUnionXUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#410)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TableOfUnionThenXUnionThenTableThenXUnionThenUnion'>TableOfUnionThenXUnionThenTableThenXUnionThenUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression8OptUnionSize12Align4 {#Regression8OptUnionSize12Align4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#414)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>opt_union1</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>opt_union2</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>opt_union3</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression8TableWithUnionSize12Align4 {#Regression8TableWithUnionSize12Align4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#432)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TableWithUnionSize12Align4'>TableWithUnionSize12Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression8VectorOfOptUnionSize12Align4 {#Regression8VectorOfOptUnionSize12Align4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#420)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression9Message {#Regression9Message}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#466)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Regression9Result'>Regression9Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regression9Value {#Regression9Value}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#455)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#StringBoolUnion'>StringBoolUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>nullable_u</code></td>
            <td>
                <code><a class='link' href='#StringBoolUnion'>StringBoolUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ReservedFieldTableStruct {#ReservedFieldTableStruct}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#ReservedFieldTable'>ReservedFieldTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ReverseOrdinalUnionStruct {#ReverseOrdinalUnionStruct}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ReverseOrdinalUnion'>ReverseOrdinalUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich1 {#Sandwich1}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>the_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich1Message {#Sandwich1Message}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Sandwich1'>Sandwich1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich1WithOptUnion {#Sandwich1WithOptUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>opt_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich2 {#Sandwich2}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#56)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>the_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich3 {#Sandwich3}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>the_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize24Align8'>UnionSize24Align8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich4 {#Sandwich4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>the_union</code></td>
            <td>
                <code><a class='link' href='#UnionSize36Align4'>UnionSize36Align4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich4Align8 {#Sandwich4Align8}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#518)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>sandwich4</code></td>
            <td>
                <code><a class='link' href='#Sandwich4'>Sandwich4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>alignment8_enforcement</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich4Align8WithPointer {#Sandwich4Align8WithPointer}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#523)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>sandwich4</code></td>
            <td>
                <code><a class='link' href='#Sandwich4'>Sandwich4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>alignment8_enforcement</code></td>
            <td>
                <code><a class='link' href='#Size8Align8'>Size8Align8</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich4Message {#Sandwich4Message}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Sandwich4'>Sandwich4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich5 {#Sandwich5}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#94)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>union_of_union</code></td>
            <td>
                <code><a class='link' href='#UnionOfUnion'>UnionOfUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich5Message {#Sandwich5Message}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#100)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Sandwich5'>Sandwich5</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich6 {#Sandwich6}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>the_union</code></td>
            <td>
                <code><a class='link' href='#UnionWithVector'>UnionWithVector</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich7 {#Sandwich7}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#133)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>opt_sandwich1</code></td>
            <td>
                <code><a class='link' href='#Sandwich1'>Sandwich1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich7Message {#Sandwich7Message}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#139)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Sandwich7'>Sandwich7</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich8 {#Sandwich8}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>union_of_union</code></td>
            <td>
                <code><a class='link' href='#UnionOfUnion'>UnionOfUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sandwich9 {#Sandwich9}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#533)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>the_union</code></td>
            <td>
                <code><a class='link' href='#UnionWithVectorOfVectors'>UnionWithVectorOfVectors</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SimpleTableArrayStruct {#SimpleTableArrayStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#543)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>the_array</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SimpleTableThenUint64 {#SimpleTableThenUint64}
*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>number</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SingleHandle {#SingleHandle}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SingleOptionalHandle {#SingleOptionalHandle}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SingleVariantUnionStruct {#SingleVariantUnionStruct}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#SingleVariantUnion'>SingleVariantUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size5Alignment1 {#Size5Alignment1}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#248)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>data</code></td>
            <td>
                <code>uint8[5]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size5Alignment1Array {#Size5Alignment1Array}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#265)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size5Alignment1Vector {#Size5Alignment1Vector}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#257)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Size5Alignment1'>Size5Alignment1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size5Alignment4 {#Size5Alignment4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#252)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>four</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>one</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size5Alignment4Array {#Size5Alignment4Array}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#269)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size5Alignment4Vector {#Size5Alignment4Vector}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#261)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Size5Alignment4'>Size5Alignment4</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Size8Align8 {#Size8Align8}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#296)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>data</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictBitsUint16Struct {#StrictBitsUint16Struct}
*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StrictBitsUint16'>StrictBitsUint16</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictBitsUint32Struct {#StrictBitsUint32Struct}
*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StrictBitsUint32'>StrictBitsUint32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictBitsUint64Struct {#StrictBitsUint64Struct}
*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StrictBitsUint64'>StrictBitsUint64</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictBitsUint8Struct {#StrictBitsUint8Struct}
*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StrictBitsUint8'>StrictBitsUint8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumInt16Struct {#StrictEnumInt16Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumInt16'>StrictEnumInt16</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumInt32Struct {#StrictEnumInt32Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumInt32'>StrictEnumInt32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumInt64Struct {#StrictEnumInt64Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumInt64'>StrictEnumInt64</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumInt8Struct {#StrictEnumInt8Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumInt8'>StrictEnumInt8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumUint16Struct {#StrictEnumUint16Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#67)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumUint16'>StrictEnumUint16</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumUint32Struct {#StrictEnumUint32Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumUint32'>StrictEnumUint32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumUint64Struct {#StrictEnumUint64Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumUint64'>StrictEnumUint64</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictEnumUint8Struct {#StrictEnumUint8Struct}
*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#StrictEnumUint8'>StrictEnumUint8</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringUnionStruct {#StringUnionStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#441)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#StringBoolUnion'>StringBoolUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>nullable_u</code></td>
            <td>
                <code><a class='link' href='#StringBoolUnion'>StringBoolUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringUnionStructWrapper {#StringUnionStructWrapper}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#446)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>sus</code></td>
            <td>
                <code><a class='link' href='#StringUnionStruct'>StringUnionStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringUnionStructWrapperResponse {#StringUnionStructWrapperResponse}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#450)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#TransactionHeader'>TransactionHeader</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#StringUnionStructWrapper'>StringUnionStructWrapper</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringUnionVector {#StringUnionVector}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#547)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>the_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StringUnion'>StringUnion</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StringWrapper {#StringWrapper}
*Defined in [conformance/strings.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/strings.test.fidl#11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct1Byte {#Struct1Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct2Byte {#Struct2Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct3Byte {#Struct3Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct4Byte {#Struct4Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct5Byte {#Struct5Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct6Byte {#Struct6Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct7Byte {#Struct7Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#64)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct8Byte {#Struct8Byte}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructOfReverseOrdinalTable {#StructOfReverseOrdinalTable}
*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#ReverseOrdinalTable'>ReverseOrdinalTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructOfSimpleTable {#StructOfSimpleTable}
*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructOfTableWithStringAndVector {#StructOfTableWithStringAndVector}
*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#TableWithStringAndVector'>TableWithStringAndVector</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructOfTableWithXUnion {#StructOfTableWithXUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#621)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TableWithXUnion'>TableWithXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructOfUnionOfTable {#StructOfUnionOfTable}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#582)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#UnionOfTable'>UnionOfTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructSize16Align8 {#StructSize16Align8}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructSize3Align1 {#StructSize3Align1}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>three_bytes</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructSize3Align2 {#StructSize3Align2}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithArrays {#StructWithArrays}
*Defined in [conformance/arrays_and_vectors.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/arrays_and_vectors.test.fidl#16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>arr_int</code></td>
            <td>
                <code>int32[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arr_string</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arr_nullable_string</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arr_struct</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arr_nullable_struct</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arr_arr_int</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithInt {#StructWithInt}
*Defined in [conformance/arrays_and_vectors.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/arrays_and_vectors.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithOptionals {#StructWithOptionals}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>s2</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#TableWithEmptyStruct'>TableWithEmptyStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#XUnionWithEmptyStruct'>XUnionWithEmptyStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>xu2</code></td>
            <td>
                <code><a class='link' href='#XUnionWithEmptyStruct'>XUnionWithEmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#UnionWithEmptyStruct'>UnionWithEmptyStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>u2</code></td>
            <td>
                <code><a class='link' href='#UnionWithEmptyStruct'>UnionWithEmptyStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructWithVectors {#StructWithVectors}
*Defined in [conformance/arrays_and_vectors.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/arrays_and_vectors.test.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vec_empty</code></td>
            <td>
                <code>vector&lt;int32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vec_int</code></td>
            <td>
                <code>vector&lt;int32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vec_string</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vec_nullable_string</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vec_struct</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructWithInt'>StructWithInt</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vec_nullable_struct</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructWithInt'>StructWithInt</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vec_vec_int</code></td>
            <td>
                <code>vector&lt;vector&lt;int32&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct_Table_NoFields {#Struct_Table_NoFields}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#172)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#Table_NoFields'>Table_NoFields</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct_Table_TwoReservedFields {#Struct_Table_TwoReservedFields}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#181)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#Table_TwoReservedFields'>Table_TwoReservedFields</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Table_StructWithReservedSandwichStruct {#Table_StructWithReservedSandwichStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#192)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Table_StructWithReservedSandwich'>Table_StructWithReservedSandwich</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Table_StructWithUint32SandwichStruct {#Table_StructWithUint32SandwichStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#203)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Table_StructWithUint32Sandwich'>Table_StructWithUint32Sandwich</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Table_UnionWithVector_ReservedSandwichStruct {#Table_UnionWithVector_ReservedSandwichStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#213)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Table_UnionWithVector_ReservedSandwich'>Table_UnionWithVector_ReservedSandwich</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Table_UnionWithVector_StructSandwichStruct {#Table_UnionWithVector_StructSandwichStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#223)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Table_UnionWithVector_StructSandwich'>Table_UnionWithVector_StructSandwich</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestAddEthernetDeviceRequest {#TestAddEthernetDeviceRequest}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>topological_path</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#InterfaceConfig'>InterfaceConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>this_should_be_a_handle</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFlexibleXUnionInStruct {#TestFlexibleXUnionInStruct}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#90)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestInlineXUnionInStruct {#TestInlineXUnionInStruct}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestOptionalXUnionInStruct {#TestOptionalXUnionInStruct}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#80)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStrictXUnionInStruct {#TestStrictXUnionInStruct}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#86)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleStrictXUnion'>SampleStrictXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestXUnionInTable {#TestXUnionInTable}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#XUnionInTable'>XUnionInTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ThreeByte {#ThreeByte}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elem1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem3</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ThreeByteInArray {#ThreeByteInArray}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elems</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ThreeByteInStruct {#ThreeByteInStruct}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elem1</code></td>
            <td>
                <code><a class='link' href='#ThreeByte'>ThreeByte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem2</code></td>
            <td>
                <code><a class='link' href='#ThreeByte'>ThreeByte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elem3</code></td>
            <td>
                <code><a class='link' href='#ThreeByte'>ThreeByte</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ThreeByteInVector {#ThreeByteInVector}
*Defined in [conformance/alignment.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/alignment.test.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>elems</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ThreeByte'>ThreeByte</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TransactionHeader {#TransactionHeader}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>tx_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>magic_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ordinal</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TransformerEmptyStruct {#TransformerEmptyStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#284)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Uint16Struct {#Uint16Struct}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint32Struct {#Uint32Struct}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint64Struct {#Uint64Struct}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint64Uint32Uint16Uint8 {#Uint64Uint32Uint16Uint8}
*Defined in [conformance/structs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/structs.test.fidl#22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint8Struct {#Uint8Struct}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uint8Uint16Uint32Uint64 {#Uint8Uint16Uint32Uint64}
*Defined in [conformance/structs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/structs.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>f1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f2</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f3</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f4</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnionWithBoundStringStruct {#UnionWithBoundStringStruct}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code><a class='link' href='#UnionWithBoundString'>UnionWithBoundString</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VectorOfHandles {#VectorOfHandles}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VectorOfOptionalHandles {#VectorOfOptionalHandles}
*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### XUnionWithStructStruct {#XUnionWithStructStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#231)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#XUnionWithStruct'>XUnionWithStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### XUnionWithXUnionStruct {#XUnionWithXUnionStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#239)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#XUnionWithXUnion'>XUnionWithXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EnumUint32 {#EnumUint32}
Type: <code>uint32</code>

*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#340)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>MEMBER</code></td>
            <td><code>842084399</code></td>
            <td></td>
        </tr></table>

### EnumUint8 {#EnumUint8}
Type: <code>uint8</code>

*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#344)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>MEMBER</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumInt16 {#FlexibleEnumInt16}
Type: <code>int16</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>258</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>4370</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumInt32 {#FlexibleEnumInt32}
Type: <code>int32</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>16909060</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>286397204</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumInt64 {#FlexibleEnumInt64}
Type: <code>int64</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>72623859790382856</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>1230066625199609624</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumInt8 {#FlexibleEnumInt8}
Type: <code>int8</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>17</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumUint16 {#FlexibleEnumUint16}
Type: <code>uint16</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>258</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>4370</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumUint32 {#FlexibleEnumUint32}
Type: <code>uint32</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#37)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>16909060</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>286397204</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumUint64 {#FlexibleEnumUint64}
Type: <code>uint64</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#42)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>72623859790382856</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>1230066625199609624</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumUint8 {#FlexibleEnumUint8}
Type: <code>uint8</code>

*Defined in [conformance/enums_flexible.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_flexible.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### StrictEnumInt16 {#StrictEnumInt16}
Type: <code>int16</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>258</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>4370</code></td>
            <td></td>
        </tr></table>

### StrictEnumInt32 {#StrictEnumInt32}
Type: <code>int32</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>16909060</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>286397204</code></td>
            <td></td>
        </tr></table>

### StrictEnumInt64 {#StrictEnumInt64}
Type: <code>int64</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>72623859790382856</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>1230066625199609624</code></td>
            <td></td>
        </tr></table>

### StrictEnumInt8 {#StrictEnumInt8}
Type: <code>int8</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>17</code></td>
            <td></td>
        </tr></table>

### StrictEnumUint16 {#StrictEnumUint16}
Type: <code>uint16</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>258</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>4370</code></td>
            <td></td>
        </tr></table>

### StrictEnumUint32 {#StrictEnumUint32}
Type: <code>uint32</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#37)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>16909060</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>286397204</code></td>
            <td></td>
        </tr></table>

### StrictEnumUint64 {#StrictEnumUint64}
Type: <code>uint64</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#42)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>72623859790382856</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>1230066625199609624</code></td>
            <td></td>
        </tr></table>

### StrictEnumUint8 {#StrictEnumUint8}
Type: <code>uint8</code>

*Defined in [conformance/enums_strict.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/enums_strict.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FIRST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECOND</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### obj_type {#obj_type}
Type: <code>uint32</code>

*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#42)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>CHANNEL</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr>
            <td><code>EVENT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### CompatTableString {#CompatTableString}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#573)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### CompatTableValue {#CompatTableValue}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#591)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>union_member</code></td>
            <td>
                <code><a class='link' href='#CompatUnion'>CompatUnion</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>array_member</code></td>
            <td>
                <code>uint32[3]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>table_member</code></td>
            <td>
                <code><a class='link' href='#CompatTableString'>CompatTableString</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code>xunion_member</code></td>
            <td>
                <code><a class='link' href='#CompatXUnion'>CompatXUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### PaddedTable {#PaddedTable}


*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#212)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>field</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr></table>

### RecursiveOptionalAndTable {#RecursiveOptionalAndTable}


*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#30)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>recursive_optional</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptionalStruct'>RecursiveOptionalStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### Regression10TableV1 {#Regression10TableV1}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#472)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>member1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr></table>

### Regression10TableV2 {#Regression10TableV2}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#477)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>member1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>member2</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr></table>

### Regression10TableV3 {#Regression10TableV3}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#486)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>6</td>
            <td><code>z</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>7</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### ReservedFieldTable {#ReservedFieldTable}


*Defined in [conformance/handles.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/handles.test.fidl#61)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### ReverseOrdinalTable {#ReverseOrdinalTable}


*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#34)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>4</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>1</td>
            <td><code>z</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr></table>

### SimpleTable {#SimpleTable}


*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#7)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr></table>

### TableOfUnionThenXUnionThenTableThenXUnionThenUnion {#TableOfUnionThenXUnionThenTableThenXUnionThenUnion}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#404)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>member</code></td>
            <td>
                <code><a class='link' href='#UnionOfXUnionThenTableThenXUnionThenUnion'>UnionOfXUnionThenTableThenXUnionThenUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### TableOfXUnionThenUnion {#TableOfXUnionThenUnion}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#389)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>member</code></td>
            <td>
                <code><a class='link' href='#XUnionOfUnion'>XUnionOfUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### TableWithEmptyStruct {#TableWithEmptyStruct}


*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#12)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### TableWithStringAndVector {#TableWithStringAndVector}


*Defined in [conformance/tables.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/tables.test.fidl#24)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr></table>

### TableWithUnionSize12Align4 {#TableWithUnionSize12Align4}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#424)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>before</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>member</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>after</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>

### TableWithXUnion {#TableWithXUnion}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#617)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>member</code></td>
            <td>
                <code><a class='link' href='#CompatXUnion'>CompatXUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### Table_NoFields {#Table_NoFields}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#169)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### Table_PersistentMessage {#Table_PersistentMessage}


*Defined in [conformance/persistent.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/persistent.test.fidl#17)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>i</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### Table_StructWithReservedSandwich {#Table_StructWithReservedSandwich}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#185)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>s1</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>s2</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### Table_StructWithUint32Sandwich {#Table_StructWithUint32Sandwich}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#196)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>i</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>s1</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>s2</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code>i2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### Table_TwoReservedFields {#Table_TwoReservedFields}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#176)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### Table_UnionWithVector_ReservedSandwich {#Table_UnionWithVector_ReservedSandwich}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#207)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>uv</code></td>
            <td>
                <code><a class='link' href='#UnionWithVector'>UnionWithVector</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### Table_UnionWithVector_StructSandwich {#Table_UnionWithVector_StructSandwich}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#217)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>s1</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>uv</code></td>
            <td>
                <code><a class='link' href='#UnionWithVector'>UnionWithVector</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>s2</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr></table>

### TransformerSimpleTable {#TransformerSimpleTable}


*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#539)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### XUnionInTable {#XUnionInTable}


*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#9)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### CompatUnion {#CompatUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#568)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### CompatXUnion {#CompatXUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#586)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### EmptyStructUnion {#EmptyStructUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#287)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>es</code></td>
            <td>
                <code><a class='link' href='#TransformerEmptyStruct'>TransformerEmptyStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### IpAddressConfig {#IpAddressConfig}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>padding_size_24_align_4</code></td>
            <td>
                <code>uint32[6]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>dhcp</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### MutualRecursionUnion {#MutualRecursionUnion}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#46)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#MutualRecursionUnionStruct'>MutualRecursionUnionStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### PaddedUnion {#PaddedUnion}
*Defined in [conformance/padding.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/padding.test.fidl#202)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>field</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr></table>

### RecursiveOptionalAndUnion {#RecursiveOptionalAndUnion}
*Defined in [conformance/recursive_depth.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/recursive_depth.test.fidl#20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>recursive_optional</code></td>
            <td>
                <code><a class='link' href='#RecursiveOptionalStruct'>RecursiveOptionalStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### RecursiveVectorUnion {#RecursiveVectorUnion}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>vec</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RecursiveVectorUnion'>RecursiveVectorUnion</a>&gt;</code>
            </td>
            <td></td>
        </tr></table>

### Regression9Result {#Regression9Result}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#461)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>ok</code></td>
            <td>
                <code><a class='link' href='#Regression9Value'>Regression9Value</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### ReverseOrdinalUnion {#ReverseOrdinalUnion}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#24)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### SampleStrictXUnion {#SampleStrictXUnion}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#68)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>su</code></td>
            <td>
                <code><a class='link' href='#SimpleUnion'>SimpleUnion</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr></table>

### SampleXUnion {#SampleXUnion}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#62)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>su</code></td>
            <td>
                <code><a class='link' href='#SimpleUnion'>SimpleUnion</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr></table>

### SimpleUnion {#SimpleUnion}
*Defined in [conformance/mix_and_match.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/mix_and_match.test.fidl#55)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### SingleVariantUnion {#SingleVariantUnion}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### StringBoolUnion {#StringBoolUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#436)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### StringUnion {#StringUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#273)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>

### UnionAtTheBottom {#UnionAtTheBottom}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#379)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>tiny</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>

### UnionOfTable {#UnionOfTable}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#577)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr></table>

### UnionOfUnion {#UnionOfUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#86)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>size8align4</code></td>
            <td>
                <code><a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>size12align4</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>size24align8</code></td>
            <td>
                <code><a class='link' href='#UnionSize24Align8'>UnionSize24Align8</a></code>
            </td>
            <td></td>
        </tr></table>

### UnionOfXUnionThenTableThenXUnionThenUnion {#UnionOfXUnionThenTableThenXUnionThenUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#398)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>variant</code></td>
            <td>
                <code><a class='link' href='#XUnionOfTableThenXUnionThenUnion'>XUnionOfTableThenXUnionThenUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### UnionSize12Align4 {#UnionSize12Align4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused3</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>variant</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
        </tr></table>

### UnionSize24Align8 {#UnionSize24Align8}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#32)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused3</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>variant</code></td>
            <td>
                <code><a class='link' href='#StructSize16Align8'>StructSize16Align8</a></code>
            </td>
            <td></td>
        </tr></table>

### UnionSize36Align4 {#UnionSize36Align4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#68)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused3</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>variant</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td></td>
        </tr></table>

### UnionSize8Align4 {#UnionSize8Align4}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#14)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>unused2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>variant</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### UnionWithBoundString {#UnionWithBoundString}
*Defined in [conformance/union.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/union.test.fidl#7)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>boundFiveStr</code></td>
            <td>
                <code>string[5]</code>
            </td>
            <td></td>
        </tr></table>

### UnionWithEmptyStruct {#UnionWithEmptyStruct}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>force_alignment_of_8</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr></table>

### UnionWithRegression10Table {#UnionWithRegression10Table}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#508)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>at_v2</code></td>
            <td>
                <code><a class='link' href='#Regression10TableV2'>Regression10TableV2</a></code>
            </td>
            <td></td>
        </tr></table>

### UnionWithVector {#UnionWithVector}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#114)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>unused</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>vector_of_uint8</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>vector_s3_a1</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructSize3Align1'>StructSize3Align1</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>vector_s3_a2</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructSize3Align2'>StructSize3Align2</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>array_s3_a1</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>array_s3_a2</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>vector_union</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a>&gt;</code>
            </td>
            <td></td>
        </tr></table>

### UnionWithVectorOfVectors {#UnionWithVectorOfVectors}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#529)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>v</code></td>
            <td>
                <code>vector&lt;vector&lt;<a class='link' href='#StructSize3Align1'>StructSize3Align1</a>&gt;&gt;</code>
            </td>
            <td></td>
        </tr></table>

### XUnionOfTableThenXUnionThenUnion {#XUnionOfTableThenXUnionThenUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#394)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>variant</code></td>
            <td>
                <code><a class='link' href='#TableOfXUnionThenUnion'>TableOfXUnionThenUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### XUnionOfUnion {#XUnionOfUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#385)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>variant</code></td>
            <td>
                <code><a class='link' href='#UnionAtTheBottom'>UnionAtTheBottom</a></code>
            </td>
            <td></td>
        </tr></table>

### XUnionWithEmptyStruct {#XUnionWithEmptyStruct}
*Defined in [conformance/optionals.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/optionals.test.fidl#16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td></td>
        </tr></table>

### XUnionWithStruct {#XUnionWithStruct}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#227)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#StructSize3Align1'>StructSize3Align1</a></code>
            </td>
            <td></td>
        </tr></table>

### XUnionWithUnions {#XUnionWithUnions}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#243)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>u1</code></td>
            <td>
                <code><a class='link' href='#UnionSize8Align4'>UnionSize8Align4</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>u2</code></td>
            <td>
                <code><a class='link' href='#UnionSize12Align4'>UnionSize12Align4</a></code>
            </td>
            <td></td>
        </tr></table>

### XUnionWithXUnion {#XUnionWithXUnion}
*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#235)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#XUnionWithStruct'>XUnionWithStruct</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### BitsUint32 {#BitsUint32}
Type: <code>uint32</code>

*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#358)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>MEMBER_LOW_1</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>MEMBER_LOW_2</td>
            <td>2</td>
            <td></td>
        </tr><tr>
            <td>MEMBER_HIG_1</td>
            <td>268435456</td>
            <td></td>
        </tr><tr>
            <td>MEMBER_HIG_2</td>
            <td>536870912</td>
            <td></td>
        </tr></table>

### BitsUint8 {#BitsUint8}
Type: <code>uint8</code>

*Defined in [conformance/transformer.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/transformer.test.fidl#365)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>MEMBER</td>
            <td>8</td>
            <td></td>
        </tr></table>

### FlexibleBits {#FlexibleBits}
Type: <code>uint32</code>

*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr></table>

### FlexibleBitsUint64 {#FlexibleBitsUint64}
Type: <code>uint64</code>

*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr></table>

### StrictBitsUint16 {#StrictBitsUint16}
Type: <code>uint16</code>

*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr></table>

### StrictBitsUint32 {#StrictBitsUint32}
Type: <code>uint32</code>

*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr></table>

### StrictBitsUint64 {#StrictBitsUint64}
Type: <code>uint64</code>

*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr></table>

### StrictBitsUint8 {#StrictBitsUint8}
Type: <code>uint8</code>

*Defined in [conformance/bits.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/tests/fidl/conformance_suite/bits.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>A</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>B</td>
            <td>2</td>
            <td></td>
        </tr></table>





