<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.frobinator



## **PROTOCOLS**

## EmptyProtocol {#EmptyProtocol}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=8)*



## Frobinator {#Frobinator}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=14)*



### Fail {#Frobinator.Fail}



#### Request {#Frobinator.Fail_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fail</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Frobinator.Fail_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Fail_Result'>Frobinator_Fail_Result</a></code>
            </td>
        </tr></table>

### FailHard {#Frobinator.FailHard}



#### Request {#Frobinator.FailHard_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fail</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Frobinator.FailHard_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Frobinator_FailHard_Result'>Frobinator_FailHard_Result</a></code>
            </td>
        </tr></table>

### FailHardest {#Frobinator.FailHardest}



#### Request {#Frobinator.FailHardest_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fail</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Frobinator.FailHardest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Frobinator_FailHardest_Result'>Frobinator_FailHardest_Result</a></code>
            </td>
        </tr></table>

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

### SendBasicUnion {#Frobinator.SendBasicUnion}



#### Request {#Frobinator.SendBasicUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>union</code></td>
            <td>
                <code><a class='link' href='#BasicUnion'>BasicUnion</a></code>
            </td>
        </tr></table>



### SendEventHandle {#Frobinator.SendEventHandle}



#### Request {#Frobinator.SendEventHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SendProtocol {#Frobinator.SendProtocol}



#### Request {#Frobinator.SendProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep</code></td>
            <td>
                <code><a class='link' href='#EmptyProtocol'>EmptyProtocol</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Frobinator_FailHard_Response  {#Frobinator_FailHard_Response data-text="Frobinator_FailHard_Response"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=31)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frobinator_FailHard_Response.froyo">
            <td><code>froyo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Frobinator_FailHardest_Response  {#Frobinator_FailHardest_Response data-text="Frobinator_FailHardest_Response"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=36)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frobinator_FailHardest_Response.fro">
            <td><code>fro</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Frobinator_FailHardest_Response.yo">
            <td><code>yo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Frobinator_Fail_Response  {#Frobinator_Fail_Response data-text="Frobinator_Fail_Response"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=28)*




&lt;EMPTY&gt;







## **UNIONS**

### BasicUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BasicUnion data-text="BasicUnion"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=10)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BasicUnion.v">
            <td>1</td>
            <td><code>v</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### Frobinator_FailHard_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Frobinator_FailHard_Result data-text="Frobinator_FailHard_Result"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=31)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_FailHard_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_FailHard_Response'>Frobinator_FailHard_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Frobinator_FailHard_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### Frobinator_FailHardest_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Frobinator_FailHardest_Result data-text="Frobinator_FailHardest_Result"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_FailHardest_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_FailHardest_Response'>Frobinator_FailHardest_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Frobinator_FailHardest_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### Frobinator_Fail_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Frobinator_Fail_Result data-text="Frobinator_Fail_Result"}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/frobinator.test.fidl;l=28)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_Fail_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Fail_Response'>Frobinator_Fail_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Frobinator_Fail_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>







