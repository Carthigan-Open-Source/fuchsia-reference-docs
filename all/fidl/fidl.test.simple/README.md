<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.simple



## **PROTOCOLS**

## Simple {#Simple}
*Defined in [fidl.test.simple/simple.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/system/ulib/fidl-async/test/simple.test.fidl;l=6)*



### Close {#Simple.Close}

<p>Never actually replies.  Just closes instead.</p>


#### Request {#Simple.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Simple.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### Echo {#Simple.Echo}

<p>Replies with the value requested.</p>


#### Request {#Simple.Echo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#Simple.Echo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reply</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**













