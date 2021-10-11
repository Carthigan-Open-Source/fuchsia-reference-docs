<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.cpu.ctrl



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=23)*



### GetLogicalCoreId {#Device.GetLogicalCoreId}

<p>Returns a global system-wide core ID for the nth core in this
performance domain. <code>index</code> must be a value in the range [0, n) where
n is the value returned by GetNumLogicalCores().</p>


#### Request {#Device.GetLogicalCoreId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Device.GetLogicalCoreId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetNumLogicalCores {#Device.GetNumLogicalCores}

<p>Returns the number of logical cores contained within this performance
domain.</p>


#### Request {#Device.GetNumLogicalCores_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetNumLogicalCores_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetPerformanceStateInfo {#Device.GetPerformanceStateInfo}

<p>Returns information about a given performance state for this performance
domain.</p>


#### Request {#Device.GetPerformanceStateInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.GetPerformanceStateInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetPerformanceStateInfo_Result'>Device_GetPerformanceStateInfo_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CpuPerformanceStateInfo  {#CpuPerformanceStateInfo data-text="CpuPerformanceStateInfo"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=15)*

<p>A collection of some basic information for a given performance state.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CpuPerformanceStateInfo.frequency_hz">
            <td><code>frequency_hz</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Frequency the core is operating at in hertz.</p>

</td>
            <td>No default</td>
        </tr><tr id="CpuPerformanceStateInfo.voltage_uv">
            <td><code>voltage_uv</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetPerformanceStateInfo_Response  {#Device_GetPerformanceStateInfo_Response data-text="Device_GetPerformanceStateInfo_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=28)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetPerformanceStateInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#CpuPerformanceStateInfo'>CpuPerformanceStateInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_GetPerformanceStateInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetPerformanceStateInfo_Result data-text="Device_GetPerformanceStateInfo_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=28)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetPerformanceStateInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPerformanceStateInfo_Response'>Device_GetPerformanceStateInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetPerformanceStateInfo_Result.err">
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
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="FREQUENCY_UNKNOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=11">FREQUENCY_UNKNOWN</a></td>
            <td>
                    <code>-1</code>
                </td>
                <td><code>int64</code></td>
            <td><p>CpuPerformanceStateInfo::frequency_hz and CpuPerformanceStateInfo::voltage_uv
are set to this if the frequency and voltage for the given performance state
are unknown respectively.</p>

</td>
        </tr>
    <tr id="VOLTAGE_UNKNOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=12">VOLTAGE_UNKNOWN</a></td>
            <td>
                    <code>-1</code>
                </td>
                <td><code>int64</code></td>
            <td>
</td>
        </tr>
    
</table>



