[TOC]

# fidl.test.compatibility


## **PROTOCOLS**

## Echo {#Echo}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=572)*


### EchoArrays {#fidl.test.compatibility/Echo.EchoArrays}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ArraysStruct'>ArraysStruct</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ArraysStruct'>ArraysStruct</a></code>
            </td>
        </tr></table>

### EchoArraysWithError {#fidl.test.compatibility/Echo.EchoArraysWithError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ArraysStruct'>ArraysStruct</a></code>
            </td>
        </tr><tr>
            <td><code>result_err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>result_variant</code></td>
            <td>
                <code><a class='link' href='#RespondWith'>RespondWith</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoArraysWithError_Result'>Echo_EchoArraysWithError_Result</a></code>
            </td>
        </tr></table>

### EchoEvent {#fidl.test.compatibility/Echo.EchoEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Struct'>Struct</a></code>
            </td>
        </tr></table>

### EchoStruct {#fidl.test.compatibility/Echo.EchoStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Struct'>Struct</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Struct'>Struct</a></code>
            </td>
        </tr></table>

### EchoStructNoRetVal {#fidl.test.compatibility/Echo.EchoStructNoRetVal}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Struct'>Struct</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### EchoStructWithError {#fidl.test.compatibility/Echo.EchoStructWithError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Struct'>Struct</a></code>
            </td>
        </tr><tr>
            <td><code>result_err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>result_variant</code></td>
            <td>
                <code><a class='link' href='#RespondWith'>RespondWith</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoStructWithError_Result'>Echo_EchoStructWithError_Result</a></code>
            </td>
        </tr></table>

### EchoTable {#fidl.test.compatibility/Echo.EchoTable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#AllTypesTable'>AllTypesTable</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#AllTypesTable'>AllTypesTable</a></code>
            </td>
        </tr></table>

### EchoTableWithError {#fidl.test.compatibility/Echo.EchoTableWithError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#AllTypesTable'>AllTypesTable</a></code>
            </td>
        </tr><tr>
            <td><code>result_err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>result_variant</code></td>
            <td>
                <code><a class='link' href='#RespondWith'>RespondWith</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoTableWithError_Result'>Echo_EchoTableWithError_Result</a></code>
            </td>
        </tr></table>

### EchoVectors {#fidl.test.compatibility/Echo.EchoVectors}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#VectorsStruct'>VectorsStruct</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#VectorsStruct'>VectorsStruct</a></code>
            </td>
        </tr></table>

### EchoVectorsWithError {#fidl.test.compatibility/Echo.EchoVectorsWithError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#VectorsStruct'>VectorsStruct</a></code>
            </td>
        </tr><tr>
            <td><code>result_err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>result_variant</code></td>
            <td>
                <code><a class='link' href='#RespondWith'>RespondWith</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoVectorsWithError_Result'>Echo_EchoVectorsWithError_Result</a></code>
            </td>
        </tr></table>

### EchoXunions {#fidl.test.compatibility/Echo.EchoXunions}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AllTypesXunion'>AllTypesXunion</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AllTypesXunion'>AllTypesXunion</a>&gt;</code>
            </td>
        </tr></table>

### EchoXunionsWithError {#fidl.test.compatibility/Echo.EchoXunionsWithError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AllTypesXunion'>AllTypesXunion</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>result_err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
        </tr><tr>
            <td><code>forward_to_server</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>result_variant</code></td>
            <td>
                <code><a class='link' href='#RespondWith'>RespondWith</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoXunionsWithError_Result'>Echo_EchoXunionsWithError_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ArraysStruct {#ArraysStruct}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=457)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArraysStruct.bools">
            <td><code>bools</code></td>
            <td>
                <code>bool[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.int8s">
            <td><code>int8s</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.int16s">
            <td><code>int16s</code></td>
            <td>
                <code>int16[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.int32s">
            <td><code>int32s</code></td>
            <td>
                <code>int32[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.int64s">
            <td><code>int64s</code></td>
            <td>
                <code>int64[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.uint8s">
            <td><code>uint8s</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.uint16s">
            <td><code>uint16s</code></td>
            <td>
                <code>uint16[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.uint32s">
            <td><code>uint32s</code></td>
            <td>
                <code>uint32[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.uint64s">
            <td><code>uint64s</code></td>
            <td>
                <code>uint64[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.float32s">
            <td><code>float32s</code></td>
            <td>
                <code>float32[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.float64s">
            <td><code>float64s</code></td>
            <td>
                <code>float64[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.enums">
            <td><code>enums</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.bits">
            <td><code>bits</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.handles">
            <td><code>handles</code></td>
            <td>
                <code>handle[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.nullable_handles">
            <td><code>nullable_handles</code></td>
            <td>
                <code>handle[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.strings">
            <td><code>strings</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.nullable_strings">
            <td><code>nullable_strings</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.structs">
            <td><code>structs</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.nullable_structs">
            <td><code>nullable_structs</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.unions">
            <td><code>unions</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.nullable_unions">
            <td><code>nullable_unions</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.arrays">
            <td><code>arrays</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.vectors">
            <td><code>vectors</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.nullable_vectors">
            <td><code>nullable_vectors</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.tables">
            <td><code>tables</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ArraysStruct.xunions">
            <td><code>xunions</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Echo_EchoArraysWithError_Response {#Echo_EchoArraysWithError_Response}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=591)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Echo_EchoArraysWithError_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ArraysStruct'>ArraysStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Echo_EchoStructWithError_Response {#Echo_EchoStructWithError_Response}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=582)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Echo_EchoStructWithError_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Struct'>Struct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Echo_EchoTableWithError_Response {#Echo_EchoTableWithError_Response}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=601)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Echo_EchoTableWithError_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#AllTypesTable'>AllTypesTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Echo_EchoVectorsWithError_Response {#Echo_EchoVectorsWithError_Response}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=596)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Echo_EchoVectorsWithError_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#VectorsStruct'>VectorsStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Echo_EchoXunionsWithError_Response {#Echo_EchoXunionsWithError_Response}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=606)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Echo_EchoXunionsWithError_Response.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AllTypesXunion'>AllTypesXunion</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Struct {#Struct}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=427)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Struct.primitive_types">
            <td><code>primitive_types</code></td>
            <td>
                <code><a class='link' href='#primitive_types'>primitive_types</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.default_values">
            <td><code>default_values</code></td>
            <td>
                <code><a class='link' href='#default_values'>default_values</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.arrays">
            <td><code>arrays</code></td>
            <td>
                <code><a class='link' href='#arrays'>arrays</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.arrays_2d">
            <td><code>arrays_2d</code></td>
            <td>
                <code><a class='link' href='#arrays_2d'>arrays_2d</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.vectors">
            <td><code>vectors</code></td>
            <td>
                <code><a class='link' href='#vectors'>vectors</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.handles">
            <td><code>handles</code></td>
            <td>
                <code><a class='link' href='#handles'>handles</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.strings">
            <td><code>strings</code></td>
            <td>
                <code><a class='link' href='#strings'>strings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.default_enum">
            <td><code>default_enum</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.i8_enum">
            <td><code>i8_enum</code></td>
            <td>
                <code><a class='link' href='#i8_enum'>i8_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.i16_enum">
            <td><code>i16_enum</code></td>
            <td>
                <code><a class='link' href='#i16_enum'>i16_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.i32_enum">
            <td><code>i32_enum</code></td>
            <td>
                <code><a class='link' href='#i32_enum'>i32_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.i64_enum">
            <td><code>i64_enum</code></td>
            <td>
                <code><a class='link' href='#i64_enum'>i64_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u8_enum">
            <td><code>u8_enum</code></td>
            <td>
                <code><a class='link' href='#u8_enum'>u8_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u16_enum">
            <td><code>u16_enum</code></td>
            <td>
                <code><a class='link' href='#u16_enum'>u16_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u32_enum">
            <td><code>u32_enum</code></td>
            <td>
                <code><a class='link' href='#u32_enum'>u32_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u64_enum">
            <td><code>u64_enum</code></td>
            <td>
                <code><a class='link' href='#u64_enum'>u64_enum</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.default_bits">
            <td><code>default_bits</code></td>
            <td>
                <code><a class='link' href='#default_bits'>default_bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u8_bits">
            <td><code>u8_bits</code></td>
            <td>
                <code><a class='link' href='#u8_bits'>u8_bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u16_bits">
            <td><code>u16_bits</code></td>
            <td>
                <code><a class='link' href='#u16_bits'>u16_bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u32_bits">
            <td><code>u32_bits</code></td>
            <td>
                <code><a class='link' href='#u32_bits'>u32_bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.u64_bits">
            <td><code>u64_bits</code></td>
            <td>
                <code><a class='link' href='#u64_bits'>u64_bits</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.structs">
            <td><code>structs</code></td>
            <td>
                <code><a class='link' href='#structs'>structs</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.unions">
            <td><code>unions</code></td>
            <td>
                <code><a class='link' href='#unions'>unions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#this_is_a_table'>this_is_a_table</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.xunion">
            <td><code>xunion</code></td>
            <td>
                <code><a class='link' href='#this_is_a_xunion'>this_is_a_xunion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Struct.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VectorsStruct {#VectorsStruct}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=487)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorsStruct.bools">
            <td><code>bools</code></td>
            <td>
                <code>vector&lt;bool&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.int8s">
            <td><code>int8s</code></td>
            <td>
                <code>vector&lt;int8&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.int16s">
            <td><code>int16s</code></td>
            <td>
                <code>vector&lt;int16&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.int32s">
            <td><code>int32s</code></td>
            <td>
                <code>vector&lt;int32&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.int64s">
            <td><code>int64s</code></td>
            <td>
                <code>vector&lt;int64&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.uint8s">
            <td><code>uint8s</code></td>
            <td>
                <code>vector&lt;uint8&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.uint16s">
            <td><code>uint16s</code></td>
            <td>
                <code>vector&lt;uint16&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.uint32s">
            <td><code>uint32s</code></td>
            <td>
                <code>vector&lt;uint32&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.uint64s">
            <td><code>uint64s</code></td>
            <td>
                <code>vector&lt;uint64&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.float32s">
            <td><code>float32s</code></td>
            <td>
                <code>vector&lt;float32&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.float64s">
            <td><code>float64s</code></td>
            <td>
                <code>vector&lt;float64&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.enums">
            <td><code>enums</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#default_enum'>default_enum</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.bits">
            <td><code>bits</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#default_bits'>default_bits</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.handles">
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;handle&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.nullable_handles">
            <td><code>nullable_handles</code></td>
            <td>
                <code>vector&lt;handle&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.strings">
            <td><code>strings</code></td>
            <td>
                <code>vector&lt;string&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.nullable_strings">
            <td><code>nullable_strings</code></td>
            <td>
                <code>vector&lt;string&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.structs">
            <td><code>structs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#this_is_a_struct'>this_is_a_struct</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.nullable_structs">
            <td><code>nullable_structs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#this_is_a_struct'>this_is_a_struct</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.unions">
            <td><code>unions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#this_is_a_union'>this_is_a_union</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.nullable_unions">
            <td><code>nullable_unions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#this_is_a_union'>this_is_a_union</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.arrays">
            <td><code>arrays</code></td>
            <td>
                <code>vector&lt;array&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.vectors">
            <td><code>vectors</code></td>
            <td>
                <code>vector&lt;vector&lt;uint32&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.nullable_vectors">
            <td><code>nullable_vectors</code></td>
            <td>
                <code>vector&lt;vector&lt;uint32&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.tables">
            <td><code>tables</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#this_is_a_table'>this_is_a_table</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorsStruct.xunions">
            <td><code>xunions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#this_is_a_xunion'>this_is_a_xunion</a>&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### arrays {#arrays}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=89)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="arrays.b_0">
            <td><code>b_0</code></td>
            <td>
                <code>bool[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i8_0">
            <td><code>i8_0</code></td>
            <td>
                <code>int8[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i16_0">
            <td><code>i16_0</code></td>
            <td>
                <code>int16[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i32_0">
            <td><code>i32_0</code></td>
            <td>
                <code>int32[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i64_0">
            <td><code>i64_0</code></td>
            <td>
                <code>int64[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u8_0">
            <td><code>u8_0</code></td>
            <td>
                <code>uint8[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u16_0">
            <td><code>u16_0</code></td>
            <td>
                <code>uint16[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u32_0">
            <td><code>u32_0</code></td>
            <td>
                <code>uint32[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u64_0">
            <td><code>u64_0</code></td>
            <td>
                <code>uint64[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.f32_0">
            <td><code>f32_0</code></td>
            <td>
                <code>float32[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.f64_0">
            <td><code>f64_0</code></td>
            <td>
                <code>float64[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.handle_0">
            <td><code>handle_0</code></td>
            <td>
                <code>handle[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.b_1">
            <td><code>b_1</code></td>
            <td>
                <code>bool[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i8_1">
            <td><code>i8_1</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i16_1">
            <td><code>i16_1</code></td>
            <td>
                <code>int16[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i32_1">
            <td><code>i32_1</code></td>
            <td>
                <code>int32[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.i64_1">
            <td><code>i64_1</code></td>
            <td>
                <code>int64[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u8_1">
            <td><code>u8_1</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u16_1">
            <td><code>u16_1</code></td>
            <td>
                <code>uint16[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u32_1">
            <td><code>u32_1</code></td>
            <td>
                <code>uint32[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.u64_1">
            <td><code>u64_1</code></td>
            <td>
                <code>uint64[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.f32_1">
            <td><code>f32_1</code></td>
            <td>
                <code>float32[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.f64_1">
            <td><code>f64_1</code></td>
            <td>
                <code>float64[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays.handle_1">
            <td><code>handle_1</code></td>
            <td>
                <code>handle[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### arrays_2d {#arrays_2d}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=116)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="arrays_2d.b">
            <td><code>b</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.i8">
            <td><code>i8</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.i16">
            <td><code>i16</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.i32">
            <td><code>i32</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.i64">
            <td><code>i64</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.u8">
            <td><code>u8</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.u16">
            <td><code>u16</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.u32">
            <td><code>u32</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.u64">
            <td><code>u64</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.f32">
            <td><code>f32</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.f64">
            <td><code>f64</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="arrays_2d.handle_handle">
            <td><code>handle_handle</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### default_values {#default_values}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=69)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="default_values.b1">
            <td><code>b1</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr><tr id="default_values.b2">
            <td><code>b2</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>false</td>
        </tr><tr id="default_values.i8">
            <td><code>i8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>-23</td>
        </tr><tr id="default_values.i16">
            <td><code>i16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>34</td>
        </tr><tr id="default_values.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>-34595</td>
        </tr><tr id="default_values.i64">
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>3948038</td>
        </tr><tr id="default_values.u8">
            <td><code>u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>0</td>
        </tr><tr id="default_values.u16">
            <td><code>u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>348</td>
        </tr><tr id="default_values.u32">
            <td><code>u32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>9038</td>
        </tr><tr id="default_values.u64">
            <td><code>u64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>19835</td>
        </tr><tr id="default_values.f32">
            <td><code>f32</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>1.3</td>
        </tr><tr id="default_values.f64">
            <td><code>f64</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>5.4e-06</td>
        </tr><tr id="default_values.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>hello</td>
        </tr>
</table>

### handles {#handles}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=261)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="handles.handle_handle">
            <td><code>handle_handle</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.process_handle">
            <td><code>process_handle</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.thread_handle">
            <td><code>thread_handle</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.vmo_handle">
            <td><code>vmo_handle</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.event_handle">
            <td><code>event_handle</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.port_handle">
            <td><code>port_handle</code></td>
            <td>
                <code>handle&lt;port&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.socket_handle">
            <td><code>socket_handle</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.eventpair_handle">
            <td><code>eventpair_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.job_handle">
            <td><code>job_handle</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.vmar_handle">
            <td><code>vmar_handle</code></td>
            <td>
                <code>handle&lt;vmar&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.fifo_handle">
            <td><code>fifo_handle</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.timer_handle">
            <td><code>timer_handle</code></td>
            <td>
                <code>handle&lt;timer&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_handle_handle">
            <td><code>nullable_handle_handle</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_process_handle">
            <td><code>nullable_process_handle</code></td>
            <td>
                <code>handle&lt;process&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_thread_handle">
            <td><code>nullable_thread_handle</code></td>
            <td>
                <code>handle&lt;thread&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_vmo_handle">
            <td><code>nullable_vmo_handle</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_channel_handle">
            <td><code>nullable_channel_handle</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_event_handle">
            <td><code>nullable_event_handle</code></td>
            <td>
                <code>handle&lt;event&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_port_handle">
            <td><code>nullable_port_handle</code></td>
            <td>
                <code>handle&lt;port&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_interrupt_handle">
            <td><code>nullable_interrupt_handle</code></td>
            <td>
                <code>handle&lt;interrupt&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_log_handle">
            <td><code>nullable_log_handle</code></td>
            <td>
                <code>handle&lt;debuglog&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_socket_handle">
            <td><code>nullable_socket_handle</code></td>
            <td>
                <code>handle&lt;socket&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_eventpair_handle">
            <td><code>nullable_eventpair_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_job_handle">
            <td><code>nullable_job_handle</code></td>
            <td>
                <code>handle&lt;job&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_vmar_handle">
            <td><code>nullable_vmar_handle</code></td>
            <td>
                <code>handle&lt;vmar&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_fifo_handle">
            <td><code>nullable_fifo_handle</code></td>
            <td>
                <code>handle&lt;fifo&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="handles.nullable_timer_handle">
            <td><code>nullable_timer_handle</code></td>
            <td>
                <code>handle&lt;timer&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### primitive_types {#primitive_types}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="primitive_types.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.i8">
            <td><code>i8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.i16">
            <td><code>i16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.i64">
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.u8">
            <td><code>u8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.u16">
            <td><code>u16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.u32">
            <td><code>u32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.u64">
            <td><code>u64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.f32">
            <td><code>f32</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="primitive_types.f64">
            <td><code>f64</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### strings {#strings}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=294)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="strings.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="strings.nullable_s">
            <td><code>nullable_s</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="strings.size_0_s">
            <td><code>size_0_s</code></td>
            <td>
                <code>string[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="strings.size_1_s">
            <td><code>size_1_s</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="strings.nullable_size_0_s">
            <td><code>nullable_size_0_s</code></td>
            <td>
                <code>string[2]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="strings.nullable_size_1_s">
            <td><code>nullable_size_1_s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### structs {#structs}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=415)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="structs.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#this_is_a_struct'>this_is_a_struct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="structs.nullable_s">
            <td><code>nullable_s</code></td>
            <td>
                <code><a class='link' href='#this_is_a_struct'>this_is_a_struct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="structs.es">
            <td><code>es</code></td>
            <td>
                <code><a class='link' href='#this_is_an_empty_struct'>this_is_an_empty_struct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### this_is_a_struct {#this_is_a_struct}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="this_is_a_struct.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### this_is_an_empty_struct {#this_is_an_empty_struct}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### unions {#unions}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=421)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="unions.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#this_is_a_union'>this_is_a_union</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="unions.nullable_u">
            <td><code>nullable_u</code></td>
            <td>
                <code><a class='link' href='#this_is_a_union'>this_is_a_union</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### vectors {#vectors}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=135)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="vectors.b_0">
            <td><code>b_0</code></td>
            <td>
                <code>vector&lt;bool&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_0">
            <td><code>i8_0</code></td>
            <td>
                <code>vector&lt;int8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_0">
            <td><code>i16_0</code></td>
            <td>
                <code>vector&lt;int16&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_0">
            <td><code>i32_0</code></td>
            <td>
                <code>vector&lt;int32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_0">
            <td><code>i64_0</code></td>
            <td>
                <code>vector&lt;int64&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_0">
            <td><code>u8_0</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_0">
            <td><code>u16_0</code></td>
            <td>
                <code>vector&lt;uint16&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_0">
            <td><code>u32_0</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_0">
            <td><code>u64_0</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_0">
            <td><code>f32_0</code></td>
            <td>
                <code>vector&lt;float32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_0">
            <td><code>f64_0</code></td>
            <td>
                <code>vector&lt;float64&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_0">
            <td><code>handle_0</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_1">
            <td><code>b_1</code></td>
            <td>
                <code>vector&lt;vector&lt;bool&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_1">
            <td><code>i8_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int8&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_1">
            <td><code>i16_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int16&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_1">
            <td><code>i32_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int32&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_1">
            <td><code>i64_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int64&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_1">
            <td><code>u8_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_1">
            <td><code>u16_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint16&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_1">
            <td><code>u32_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint32&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_1">
            <td><code>u64_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint64&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_1">
            <td><code>f32_1</code></td>
            <td>
                <code>vector&lt;vector&lt;float32&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_1">
            <td><code>f64_1</code></td>
            <td>
                <code>vector&lt;vector&lt;float64&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_1">
            <td><code>handle_1</code></td>
            <td>
                <code>vector&lt;vector&lt;handle&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_sized_0">
            <td><code>b_sized_0</code></td>
            <td>
                <code>vector&lt;bool&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_sized_0">
            <td><code>i8_sized_0</code></td>
            <td>
                <code>vector&lt;int8&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_sized_0">
            <td><code>i16_sized_0</code></td>
            <td>
                <code>vector&lt;int16&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_sized_0">
            <td><code>i32_sized_0</code></td>
            <td>
                <code>vector&lt;int32&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_sized_0">
            <td><code>i64_sized_0</code></td>
            <td>
                <code>vector&lt;int64&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_sized_0">
            <td><code>u8_sized_0</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_sized_0">
            <td><code>u16_sized_0</code></td>
            <td>
                <code>vector&lt;uint16&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_sized_0">
            <td><code>u32_sized_0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_sized_0">
            <td><code>u64_sized_0</code></td>
            <td>
                <code>vector&lt;uint64&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_sized_0">
            <td><code>f32_sized_0</code></td>
            <td>
                <code>vector&lt;float32&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_sized_0">
            <td><code>f64_sized_0</code></td>
            <td>
                <code>vector&lt;float64&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_sized_0">
            <td><code>handle_sized_0</code></td>
            <td>
                <code>vector&lt;handle&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_sized_1">
            <td><code>b_sized_1</code></td>
            <td>
                <code>vector&lt;bool&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_sized_1">
            <td><code>i8_sized_1</code></td>
            <td>
                <code>vector&lt;int8&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_sized_1">
            <td><code>i16_sized_1</code></td>
            <td>
                <code>vector&lt;int16&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_sized_1">
            <td><code>i32_sized_1</code></td>
            <td>
                <code>vector&lt;int32&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_sized_1">
            <td><code>i64_sized_1</code></td>
            <td>
                <code>vector&lt;int64&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_sized_1">
            <td><code>u8_sized_1</code></td>
            <td>
                <code>vector&lt;uint8&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_sized_1">
            <td><code>u16_sized_1</code></td>
            <td>
                <code>vector&lt;uint16&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_sized_1">
            <td><code>u32_sized_1</code></td>
            <td>
                <code>vector&lt;uint32&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_sized_1">
            <td><code>u64_sized_1</code></td>
            <td>
                <code>vector&lt;uint64&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_sized_1">
            <td><code>f32_sized_1</code></td>
            <td>
                <code>vector&lt;float32&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_sized_1">
            <td><code>f64_sized_1</code></td>
            <td>
                <code>vector&lt;float64&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_sized_1">
            <td><code>handle_sized_1</code></td>
            <td>
                <code>vector&lt;handle&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_sized_2">
            <td><code>b_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;bool&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_sized_2">
            <td><code>i8_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int8&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_sized_2">
            <td><code>i16_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int16&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_sized_2">
            <td><code>i32_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int32&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_sized_2">
            <td><code>i64_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int64&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_sized_2">
            <td><code>u8_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_sized_2">
            <td><code>u16_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint16&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_sized_2">
            <td><code>u32_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint32&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_sized_2">
            <td><code>u64_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint64&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_sized_2">
            <td><code>f32_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;float32&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_sized_2">
            <td><code>f64_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;float64&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_sized_2">
            <td><code>handle_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;handle&gt;&gt;[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_nullable_0">
            <td><code>b_nullable_0</code></td>
            <td>
                <code>vector&lt;bool&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_nullable_0">
            <td><code>i8_nullable_0</code></td>
            <td>
                <code>vector&lt;int8&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_nullable_0">
            <td><code>i16_nullable_0</code></td>
            <td>
                <code>vector&lt;int16&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_nullable_0">
            <td><code>i32_nullable_0</code></td>
            <td>
                <code>vector&lt;int32&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_nullable_0">
            <td><code>i64_nullable_0</code></td>
            <td>
                <code>vector&lt;int64&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_nullable_0">
            <td><code>u8_nullable_0</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_nullable_0">
            <td><code>u16_nullable_0</code></td>
            <td>
                <code>vector&lt;uint16&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_nullable_0">
            <td><code>u32_nullable_0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_nullable_0">
            <td><code>u64_nullable_0</code></td>
            <td>
                <code>vector&lt;uint64&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_nullable_0">
            <td><code>f32_nullable_0</code></td>
            <td>
                <code>vector&lt;float32&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_nullable_0">
            <td><code>f64_nullable_0</code></td>
            <td>
                <code>vector&lt;float64&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_nullable_0">
            <td><code>handle_nullable_0</code></td>
            <td>
                <code>vector&lt;handle&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_nullable_1">
            <td><code>b_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;bool&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_nullable_1">
            <td><code>i8_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int8&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_nullable_1">
            <td><code>i16_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int16&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_nullable_1">
            <td><code>i32_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int32&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_nullable_1">
            <td><code>i64_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;int64&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_nullable_1">
            <td><code>u8_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_nullable_1">
            <td><code>u16_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint16&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_nullable_1">
            <td><code>u32_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint32&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_nullable_1">
            <td><code>u64_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;uint64&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_nullable_1">
            <td><code>f32_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;float32&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_nullable_1">
            <td><code>f64_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;float64&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_nullable_1">
            <td><code>handle_nullable_1</code></td>
            <td>
                <code>vector&lt;vector&lt;handle&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_nullable_sized_0">
            <td><code>b_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;bool&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_nullable_sized_0">
            <td><code>i8_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;int8&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_nullable_sized_0">
            <td><code>i16_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;int16&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_nullable_sized_0">
            <td><code>i32_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;int32&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_nullable_sized_0">
            <td><code>i64_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;int64&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_nullable_sized_0">
            <td><code>u8_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_nullable_sized_0">
            <td><code>u16_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;uint16&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_nullable_sized_0">
            <td><code>u32_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;uint32&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_nullable_sized_0">
            <td><code>u64_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;uint64&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_nullable_sized_0">
            <td><code>f32_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;float32&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_nullable_sized_0">
            <td><code>f64_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;float64&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_nullable_sized_0">
            <td><code>handle_nullable_sized_0</code></td>
            <td>
                <code>vector&lt;handle&gt;[1]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_nullable_sized_1">
            <td><code>b_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;bool&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_nullable_sized_1">
            <td><code>i8_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;int8&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_nullable_sized_1">
            <td><code>i16_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;int16&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_nullable_sized_1">
            <td><code>i32_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;int32&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_nullable_sized_1">
            <td><code>i64_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;int64&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_nullable_sized_1">
            <td><code>u8_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;uint8&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_nullable_sized_1">
            <td><code>u16_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;uint16&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_nullable_sized_1">
            <td><code>u32_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;uint32&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_nullable_sized_1">
            <td><code>u64_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;uint64&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_nullable_sized_1">
            <td><code>f32_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;float32&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_nullable_sized_1">
            <td><code>f64_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;float64&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_nullable_sized_1">
            <td><code>handle_nullable_sized_1</code></td>
            <td>
                <code>vector&lt;handle&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.b_nullable_sized_2">
            <td><code>b_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;bool&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i8_nullable_sized_2">
            <td><code>i8_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int8&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i16_nullable_sized_2">
            <td><code>i16_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int16&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i32_nullable_sized_2">
            <td><code>i32_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int32&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.i64_nullable_sized_2">
            <td><code>i64_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;int64&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u8_nullable_sized_2">
            <td><code>u8_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u16_nullable_sized_2">
            <td><code>u16_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint16&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u32_nullable_sized_2">
            <td><code>u32_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint32&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.u64_nullable_sized_2">
            <td><code>u64_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;uint64&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f32_nullable_sized_2">
            <td><code>f32_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;float32&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.f64_nullable_sized_2">
            <td><code>f64_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;float64&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="vectors.handle_nullable_sized_2">
            <td><code>handle_nullable_sized_2</code></td>
            <td>
                <code>vector&lt;vector&lt;handle&gt;&gt;[3]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### RespondWith {#RespondWith}
Type: <code>uint32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=566)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RespondWith.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="RespondWith.ERR">
            <td><code>ERR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### default_enum {#default_enum}
Type: <code>uint32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=303)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="default_enum.kZero">
            <td><code>kZero</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="default_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### i16_enum {#i16_enum}
Type: <code>int16</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=313)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="i16_enum.kNegativeOne">
            <td><code>kNegativeOne</code></td>
            <td><code>-1</code></td>
            <td></td>
        </tr><tr id="i16_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="i16_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### i32_enum {#i32_enum}
Type: <code>int32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=319)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="i32_enum.kNegativeOne">
            <td><code>kNegativeOne</code></td>
            <td><code>-1</code></td>
            <td></td>
        </tr><tr id="i32_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="i32_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="i32_enum.kThree">
            <td><code>kThree</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### i64_enum {#i64_enum}
Type: <code>int64</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=326)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="i64_enum.kNegativeOne">
            <td><code>kNegativeOne</code></td>
            <td><code>-1</code></td>
            <td></td>
        </tr><tr id="i64_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="i64_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="i64_enum.kThree">
            <td><code>kThree</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="i64_enum.kFour">
            <td><code>kFour</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### i8_enum {#i8_enum}
Type: <code>int8</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=308)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="i8_enum.kNegativeOne">
            <td><code>kNegativeOne</code></td>
            <td><code>-1</code></td>
            <td></td>
        </tr><tr id="i8_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### obj_type {#obj_type}
Type: <code>uint32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="obj_type.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="obj_type.PROCESS">
            <td><code>PROCESS</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="obj_type.THREAD">
            <td><code>THREAD</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="obj_type.VMO">
            <td><code>VMO</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="obj_type.CHANNEL">
            <td><code>CHANNEL</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="obj_type.EVENT">
            <td><code>EVENT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="obj_type.PORT">
            <td><code>PORT</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="obj_type.INTERRUPT">
            <td><code>INTERRUPT</code></td>
            <td><code>9</code></td>
            <td></td>
        </tr><tr id="obj_type.LOG">
            <td><code>LOG</code></td>
            <td><code>12</code></td>
            <td></td>
        </tr><tr id="obj_type.SOCKET">
            <td><code>SOCKET</code></td>
            <td><code>14</code></td>
            <td></td>
        </tr><tr id="obj_type.EVENTPAIR">
            <td><code>EVENTPAIR</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="obj_type.JOB">
            <td><code>JOB</code></td>
            <td><code>17</code></td>
            <td></td>
        </tr><tr id="obj_type.VMAR">
            <td><code>VMAR</code></td>
            <td><code>18</code></td>
            <td></td>
        </tr><tr id="obj_type.FIFO">
            <td><code>FIFO</code></td>
            <td><code>19</code></td>
            <td></td>
        </tr><tr id="obj_type.TIMER">
            <td><code>TIMER</code></td>
            <td><code>22</code></td>
            <td></td>
        </tr></table>

### u16_enum {#u16_enum}
Type: <code>uint16</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=342)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u16_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="u16_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="u16_enum.kThree">
            <td><code>kThree</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="u16_enum.kFour">
            <td><code>kFour</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="u16_enum.kFive">
            <td><code>kFive</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="u16_enum.kSix">
            <td><code>kSix</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>

### u32_enum {#u32_enum}
Type: <code>uint32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=351)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u32_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="u32_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="u32_enum.kThree">
            <td><code>kThree</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="u32_enum.kFour">
            <td><code>kFour</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="u32_enum.kFive">
            <td><code>kFive</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="u32_enum.kSix">
            <td><code>kSix</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="u32_enum.kSeven">
            <td><code>kSeven</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr></table>

### u64_enum {#u64_enum}
Type: <code>uint64</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=361)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u64_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="u64_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="u64_enum.kThree">
            <td><code>kThree</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="u64_enum.kFour">
            <td><code>kFour</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="u64_enum.kFive">
            <td><code>kFive</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="u64_enum.kSix">
            <td><code>kSix</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="u64_enum.kSeven">
            <td><code>kSeven</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr><tr id="u64_enum.kEight">
            <td><code>kEight</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr></table>

### u8_enum {#u8_enum}
Type: <code>uint8</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=334)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u8_enum.kOne">
            <td><code>kOne</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="u8_enum.kTwo">
            <td><code>kTwo</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="u8_enum.kThree">
            <td><code>kThree</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="u8_enum.kFour">
            <td><code>kFour</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="u8_enum.kFive">
            <td><code>kFive</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### AllTypesTable {#AllTypesTable}


*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=517)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AllTypesTable.bool_member">
            <td>1</td>
            <td><code>bool_member</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.int8_member">
            <td>2</td>
            <td><code>int8_member</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.int16_member">
            <td>3</td>
            <td><code>int16_member</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.int32_member">
            <td>4</td>
            <td><code>int32_member</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.int64_member">
            <td>5</td>
            <td><code>int64_member</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.uint8_member">
            <td>6</td>
            <td><code>uint8_member</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.uint16_member">
            <td>7</td>
            <td><code>uint16_member</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.uint32_member">
            <td>8</td>
            <td><code>uint32_member</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.uint64_member">
            <td>9</td>
            <td><code>uint64_member</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.float32_member">
            <td>10</td>
            <td><code>float32_member</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.float64_member">
            <td>11</td>
            <td><code>float64_member</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.enum_member">
            <td>12</td>
            <td><code>enum_member</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.bits_member">
            <td>13</td>
            <td><code>bits_member</code></td>
            <td>
                <code><a class='link' href='#default_bits'>default_bits</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.handle_member">
            <td>14</td>
            <td><code>handle_member</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.string_member">
            <td>15</td>
            <td><code>string_member</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.struct_member">
            <td>16</td>
            <td><code>struct_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_struct'>this_is_a_struct</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.union_member">
            <td>17</td>
            <td><code>union_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_union'>this_is_a_union</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.array_member">
            <td>18</td>
            <td><code>array_member</code></td>
            <td>
                <code>uint32[3]</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.vector_member">
            <td>19</td>
            <td><code>vector_member</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.table_member">
            <td>20</td>
            <td><code>table_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_table'>this_is_a_table</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesTable.xunion_member">
            <td>21</td>
            <td><code>xunion_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_xunion'>this_is_a_xunion</a></code>
            </td>
            <td></td>
        </tr></table>

### this_is_a_table {#this_is_a_table}


*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=46)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="this_is_a_table.s">
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### AllTypesXunion {#AllTypesXunion}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=542)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AllTypesXunion.bool_member">
            <td><code>bool_member</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.int8_member">
            <td><code>int8_member</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.int16_member">
            <td><code>int16_member</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.int32_member">
            <td><code>int32_member</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.int64_member">
            <td><code>int64_member</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.uint8_member">
            <td><code>uint8_member</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.uint16_member">
            <td><code>uint16_member</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.uint32_member">
            <td><code>uint32_member</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.uint64_member">
            <td><code>uint64_member</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.float32_member">
            <td><code>float32_member</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.float64_member">
            <td><code>float64_member</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.enum_member">
            <td><code>enum_member</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.bits_member">
            <td><code>bits_member</code></td>
            <td>
                <code><a class='link' href='#default_bits'>default_bits</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.handle_member">
            <td><code>handle_member</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.string_member">
            <td><code>string_member</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.struct_member">
            <td><code>struct_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_struct'>this_is_a_struct</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.union_member">
            <td><code>union_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_union'>this_is_a_union</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.array_member">
            <td><code>array_member</code></td>
            <td>
                <code>uint32[3]</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.vector_member">
            <td><code>vector_member</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.table_member">
            <td><code>table_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_table'>this_is_a_table</a></code>
            </td>
            <td></td>
        </tr><tr id="AllTypesXunion.xunion_member">
            <td><code>xunion_member</code></td>
            <td>
                <code><a class='link' href='#this_is_a_xunion'>this_is_a_xunion</a></code>
            </td>
            <td></td>
        </tr></table>

### Echo_EchoArraysWithError_Result {#Echo_EchoArraysWithError_Result}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=591)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Echo_EchoArraysWithError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoArraysWithError_Response'>Echo_EchoArraysWithError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Echo_EchoArraysWithError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr></table>

### Echo_EchoStructWithError_Result {#Echo_EchoStructWithError_Result}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=582)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Echo_EchoStructWithError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoStructWithError_Response'>Echo_EchoStructWithError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Echo_EchoStructWithError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr></table>

### Echo_EchoTableWithError_Result {#Echo_EchoTableWithError_Result}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=601)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Echo_EchoTableWithError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoTableWithError_Response'>Echo_EchoTableWithError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Echo_EchoTableWithError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr></table>

### Echo_EchoVectorsWithError_Result {#Echo_EchoVectorsWithError_Result}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=596)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Echo_EchoVectorsWithError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoVectorsWithError_Response'>Echo_EchoVectorsWithError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Echo_EchoVectorsWithError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr></table>

### Echo_EchoXunionsWithError_Result {#Echo_EchoXunionsWithError_Result}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=606)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Echo_EchoXunionsWithError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo_EchoXunionsWithError_Response'>Echo_EchoXunionsWithError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Echo_EchoXunionsWithError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#default_enum'>default_enum</a></code>
            </td>
            <td></td>
        </tr></table>

### this_is_a_union {#this_is_a_union}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="this_is_a_union.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="this_is_a_union.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### this_is_a_xunion {#this_is_a_xunion}
*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=50)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="this_is_a_xunion.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="this_is_a_xunion.b">
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### default_bits {#default_bits}
Type: <code>uint32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=372)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="default_bits.kOne">
            <td>kOne</td>
            <td>1</td>
            <td></td>
        </tr><tr id="default_bits.kTwo">
            <td>kTwo</td>
            <td>2</td>
            <td></td>
        </tr></table>

### u16_bits {#u16_bits}
Type: <code>uint16</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=385)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u16_bits.kOne">
            <td>kOne</td>
            <td>1</td>
            <td></td>
        </tr><tr id="u16_bits.kTwo">
            <td>kTwo</td>
            <td>2</td>
            <td></td>
        </tr><tr id="u16_bits.kThree">
            <td>kThree</td>
            <td>4</td>
            <td></td>
        </tr><tr id="u16_bits.kFour">
            <td>kFour</td>
            <td>8</td>
            <td></td>
        </tr><tr id="u16_bits.kFive">
            <td>kFive</td>
            <td>16</td>
            <td></td>
        </tr><tr id="u16_bits.kSix">
            <td>kSix</td>
            <td>32</td>
            <td></td>
        </tr></table>

### u32_bits {#u32_bits}
Type: <code>uint32</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=394)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u32_bits.kOne">
            <td>kOne</td>
            <td>1</td>
            <td></td>
        </tr><tr id="u32_bits.kTwo">
            <td>kTwo</td>
            <td>2</td>
            <td></td>
        </tr><tr id="u32_bits.kThree">
            <td>kThree</td>
            <td>4</td>
            <td></td>
        </tr><tr id="u32_bits.kFour">
            <td>kFour</td>
            <td>8</td>
            <td></td>
        </tr><tr id="u32_bits.kFive">
            <td>kFive</td>
            <td>16</td>
            <td></td>
        </tr><tr id="u32_bits.kSix">
            <td>kSix</td>
            <td>32</td>
            <td></td>
        </tr><tr id="u32_bits.kSeven">
            <td>kSeven</td>
            <td>64</td>
            <td></td>
        </tr></table>

### u64_bits {#u64_bits}
Type: <code>uint64</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=404)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u64_bits.kOne">
            <td>kOne</td>
            <td>1</td>
            <td></td>
        </tr><tr id="u64_bits.kTwo">
            <td>kTwo</td>
            <td>2</td>
            <td></td>
        </tr><tr id="u64_bits.kThree">
            <td>kThree</td>
            <td>4</td>
            <td></td>
        </tr><tr id="u64_bits.kFour">
            <td>kFour</td>
            <td>8</td>
            <td></td>
        </tr><tr id="u64_bits.kFive">
            <td>kFive</td>
            <td>16</td>
            <td></td>
        </tr><tr id="u64_bits.kSix">
            <td>kSix</td>
            <td>32</td>
            <td></td>
        </tr><tr id="u64_bits.kSeven">
            <td>kSeven</td>
            <td>64</td>
            <td></td>
        </tr><tr id="u64_bits.kEight">
            <td>kEight</td>
            <td>128</td>
            <td></td>
        </tr></table>

### u8_bits {#u8_bits}
Type: <code>uint8</code>

*Defined in [fidl.test.compatibility/compatibility_service.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=377)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="u8_bits.kOne">
            <td>kOne</td>
            <td>1</td>
            <td></td>
        </tr><tr id="u8_bits.kTwo">
            <td>kTwo</td>
            <td>2</td>
            <td></td>
        </tr><tr id="u8_bits.kThree">
            <td>kThree</td>
            <td>4</td>
            <td></td>
        </tr><tr id="u8_bits.kFour">
            <td>kFour</td>
            <td>8</td>
            <td></td>
        </tr><tr id="u8_bits.kFive">
            <td>kFive</td>
            <td>16</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="arrays_size">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=87">arrays_size</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="strings_size">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=292">strings_size</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="vectors_size">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/compatibility/compatibility_service.test.fidl;l=133">vectors_size</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



