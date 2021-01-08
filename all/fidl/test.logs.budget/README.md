[TOC]

# test.logs.budget


## **PROTOCOLS**

## SocketPuppet {#SocketPuppet}
*Defined in [test.logs.budget/socket_puppet.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/diagnostics/archivist/tests/logs-budget/fidl/socket_puppet.test.fidl#13)*


### ConnectToLogSink {#test.logs.budget/SocketPuppet.ConnectToLogSink}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EmitPacket {#test.logs.budget/SocketPuppet.EmitPacket}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>packet</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32768]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Stop {#test.logs.budget/SocketPuppet.Stop}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## SocketPuppetController {#SocketPuppetController}
*Defined in [test.logs.budget/socket_puppet.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/diagnostics/archivist/tests/logs-budget/fidl/socket_puppet.test.fidl#8)*


### ControlPuppet {#test.logs.budget/SocketPuppetController.ControlPuppet}

<p>Send a puppet client to the controller. This channel is closed after this call.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>to_control</code></td>
            <td>
                <code><a class='link' href='#SocketPuppet'>SocketPuppet</a></code>
            </td>
        </tr></table>





## **STRUCTS**













