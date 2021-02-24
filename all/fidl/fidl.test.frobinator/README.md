[TOC]

# fidl.test.frobinator


## **PROTOCOLS**

## EmptyProtocol {#EmptyProtocol}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=9)*


## Frobinator {#Frobinator}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=12)*


### Fail {#fidl.test.frobinator/Frobinator.Fail}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fail</code></td>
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
                <code><a class='link' href='#Frobinator_Fail_Result'>Frobinator_Fail_Result</a></code>
            </td>
        </tr></table>

### FailHard {#fidl.test.frobinator/Frobinator.FailHard}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fail</code></td>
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
                <code><a class='link' href='#Frobinator_FailHard_Result'>Frobinator_FailHard_Result</a></code>
            </td>
        </tr></table>

### FailHardest {#fidl.test.frobinator/Frobinator.FailHardest}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fail</code></td>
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
                <code><a class='link' href='#Frobinator_FailHardest_Result'>Frobinator_FailHardest_Result</a></code>
            </td>
        </tr></table>

### Frob {#fidl.test.frobinator/Frobinator.Frob}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### Grob {#fidl.test.frobinator/Frobinator.Grob}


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

### Hrob {#fidl.test.frobinator/Frobinator.Hrob}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### SendEventHandle {#fidl.test.frobinator/Frobinator.SendEventHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SendProtocol {#fidl.test.frobinator/Frobinator.SendProtocol}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep</code></td>
            <td>
                <code><a class='link' href='#EmptyProtocol'>EmptyProtocol</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Frobinator_FailHard_Response {#Frobinator_FailHard_Response}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frobinator_FailHard_Response.froyo">
            <td><code>froyo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Frobinator_FailHardest_Response {#Frobinator_FailHardest_Response}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frobinator_FailHardest_Response.fro">
            <td><code>fro</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Frobinator_FailHardest_Response.yo">
            <td><code>yo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Frobinator_Fail_Response {#Frobinator_Fail_Response}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Frobinator_FailHard_Result {#Frobinator_FailHard_Result}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=17)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_FailHard_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_FailHard_Response'>Frobinator_FailHard_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Frobinator_FailHard_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### Frobinator_FailHardest_Result {#Frobinator_FailHardest_Result}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=18)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_FailHardest_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_FailHardest_Response'>Frobinator_FailHardest_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Frobinator_FailHardest_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### Frobinator_Fail_Result {#Frobinator_Fail_Result}
*Defined in [fidl.test.frobinator/frobinator.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/lib/fidl/cpp/test/frobinator.test.fidl;l=16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_Fail_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Fail_Response'>Frobinator_Fail_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Frobinator_Fail_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>







