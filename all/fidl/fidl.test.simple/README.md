[TOC]

# fidl.test.simple


## **PROTOCOLS**

## Simple {#Simple}
*Defined in [fidl.test.simple/simple.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/system/ulib/fidl-async/test/simple.test.fidl;l=7)*


### Close {#fidl.test.simple/Simple.Close}

<p>Never actually replies.  Just closes instead.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>v</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### Echo {#fidl.test.simple/Simple.Echo}

<p>Replies with the value requested.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reply</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**













