[TOC]

# fuchsia.fakeclock.test


## **PROTOCOLS**

## Example {#Example}
*Defined in [fuchsia.fakeclock.test/fakeclock.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/examples/fidl/fakeclock.test.fidl;l=10)*

<p>An example protocol for demonstrating fake time.</p>

### GetMonotonic {#Example.GetMonotonic}

<p>Gets the current monotonic time.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WaitUntil {#Example.WaitUntil}

<p>Wait until the given absolute time, then return.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













