<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.examples.routing.echo



## **PROTOCOLS**

## Echo {#Echo}
*Defined in [fidl.examples.routing.echo/echo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/components/routing/fidl/echo.fidl;l=11)*



### EchoString {#Echo.EchoString}

<p>Returns the input.</p>


#### Request {#Echo.EchoString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>


#### Response {#Echo.EchoString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/components/routing/fidl/echo.fidl;l=8">MAX_STRING_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    
</table>



