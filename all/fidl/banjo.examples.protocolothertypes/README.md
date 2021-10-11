<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.protocolothertypes



## **PROTOCOLS**

## Interface {#Interface}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=163)*



### Async {#Interface.Async}



#### Request {#Interface.Async_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>


#### Response {#Interface.Async_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>

### AsyncRefernce {#Interface.AsyncRefernce}



#### Request {#Interface.AsyncRefernce_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>


#### Response {#Interface.AsyncRefernce_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>

### Reference {#Interface.Reference}



#### Request {#Interface.Reference_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>


#### Response {#Interface.Reference_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>

### Value {#Interface.Value}



#### Request {#Interface.Value_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>


#### Response {#Interface.Value_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>

## OtherTypes {#OtherTypes}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=22)*



### Enum {#OtherTypes.Enum}



#### Request {#OtherTypes.Enum_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>


#### Response {#OtherTypes.Enum_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>

### String {#OtherTypes.String}



#### Request {#OtherTypes.String_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#OtherTypes.String_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### StringSized {#OtherTypes.StringSized}



#### Request {#OtherTypes.StringSized_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>


#### Response {#OtherTypes.StringSized_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypes.StringSized2}



#### Request {#OtherTypes.StringSized2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#OtherTypes.StringSized2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### Struct {#OtherTypes.Struct}



#### Request {#OtherTypes.Struct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>


#### Response {#OtherTypes.Struct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>

### Union {#OtherTypes.Union}



#### Request {#OtherTypes.Union_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>


#### Response {#OtherTypes.Union_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>

## OtherTypesAsync {#OtherTypesAsync}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=57)*



### Enum {#OtherTypesAsync.Enum}



#### Request {#OtherTypesAsync.Enum_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsync.Enum_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>

### String {#OtherTypesAsync.String}



#### Request {#OtherTypesAsync.String_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsync.String_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### StringSized {#OtherTypesAsync.StringSized}



#### Request {#OtherTypesAsync.StringSized_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsync.StringSized_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypesAsync.StringSized2}



#### Request {#OtherTypesAsync.StringSized2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsync.StringSized2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### Struct {#OtherTypesAsync.Struct}



#### Request {#OtherTypesAsync.Struct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsync.Struct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>

### Union {#OtherTypesAsync.Union}



#### Request {#OtherTypesAsync.Union_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsync.Union_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>

## OtherTypesAsyncReference {#OtherTypesAsyncReference}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=128)*



### String {#OtherTypesAsyncReference.String}



#### Request {#OtherTypesAsyncReference.String_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsyncReference.String_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### StringSized {#OtherTypesAsyncReference.StringSized}



#### Request {#OtherTypesAsyncReference.StringSized_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsyncReference.StringSized_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypesAsyncReference.StringSized2}



#### Request {#OtherTypesAsyncReference.StringSized2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsyncReference.StringSized2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### Struct {#OtherTypesAsyncReference.Struct}



#### Request {#OtherTypesAsyncReference.Struct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsyncReference.Struct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>

### Union {#OtherTypesAsyncReference.Union}



#### Request {#OtherTypesAsyncReference.Union_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesAsyncReference.Union_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>

## OtherTypesReference {#OtherTypesReference}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=98)*



### String {#OtherTypesReference.String}



#### Request {#OtherTypesReference.String_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesReference.String_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### StringSized {#OtherTypesReference.StringSized}



#### Request {#OtherTypesReference.StringSized_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesReference.StringSized_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypesReference.StringSized2}



#### Request {#OtherTypesReference.StringSized2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesReference.StringSized2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### Struct {#OtherTypesReference.Struct}



#### Request {#OtherTypesReference.Struct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesReference.Struct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>

### Union {#OtherTypesReference.Union}



#### Request {#OtherTypesReference.Union_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>


#### Response {#OtherTypesReference.Union_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**

### ThisIsAStruct  {#ThisIsAStruct data-text="ThisIsAStruct"}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=6)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ThisIsAStruct.s">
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

### ThisIsAnEnum [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ThisIsAnEnum}
Type: <code>uint32</code>

*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ThisIsAnEnum.x">
            <td><code>x</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### ThisIsAUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ThisIsAUnion data-text="ThisIsAUnion"}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=10)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ThisIsAUnion.s">
            <td>1</td>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="strings_size">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=18">strings_size</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



