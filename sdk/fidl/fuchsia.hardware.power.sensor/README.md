<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.power.sensor



## **PROTOCOLS**

## PowerSensor {#PowerSensor}
*Defined in [fuchsia.hardware.power.sensor/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.power.sensor/sensor.fidl;l=9)*



### ConnectServer {#PowerSensor.ConnectServer}

<p>Tells the driver to start listening for fuchsia.hardware.power.sensor messages on server.
See sdk/fidl/fuchsia.hardware.power.sensor/sensor.fidl.</p>


#### Request {#PowerSensor.ConnectServer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#PowerSensor.ConnectServer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













