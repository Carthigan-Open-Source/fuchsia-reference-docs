<link rel="stylesheet" href="../style.css" />

[TOC]

# llcpptest.protocol.test



## **PROTOCOLS**

## Empty {#Empty}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=83)*



## EnumMethods {#EnumMethods}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=74)*



### GetEnum {#EnumMethods.GetEnum}



#### Request {#EnumMethods.GetEnum_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#EnumMethods.GetEnum_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#MyError'>MyError</a></code>
            </td>
        </tr></table>

### SendEnum {#EnumMethods.SendEnum}



#### Request {#EnumMethods.SendEnum_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#MyError'>MyError</a></code>
            </td>
        </tr></table>



## ErrorMethods {#ErrorMethods}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=33)*

<p>Protocol for testing methods with error types.
In the implementation, each method is hardcoded to return either the
success or the error case. This should follow the naming of the method,
e.g. ReturnPrimitiveError will always return the error case.</p>


### ManyArgsCustomError {#ErrorMethods.ManyArgsCustomError}



#### Request {#ErrorMethods.ManyArgsCustomError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>should_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#ErrorMethods.ManyArgsCustomError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_ManyArgsCustomError_Result'>ErrorMethods_ManyArgsCustomError_Result</a></code>
            </td>
        </tr></table>

### NoArgsPrimitiveError {#ErrorMethods.NoArgsPrimitiveError}



#### Request {#ErrorMethods.NoArgsPrimitiveError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>should_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#ErrorMethods.NoArgsPrimitiveError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_NoArgsPrimitiveError_Result'>ErrorMethods_NoArgsPrimitiveError_Result</a></code>
            </td>
        </tr></table>

## Frobinator {#Frobinator}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=46)*



### Frob {#Frobinator.Frob}



#### Request {#Frobinator.Frob_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### Grob {#Frobinator.Grob}



#### Request {#Frobinator.Grob_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Frobinator.Grob_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### Hrob {#Frobinator.Hrob}





#### Response {#Frobinator.Hrob_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## HandleProvider {#HandleProvider}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=60)*



### GetHandle {#HandleProvider.GetHandle}



#### Request {#HandleProvider.GetHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>

### GetHandleUnion {#HandleProvider.GetHandleUnion}



#### Request {#HandleProvider.GetHandleUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetHandleUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionStruct'>HandleUnionStruct</a></code>
            </td>
        </tr></table>

### GetHandleVector {#HandleProvider.GetHandleVector}



#### Request {#HandleProvider.GetHandleVector_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleVector_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### ErrorMethods_ManyArgsCustomError_Response  {#ErrorMethods_ManyArgsCustomError_Response data-text="ErrorMethods_ManyArgsCustomError_Response"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=39)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorMethods_ManyArgsCustomError_Response.a">
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorMethods_ManyArgsCustomError_Response.b">
            <td><code>b</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorMethods_ManyArgsCustomError_Response.c">
            <td><code>c</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ErrorMethods_NoArgsPrimitiveError_Response  {#ErrorMethods_NoArgsPrimitiveError_Response data-text="ErrorMethods_NoArgsPrimitiveError_Response"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### HandleStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleStruct data-text="HandleStruct"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleUnionStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleUnionStruct data-text="HandleUnionStruct"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### VectorStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VectorStruct data-text="VectorStruct"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=17)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorStruct.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### MyError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MyError}
Type: <code>int32</code>

*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyError.BAD_ERROR">
            <td><code>BAD_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="MyError.REALLY_BAD_ERROR">
            <td><code>REALLY_BAD_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### ErrorMethods_ManyArgsCustomError_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ErrorMethods_ManyArgsCustomError_Result data-text="ErrorMethods_ManyArgsCustomError_Result"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ErrorMethods_ManyArgsCustomError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_ManyArgsCustomError_Response'>ErrorMethods_ManyArgsCustomError_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ErrorMethods_ManyArgsCustomError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#MyError'>MyError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ErrorMethods_NoArgsPrimitiveError_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ErrorMethods_NoArgsPrimitiveError_Result data-text="ErrorMethods_NoArgsPrimitiveError_Result"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ErrorMethods_NoArgsPrimitiveError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_NoArgsPrimitiveError_Response'>ErrorMethods_NoArgsPrimitiveError_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ErrorMethods_NoArgsPrimitiveError_Result.err">
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### HandleUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleUnion data-text="HandleUnion"}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="HandleUnion.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
        </tr></table>







