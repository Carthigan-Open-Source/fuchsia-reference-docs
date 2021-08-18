<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ffx.test



## **PROTOCOLS**

## Counter {#Counter}
*Defined in [fuchsia.ffx.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/ffx/lib/services/fidl/test.fidl;l=13)*



### AddOne {#Counter.AddOne}

<p>Adds one to the internal state.</p>


#### Request {#Counter.AddOne_Request}
&lt;EMPTY&gt;


#### Response {#Counter.AddOne_Response}
&lt;EMPTY&gt;

### GetCount {#Counter.GetCount}

<p>Gets the internal state.</p>


#### Request {#Counter.GetCount_Request}
&lt;EMPTY&gt;


#### Response {#Counter.GetCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## Noop {#Noop}
*Defined in [fuchsia.ffx.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/ffx/lib/services/fidl/test.fidl;l=7)*



### DoNoop {#Noop.DoNoop}

<p>Does a noop.</p>


#### Request {#Noop.DoNoop_Request}
&lt;EMPTY&gt;


#### Response {#Noop.DoNoop_Response}
&lt;EMPTY&gt;



## **STRUCTS**













