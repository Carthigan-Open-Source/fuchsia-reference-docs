<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.temperature

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.temperature/temperature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=9)*


### GetTemperatureCelsius {#Device.GetTemperatureCelsius}

<p>Get the current temperature in degrees Celsius.</p>



#### Request {#Device.GetTemperatureCelsius_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetTemperatureCelsius_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>temp</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>







