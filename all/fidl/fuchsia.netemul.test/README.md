[TOC]

# fuchsia.netemul.test


## **PROTOCOLS**

## Counter {#Counter}
*Defined in [fuchsia.netemul.test/counter.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/connectivity/network/testing/netemul-v2/test-support/counter.test.fidl;l=12)*

<p>Sample interface that keeps a stateful integer counter starting at zero.</p>

### ConnectToService {#fuchsia.netemul.test/Counter.ConnectToService}

<p>Connects <code>request</code> to a service named <code>service_name</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_name</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Increment {#fuchsia.netemul.test/Counter.Increment}

<p>Increments internal counter by one and returns new counter value.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## **STRUCTS**













