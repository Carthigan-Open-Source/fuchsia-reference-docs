[TOC]

# fuchsia.hardware.scpi


## **PROTOCOLS**

## Scpi {#Scpi}
*Defined in [fuchsia.hardware.scpi/scpi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.scpi/scpi.banjo;l=28)*


### GetDvfsIdx {#fuchsia.hardware.scpi/Scpi.GetDvfsIdx}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>power_domain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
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

### GetDvfsInfo {#fuchsia.hardware.scpi/Scpi.GetDvfsInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>power_domain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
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

### GetSensor {#fuchsia.hardware.scpi/Scpi.GetSensor}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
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

### GetSensorValue {#fuchsia.hardware.scpi/Scpi.GetSensorValue}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sensor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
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

### SetDvfsIdx {#fuchsia.hardware.scpi/Scpi.SetDvfsIdx}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ScpiOpp {#ScpiOpp}
*Defined in [fuchsia.hardware.scpi/scpi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.scpi/scpi.banjo;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScpiOpp.opp">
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

### ScpiOppEntry {#ScpiOppEntry}
*Defined in [fuchsia.hardware.scpi/scpi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.scpi/scpi.banjo;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScpiOppEntry.freq_hz">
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.scpi/scpi.banjo;l=9">MAX_DVFS_OPPS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



