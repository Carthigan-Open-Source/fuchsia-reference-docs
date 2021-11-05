<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.ram.metrics



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=51)*

<p>Interface to obtain memory bandwidth usage measurements from hardware
cycle counters. The interface supports up to 6 hardware counters
(called channels) which aggregate up to 64 unique buses (called ports).</p>
<p>An example of a possible configuration:
channel[0] &lt;- A53x4 + M3x1
channel[1] &lt;- gpu
channel[2] &lt;- vpu + h264_decoder + hdmi
channel[3] &lt;- image_isp + h264_encoder</p>
<p>The number of channels and which bit patterns to use for each port
are hardware specific.</p>


### GetDdrWindowingResults {#Device.GetDdrWindowingResults}

<p>Retrieve the DDR Windowing tool results
The windowing tool runs in the bootloader and stores results in a sticky register.</p>
<p>The return on success is the register value</p>
<p>The return on failure is ZX_ERR_NOT_SUPPORTED if the hardware does not support
reading the sticky register.</p>


#### Request {#Device.GetDdrWindowingResults_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetDdrWindowingResults_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetDdrWindowingResults_Result'>Device_GetDdrWindowingResults_Result</a></code>
            </td>
        </tr></table>

### MeasureBandwidth {#Device.MeasureBandwidth}

<p>Trigger one measurement. This can be called again before the reply
arrives but it won't be serviced until previous requests are completed.</p>
<p>The return on success is the measurement.</p>
<p>The return on failure are as follows:
ZX_ERR_INVALID_ARGS : The BandwidthMeasurementConfig values are incorrect.
ZX_ERR_NOT_SUPPORTED : The BandwidthMeasurementConfig values are not supported
by the hardware.
ZX_ERR_SHOULD_WAIT : Too many requests pending. A future request might succeed.
Other errors indicate internal failure.</p>


#### Request {#Device.MeasureBandwidth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#BandwidthMeasurementConfig'>BandwidthMeasurementConfig</a></code>
            </td>
        </tr></table>


#### Response {#Device.MeasureBandwidth_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_MeasureBandwidth_Result'>Device_MeasureBandwidth_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BandwidthInfo  {#BandwidthInfo data-text="BandwidthInfo"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=27)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BandwidthInfo.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandwidthInfo.frequency">
            <td><code>frequency</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandwidthInfo.bytes_per_cycle">
            <td><code>bytes_per_cycle</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandwidthInfo.channels">
            <td><code>channels</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandwidthInfo.total">
            <td><code>total</code></td>
            <td>
                <code><a class='link' href='#GrantedCyclesResult'>GrantedCyclesResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BandwidthMeasurementConfig  {#BandwidthMeasurementConfig data-text="BandwidthMeasurementConfig"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=11)*

<p>Configures bus hardware to make one measurement.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BandwidthMeasurementConfig.cycles_to_measure">
            <td><code>cycles_to_measure</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>How many bus cycles to perform the measurement over.</p>

</td>
            <td>No default</td>
        </tr><tr id="BandwidthMeasurementConfig.channels">
            <td><code>channels</code></td>
            <td>
                <code>uint64[8]</code>
            </td>
            <td><p>Contains which ports to aggregate for each channel.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetDdrWindowingResults_Response  {#Device_GetDdrWindowingResults_Response data-text="Device_GetDdrWindowingResults_Response"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=76)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetDdrWindowingResults_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_MeasureBandwidth_Response  {#Device_MeasureBandwidth_Response data-text="Device_MeasureBandwidth_Response"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=65)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_MeasureBandwidth_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BandwidthInfo'>BandwidthInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### GrantedCyclesResult  {#GrantedCyclesResult data-text="GrantedCyclesResult"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=21)*

<p>Contains the actual cycles granted to each channel. Not all hardware
supports all 3 counters. If a counter is not supported the value
returned is zero.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GrantedCyclesResult.read_cycles">
            <td><code>read_cycles</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GrantedCyclesResult.write_cycles">
            <td><code>write_cycles</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GrantedCyclesResult.readwrite_cycles">
            <td><code>readwrite_cycles</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_GetDdrWindowingResults_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetDdrWindowingResults_Result data-text="Device_GetDdrWindowingResults_Result"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=76)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetDdrWindowingResults_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetDdrWindowingResults_Response'>Device_GetDdrWindowingResults_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetDdrWindowingResults_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_MeasureBandwidth_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_MeasureBandwidth_Result data-text="Device_MeasureBandwidth_Result"}
*Defined in [fuchsia.hardware.ram.metrics/metrics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=65)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_MeasureBandwidth_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_MeasureBandwidth_Response'>Device_MeasureBandwidth_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_MeasureBandwidth_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_COUNT_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ram.metrics/metrics.fidl;l=8">MAX_COUNT_CHANNELS</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



