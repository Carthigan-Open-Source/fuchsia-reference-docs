<link rel="stylesheet" href="../style.css" />

[TOC]

# llcpptest.transitional.test



## **PROTOCOLS**

## TransitionMethods {#TransitionMethods}
*Defined in [llcpptest.transitional.test/transitional.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/transitional.test.fidl;l=8)*

<p>Protocol with a non-transitional method and transitional method.
Only the non-transitional method should need to be implemented.</p>


### ImplementedMethod {#TransitionMethods.ImplementedMethod}



#### Request {#TransitionMethods.ImplementedMethod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TransitionMethods.ImplementedMethod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### UnimplementedMethod {#TransitionMethods.UnimplementedMethod}



#### Request {#TransitionMethods.UnimplementedMethod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TransitionMethods.UnimplementedMethod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**













