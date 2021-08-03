<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.fakeclock.test



## **PROTOCOLS**

## Example {#Example}
*Defined in [fuchsia.fakeclock.test/fakeclock.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/examples/fidl/fakeclock.test.fidl;l=9)*

<p>An example protocol for demonstrating fake time.</p>


### GetMonotonic {#Example.GetMonotonic}

<p>Gets the current monotonic time.</p>


#### Request {#Example.GetMonotonic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Example.GetMonotonic_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### WaitFor {#Example.WaitFor}

<p>Wait for <code>duration</code> time, then return.</p>


#### Request {#Example.WaitFor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>


#### Response {#Example.WaitFor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WaitUntil {#Example.WaitUntil}

<p>Wait until the given absolute time, then return.</p>


#### Request {#Example.WaitUntil_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>


#### Response {#Example.WaitUntil_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













