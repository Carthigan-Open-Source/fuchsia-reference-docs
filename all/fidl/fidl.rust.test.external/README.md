[TOC]

# fidl.rust.test.external


## **PROTOCOLS**

## EchoHandleProtocol {#EchoHandleProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=15)*


### EchoHandleRequestReducedRights {#EchoHandleProtocol.EchoHandleRequestReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleRequestResponseReducedRights {#EchoHandleProtocol.EchoHandleRequestResponseReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleRequestSameRights {#EchoHandleProtocol.EchoHandleRequestSameRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleResponseReducedRights {#EchoHandleProtocol.EchoHandleResponseReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EchoHandleResponseSameRights {#EchoHandleProtocol.EchoHandleResponseSameRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

## ErrorSyntaxProtocol {#ErrorSyntaxProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=30)*


### TestErrorSyntax {#ErrorSyntaxProtocol.TestErrorSyntax}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxProtocol_TestErrorSyntax_Result'>ErrorSyntaxProtocol_TestErrorSyntax_Result</a></code>
            </td>
        </tr></table>

## PushEventProtocol {#PushEventProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=25)*


### PushEventReducedRights {#PushEventProtocol.PushEventReducedRights}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### PushEventSameRights {#PushEventProtocol.PushEventSameRights}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

## SendHandleProtocol {#SendHandleProtocol}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=10)*


### SendHandleReducedRights {#SendHandleProtocol.SendHandleReducedRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SendHandleSameRights {#SendHandleProtocol.SendHandleSameRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### Coordinate {#Coordinate}
*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Coordinate.x">
            <td><code>x</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Coordinate.y">
            <td><code>y</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ErrorSyntaxProtocol_TestErrorSyntax_Response {#ErrorSyntaxProtocol_TestErrorSyntax_Response}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorSyntaxProtocol_TestErrorSyntax_Response.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FlexibleAnimal {#FlexibleAnimal}
Type: <code>int32</code>

*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleAnimal.DOG">
            <td><code>DOG</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="FlexibleAnimal.CAT">
            <td><code>CAT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="FlexibleAnimal.FROG">
            <td><code>FROG</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### StrictAnimal {#StrictAnimal}
Type: <code>int32</code>

*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=20)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictAnimal.DOG">
            <td><code>DOG</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="StrictAnimal.CAT">
            <td><code>CAT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="StrictAnimal.FROG">
            <td><code>FROG</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### ResourceRecord {#ResourceRecord}


*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=62)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ResourceRecord.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="ResourceRecord.age">
            <td>2</td>
            <td><code>age</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>

### ValueRecord {#ValueRecord}


*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=57)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ValueRecord.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="ValueRecord.age">
            <td>2</td>
            <td><code>age</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### ErrorSyntaxProtocol_TestErrorSyntax_Result {#ErrorSyntaxProtocol_TestErrorSyntax_Result}
*Defined in [fidl.rust.test.external/handle_rights.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/handle_rights.test.fidl;l=31)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ErrorSyntaxProtocol_TestErrorSyntax_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxProtocol_TestErrorSyntax_Response'>ErrorSyntaxProtocol_TestErrorSyntax_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ErrorSyntaxProtocol_TestErrorSyntax_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### FlexibleResourceThing {#FlexibleResourceThing}
*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=52)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleResourceThing.number">
            <td><code>number</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="FlexibleResourceThing.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### FlexibleValueThing {#FlexibleValueThing}
*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleValueThing.number">
            <td><code>number</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="FlexibleValueThing.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### StrictResourceThing {#StrictResourceThing}
*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=47)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StrictResourceThing.number">
            <td><code>number</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="StrictResourceThing.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### StrictValueThing {#StrictValueThing}
*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=37)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StrictValueThing.number">
            <td><code>number</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="StrictValueThing.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### FlexibleButtons {#FlexibleButtons}
Type: <code>uint32</code>

*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleButtons.PLAY">
            <td>PLAY</td>
            <td>1</td>
            <td></td>
        </tr><tr id="FlexibleButtons.PAUSE">
            <td>PAUSE</td>
            <td>2</td>
            <td></td>
        </tr><tr id="FlexibleButtons.STOP">
            <td>STOP</td>
            <td>4</td>
            <td></td>
        </tr></table>

### StrictButtons {#StrictButtons}
Type: <code>uint32</code>

*Defined in [fidl.rust.test.external/data_types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/rust/external_tests/data_types.test.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StrictButtons.PLAY">
            <td>PLAY</td>
            <td>1</td>
            <td></td>
        </tr><tr id="StrictButtons.PAUSE">
            <td>PAUSE</td>
            <td>2</td>
            <td></td>
        </tr><tr id="StrictButtons.STOP">
            <td>STOP</td>
            <td>4</td>
            <td></td>
        </tr></table>





