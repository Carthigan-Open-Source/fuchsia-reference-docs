[TOC]

# banjo.examples.protocolothertypes


## **PROTOCOLS**

## Interface {#Interface}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=71)*


### Async {#Interface.Async}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>

### AsyncRefernce {#Interface.AsyncRefernce}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>

### Reference {#Interface.Reference}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a>?</code>
            </td>
        </tr></table>

### Value {#Interface.Value}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#OtherTypes'>OtherTypes</a></code>
            </td>
        </tr></table>


#### Response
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


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>

### String {#OtherTypes.String}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### StringSized {#OtherTypes.StringSized}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypes.StringSized2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### Struct {#OtherTypes.Struct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>

### Union {#OtherTypes.Union}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>

## OtherTypesAsync {#OtherTypesAsync}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=32)*


### Enum {#OtherTypesAsync.Enum}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#ThisIsAnEnum'>ThisIsAnEnum</a></code>
            </td>
        </tr></table>

### String {#OtherTypesAsync.String}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### StringSized {#OtherTypesAsync.StringSized}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypesAsync.StringSized2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### Struct {#OtherTypesAsync.Struct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a></code>
            </td>
        </tr></table>

### Union {#OtherTypesAsync.Union}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a></code>
            </td>
        </tr></table>

## OtherTypesAsyncReference {#OtherTypesAsyncReference}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=57)*


### String {#OtherTypesAsyncReference.String}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### StringSized {#OtherTypesAsyncReference.StringSized}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypesAsyncReference.StringSized2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### Struct {#OtherTypesAsyncReference.Struct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>

### Union {#OtherTypesAsyncReference.Union}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>

## OtherTypesReference {#OtherTypesReference}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=48)*


### String {#OtherTypesReference.String}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### StringSized {#OtherTypesReference.StringSized}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[4]?</code>
            </td>
        </tr></table>

### StringSized2 {#OtherTypesReference.StringSized2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### Struct {#OtherTypesReference.Struct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#ThisIsAStruct'>ThisIsAStruct</a>?</code>
            </td>
        </tr></table>

### Union {#OtherTypesReference.Union}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#ThisIsAUnion'>ThisIsAUnion</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**

### ThisIsAStruct {#ThisIsAStruct}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ThisIsAStruct.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ThisIsAnEnum {#ThisIsAnEnum}
Type: <code>uint32</code>

*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ThisIsAnEnum.x">
            <td><code>x</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### ThisIsAUnion {#ThisIsAUnion}
*Defined in [banjo.examples.protocolothertypes/protocolothertypes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=11)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ThisIsAUnion.s">
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="strings_size">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/protocolothertypes.test.fidl;l=19">strings_size</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



