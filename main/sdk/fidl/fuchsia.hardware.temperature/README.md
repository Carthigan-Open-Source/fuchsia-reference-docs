<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.temperature

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.temperature/temperature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=17)*


### GetSensorName {#Device.GetSensorName}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>



#### Request {#Device.GetSensorName_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetSensorName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#SensorName'>SensorName</a></code>
            </td>
        </tr>
</table>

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







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_SENSOR_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=11">MAX_SENSOR_NAME_LEN</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SensorName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=15">SensorName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_SENSOR_NAME_LEN'>MAX_SENSOR_NAME_LEN</a></code>]</td>
            <td><p>An arbritrary, human-readable string that uniquely identifies a temperature sensor.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.temperature/temperature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=30)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=31">device</a></td>
            <td>
                <code>fuchsia.hardware.temperature/Device</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="trippoint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.temperature/temperature.fidl;l=34">trippoint</a></td>
            <td>
                <code>fuchsia.hardware.trippoint/TripPoint</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
