<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.component.test



## **PROTOCOLS**

## Counter {#Counter}
*Defined in [fuchsia.component.test/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuchsia-component/tests/test.test.fidl;l=7)*

<p>A 32-bit counter.</p>


### GetAndIncrement {#Counter.GetAndIncrement}

<p>Return the current counter value, then increment it.</p>


#### Request {#Counter.GetAndIncrement_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Counter.GetAndIncrement_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## CounterV2 {#CounterV2}
*Defined in [fuchsia.component.test/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuchsia-component/tests/test.test.fidl;l=15)*

<p>A new, 64-bit counter.</p>


### GetAndIncrement {#CounterV2.GetAndIncrement}

<p>Return the current counter value, then increment it.</p>


#### Request {#CounterV2.GetAndIncrement_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CounterV2.GetAndIncrement_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**













