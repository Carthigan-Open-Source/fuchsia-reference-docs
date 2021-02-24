[TOC]

# fuchsia.hardware.power.sensor


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.power.sensor/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.power.sensor/sensor.fidl;l=8)*


### GetPowerWatts {#fuchsia.hardware.power.sensor/Device.GetPowerWatts}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetPowerWatts_Result'>Device_GetPowerWatts_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_GetPowerWatts_Response {#Device_GetPowerWatts_Response}
*Defined in [fuchsia.hardware.power.sensor/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.power.sensor/sensor.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetPowerWatts_Response.power">
            <td><code>power</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_GetPowerWatts_Result {#Device_GetPowerWatts_Result}
*Defined in [fuchsia.hardware.power.sensor/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.power.sensor/sensor.fidl;l=9)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetPowerWatts_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPowerWatts_Response'>Device_GetPowerWatts_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetPowerWatts_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







