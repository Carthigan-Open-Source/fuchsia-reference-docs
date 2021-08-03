<link rel="stylesheet" href="../style.css" />

[TOC]

# test.ping



## **PROTOCOLS**

## Ping {#Ping}
*Defined in [test.ping/ping.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/base-resolver/tests/ping.test.fidl;l=10)*



### Ping {#Ping.Ping}

<p>Returns a string that is the concatenation of the input <code>ping</code>
a space and the string &quot;pong&quot;.</p>


#### Request {#Ping.Ping_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ping</code></td>
            <td>
                <code><a class='link' href='#PingString'>PingString</a></code>
            </td>
        </tr></table>


#### Response {#Ping.Ping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pong</code></td>
            <td>
                <code><a class='link' href='#PongString'>PongString</a></code>
            </td>
        </tr></table>



## **STRUCTS**













## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PingString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/base-resolver/tests/ping.test.fidl;l=6">PingString</a></td>
            <td>
                <code>string</code>[<code>100</code>]</td>
            <td>
</td>
        </tr><tr id="PongString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/base-resolver/tests/ping.test.fidl;l=7">PongString</a></td>
            <td>
                <code>string</code>[<code>105</code>]</td>
            <td>
</td>
        </tr></table>

