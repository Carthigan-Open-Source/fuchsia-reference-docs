[TOC]

# fuchsia.component.test


## **PROTOCOLS**

## Counter {#Counter}
*Defined in [fuchsia.component.test/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuchsia-component/tests/test.test.fidl;l=8)*

<p>A 32-bit counter.</p>

### GetAndIncrement {#fuchsia.component.test/Counter.GetAndIncrement}

<p>Return the current counter value, then increment it.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## CounterV2 {#CounterV2}
*Defined in [fuchsia.component.test/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuchsia-component/tests/test.test.fidl;l=14)*

<p>A new, 64-bit counter.</p>

### GetAndIncrement {#fuchsia.component.test/CounterV2.GetAndIncrement}

<p>Return the current counter value, then increment it.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**













