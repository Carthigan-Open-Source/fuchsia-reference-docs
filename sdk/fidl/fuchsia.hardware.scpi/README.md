<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.scpi



## **PROTOCOLS**

## Scpi {#Scpi}
*Defined in [fuchsia.hardware.scpi/scpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.scpi/scpi.fidl;l=28)*



### GetDvfsIdx {#Scpi.GetDvfsIdx}



#### Request {#Scpi.GetDvfsIdx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>power_domain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Scpi.GetDvfsIdx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### GetDvfsInfo {#Scpi.GetDvfsInfo}



#### Request {#Scpi.GetDvfsInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>power_domain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Scpi.GetDvfsInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>opps</code></td>
            <td>
                <code><a class='link' href='#ScpiOpp'>ScpiOpp</a></code>
            </td>
        </tr></table>

### GetSensor {#Scpi.GetSensor}



#### Request {#Scpi.GetSensor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Scpi.GetSensor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>sensor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetSensorValue {#Scpi.GetSensorValue}



#### Request {#Scpi.GetSensorValue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sensor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Scpi.GetSensorValue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>sensor_value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SetDvfsIdx {#Scpi.SetDvfsIdx}



#### Request {#Scpi.SetDvfsIdx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>power_domain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Scpi.SetDvfsIdx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ScpiOpp  {#ScpiOpp data-text="ScpiOpp"}
*Defined in [fuchsia.hardware.scpi/scpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.scpi/scpi.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScpiOpp.opp">
            <td><code>opp</code></td>
            <td>
                <code>[16]</code>
            </td>
            <td><p>The device's operating points.</p>

</td>
            <td>No default</td>
        </tr><tr id="ScpiOpp.latency">
            <td><code>latency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>In microseconds.</p>

</td>
            <td>No default</td>
        </tr><tr id="ScpiOpp.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of operating points in opp.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ScpiOppEntry  {#ScpiOppEntry data-text="ScpiOppEntry"}
*Defined in [fuchsia.hardware.scpi/scpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.scpi/scpi.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScpiOppEntry.freq_hz">
            <td><code>freq_hz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The operating point frequency in Hz.</p>

</td>
            <td>No default</td>
        </tr><tr id="ScpiOppEntry.volt_uv">
            <td><code>volt_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The operating point voltage in microvolts.</p>

</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_DVFS_OPPS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.scpi/scpi.fidl;l=8">MAX_DVFS_OPPS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



