[TOC]

# fuchsia.hardware.temperature


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.temperature/temperature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=10)*


### GetTemperatureCelsius {#fuchsia.hardware.temperature/Device.GetTemperatureCelsius}

<p>Get the current temperature in degrees Celsius.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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













