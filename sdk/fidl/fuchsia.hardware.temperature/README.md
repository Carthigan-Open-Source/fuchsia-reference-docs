<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.temperature



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.temperature/temperature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=9)*



### GetTemperatureCelsius {#Device.GetTemperatureCelsius}

<p>Get the current temperature in degrees Celsius.</p>


#### Request {#Device.GetTemperatureCelsius_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetTemperatureCelsius_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>temp</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



## **STRUCTS**













