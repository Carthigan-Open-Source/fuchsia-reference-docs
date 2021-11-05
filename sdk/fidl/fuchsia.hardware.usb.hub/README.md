<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.hub



## **PROTOCOLS**

## UsbHubInterface {#UsbHubInterface}
*Defined in [fuchsia.hardware.usb.hub/usb-hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hub/usb-hub.fidl;l=10)*



### ResetPort {#UsbHubInterface.ResetPort}

<p>Resets the specified port on the hub.</p>


#### Request {#UsbHubInterface.ResetPort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbHubInterface.ResetPort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













