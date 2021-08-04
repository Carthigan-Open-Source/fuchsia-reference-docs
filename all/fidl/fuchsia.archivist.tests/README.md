<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.archivist.tests



## **PROTOCOLS**

## SocketPuppet {#SocketPuppet}
*Defined in [fuchsia.archivist.tests/socket_puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/archivist/tests/v2/components/fidl/socket_puppet.test.fidl;l=14)*



### ConnectToLogSink {#SocketPuppet.ConnectToLogSink}



#### Request {#SocketPuppet.ConnectToLogSink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SocketPuppet.ConnectToLogSink_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EmitPacket {#SocketPuppet.EmitPacket}



#### Request {#SocketPuppet.EmitPacket_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>packet</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32768]</code>
            </td>
        </tr></table>


#### Response {#SocketPuppet.EmitPacket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## SocketPuppetController {#SocketPuppetController}
*Defined in [fuchsia.archivist.tests/socket_puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/archivist/tests/v2/components/fidl/socket_puppet.test.fidl;l=7)*



### ControlPuppet {#SocketPuppetController.ControlPuppet}

<p>Send a puppet client to the controller. This channel is closed after this call.</p>


#### Request {#SocketPuppetController.ControlPuppet_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>to_control</code></td>
            <td>
                <code><a class='link' href='#SocketPuppet'>SocketPuppet</a></code>
            </td>
        </tr></table>



## StdioPuppet {#StdioPuppet}
*Defined in [fuchsia.archivist.tests/stdio_puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/archivist/tests/v2/components/fidl/stdio_puppet.test.fidl;l=10)*

<p><code>StdioPuppet</code> is a test interface through which a test controller commands
a puppet to write logs to stdio. This allows the controller to verify stdio
piping.</p>


### WritelnStderr {#StdioPuppet.WritelnStderr}

<p>Writes |line| to stderr, appending a newline character.</p>


#### Request {#StdioPuppet.WritelnStderr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>line</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>



### WritelnStdout {#StdioPuppet.WritelnStdout}

<p>Writes |line| to stdout, appending a newline character.</p>


#### Request {#StdioPuppet.WritelnStdout_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>line</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>





## **STRUCTS**













