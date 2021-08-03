<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.debugger



## **PROTOCOLS**

## DebugAgent {#DebugAgent}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=9)*



### Connect {#DebugAgent.Connect}

<p>Hand the debug agent a socket that connects it to the debugger. This
will return ZX_ERR_ALREADY_BOUND if a connection already exists.</p>


#### Request {#DebugAgent.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#DebugAgent.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













