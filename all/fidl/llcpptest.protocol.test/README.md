[TOC]

# llcpptest.protocol.test


## **PROTOCOLS**

## Empty {#Empty}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=56)*


## EnumMethods {#EnumMethods}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=51)*


### GetEnum {#llcpptest.protocol.test/EnumMethods.GetEnum}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#MyError'>MyError</a></code>
            </td>
        </tr></table>

### SendEnum {#llcpptest.protocol.test/EnumMethods.SendEnum}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>e</code></td>
            <td>
                <code><a class='link' href='#MyError'>MyError</a></code>
            </td>
        </tr></table>



## ErrorMethods {#ErrorMethods}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=34)*

<p>Protocol for testing methods with error types.
In the implementation, each method is hardcoded to return either the
success or the error case. This should follow the naming of the method,
e.g. ReturnPrimitiveError will always return the error case.</p>

### ManyArgsCustomError {#llcpptest.protocol.test/ErrorMethods.ManyArgsCustomError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>should_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_ManyArgsCustomError_Result'>ErrorMethods_ManyArgsCustomError_Result</a></code>
            </td>
        </tr></table>

### NoArgsPrimitiveError {#llcpptest.protocol.test/ErrorMethods.NoArgsPrimitiveError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>should_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_NoArgsPrimitiveError_Result'>ErrorMethods_NoArgsPrimitiveError_Result</a></code>
            </td>
        </tr></table>

## Frobinator {#Frobinator}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=39)*


### Frob {#llcpptest.protocol.test/Frobinator.Frob}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### Grob {#llcpptest.protocol.test/Frobinator.Grob}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code>string</code>
            </td>
        </tr></table>

### Hrob {#llcpptest.protocol.test/Frobinator.Hrob}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## HandleProvider {#HandleProvider}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=45)*


### GetHandle {#llcpptest.protocol.test/HandleProvider.GetHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>

### GetHandleUnion {#llcpptest.protocol.test/HandleProvider.GetHandleUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionStruct'>HandleUnionStruct</a></code>
            </td>
        </tr></table>

### GetHandleVector {#llcpptest.protocol.test/HandleProvider.GetHandleVector}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### ErrorMethods_ManyArgsCustomError_Response {#ErrorMethods_ManyArgsCustomError_Response}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorMethods_ManyArgsCustomError_Response.a">
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ErrorMethods_ManyArgsCustomError_Response.b">
            <td><code>b</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ErrorMethods_ManyArgsCustomError_Response.c">
            <td><code>c</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ErrorMethods_NoArgsPrimitiveError_Response {#ErrorMethods_NoArgsPrimitiveError_Response}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### HandleStruct {#HandleStruct}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleUnionStruct {#HandleUnionStruct}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VectorStruct {#VectorStruct}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorStruct.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### MyError {#MyError}
Type: <code>int32</code>

*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyError.BAD_ERROR">
            <td><code>BAD_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MyError.REALLY_BAD_ERROR">
            <td><code>REALLY_BAD_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### ErrorMethods_ManyArgsCustomError_Result {#ErrorMethods_ManyArgsCustomError_Result}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ErrorMethods_ManyArgsCustomError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_ManyArgsCustomError_Response'>ErrorMethods_ManyArgsCustomError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ErrorMethods_ManyArgsCustomError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#MyError'>MyError</a></code>
            </td>
            <td></td>
        </tr></table>

### ErrorMethods_NoArgsPrimitiveError_Result {#ErrorMethods_NoArgsPrimitiveError_Result}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=35)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ErrorMethods_NoArgsPrimitiveError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorMethods_NoArgsPrimitiveError_Response'>ErrorMethods_NoArgsPrimitiveError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ErrorMethods_NoArgsPrimitiveError_Result.err">
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### HandleUnion {#HandleUnion}
*Defined in [llcpptest.protocol.test/protocol.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/protocol.test.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="HandleUnion.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr></table>







