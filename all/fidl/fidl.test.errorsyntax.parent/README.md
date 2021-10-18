<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.errorsyntax.parent



## **PROTOCOLS**

## ParentUsesErrorSyntax {#ParentUsesErrorSyntax}
*Defined in [fidl.test.errorsyntax.parent/parent.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/fidlc/testdata/error_syntax/parent.test.fidl;l=7)*



### ComposedCallWhichMayFail {#ParentUsesErrorSyntax.ComposedCallWhichMayFail}



#### Request {#ParentUsesErrorSyntax.ComposedCallWhichMayFail_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#ParentUsesErrorSyntax.ComposedCallWhichMayFail_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result'>ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ParentUsesErrorSyntax_ComposedCallWhichMayFail_Response  {#ParentUsesErrorSyntax_ComposedCallWhichMayFail_Response data-text="ParentUsesErrorSyntax_ComposedCallWhichMayFail_Response"}
*Defined in [fidl.test.errorsyntax.parent/parent.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/fidlc/testdata/error_syntax/parent.test.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ParentUsesErrorSyntax_ComposedCallWhichMayFail_Response.value">
            <td><code>value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result data-text="ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result"}
*Defined in [fidl.test.errorsyntax.parent/parent.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/fidlc/testdata/error_syntax/parent.test.fidl;l=10)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ParentUsesErrorSyntax_ComposedCallWhichMayFail_Response'>ParentUsesErrorSyntax_ComposedCallWhichMayFail_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParentUsesErrorSyntax_ComposedCallWhichMayFail_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>







