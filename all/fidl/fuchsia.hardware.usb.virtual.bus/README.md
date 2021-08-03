<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.virtual.bus



## **PROTOCOLS**

## Bus {#Bus}
*Defined in [fuchsia.hardware.usb.virtual.bus/usb-virtual-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.virtual.bus/usb-virtual-bus.fidl;l=9)*



### Connect {#Bus.Connect}

<p>Simulates a USB connected event.</p>


#### Request {#Bus.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Bus.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Disable {#Bus.Disable}

<p>Disables the virtual bus.</p>


#### Request {#Bus.Disable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Bus.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Disconnect {#Bus.Disconnect}

<p>Simulates a USB connected event.</p>


#### Request {#Bus.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Bus.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Enable {#Bus.Enable}

<p>Enables the virtual bus.</p>


#### Request {#Bus.Enable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Bus.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













