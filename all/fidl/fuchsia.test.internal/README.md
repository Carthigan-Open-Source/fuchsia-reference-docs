<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.test.internal



## **PROTOCOLS**

## Info {#Info}
*Defined in [fuchsia.test.internal/introspection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.internal/introspection.fidl;l=12)*

<p>Introspection API to get information about a test.</p>


### GetTestUrl {#Info.GetTestUrl}

<p>Returns the URL of the test running in the realm designated by the 
<code>moniker</code>. The moniker should be relative to test manager.
The implementor may cache the URL of the test for some minutes
following the end of execution, but there are no guarantees.
On error returns:
<code>ZX_ERR_NOT_FOUND</code>: moniker matches no test realm.
<code>ZX_ERR_NOT_SUPPORTED</code>: Moniker is not relative to test_manager and
doesn't pertain to a test realm.</p>


#### Request {#Info.GetTestUrl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#Info.GetTestUrl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Info_GetTestUrl_Result'>Info_GetTestUrl_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Info_GetTestUrl_Response  {#Info_GetTestUrl_Response data-text="Info_GetTestUrl_Response"}
*Defined in [fuchsia.test.internal/introspection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.internal/introspection.fidl;l=23)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info_GetTestUrl_Response.url">
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Info_GetTestUrl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Info_GetTestUrl_Result data-text="Info_GetTestUrl_Result"}
*Defined in [fuchsia.test.internal/introspection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.internal/introspection.fidl;l=23)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Info_GetTestUrl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Info_GetTestUrl_Response'>Info_GetTestUrl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Info_GetTestUrl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







