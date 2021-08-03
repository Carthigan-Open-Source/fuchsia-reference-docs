<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.virtualconsole



## **PROTOCOLS**

## SessionManager {#SessionManager}
*Defined in [fuchsia.virtualconsole/session-manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualconsole/session-manager.fidl;l=12)*

<p>Manages virtual console sessions.</p>


### CreateSession {#SessionManager.CreateSession}

<p>Create a new virtual console session.</p>


#### Request {#SessionManager.CreateSession_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.pty/'>fuchsia.hardware.pty</a>/<a class='link' href='../fuchsia.hardware.pty/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#SessionManager.CreateSession_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### HasPrimaryConnected {#SessionManager.HasPrimaryConnected}

<p>Returns true if virtcon currently has a display that it can display something on.</p>


#### Request {#SessionManager.HasPrimaryConnected_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SessionManager.HasPrimaryConnected_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**













