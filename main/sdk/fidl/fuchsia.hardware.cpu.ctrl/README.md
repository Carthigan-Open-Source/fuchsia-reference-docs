<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.cpu.ctrl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=26)*


### GetCurrentOperatingPoint {#Device.GetCurrentOperatingPoint}

<p>Gets the current operating point of the device.</p>



#### Request {#Device.GetCurrentOperatingPoint_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetCurrentOperatingPoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>out_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### GetDomainId {#Device.GetDomainId}

<p>Returns the id of this performance domain within its package. This
number should be stable across boots, but clients should prefer to use
GetRelativePerformance to differentiate cores if possible.</p>



#### Request {#Device.GetDomainId_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetDomainId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>domain_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Device.GetLogicalCoreId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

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
        </tr>
</table>

### GetOperatingPointCount {#Device.GetOperatingPointCount}

<p>Returns the number of operating points within this performance domain.</p>



#### Request {#Device.GetOperatingPointCount_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetOperatingPointCount_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetOperatingPointCount_Result'>Device_GetOperatingPointCount_Result</a></code>
            </td>
        </tr>
</table>

### GetOperatingPointInfo {#Device.GetOperatingPointInfo}

<p>Returns information about a given operating point for this performance
domain.</p>



#### Request {#Device.GetOperatingPointInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetOperatingPointInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetOperatingPointInfo_Result'>Device_GetOperatingPointInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetRelativePerformance {#Device.GetRelativePerformance}

<p>The relative performance of this domain as configured by the platform,
if known. The highest performance domain should return 255, while others
should return N/255 fractional values relative to that domain.
Returns ZX_ERR_NOT_SUPPORTED if the performance level is unknown.</p>



#### Request {#Device.GetRelativePerformance_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetRelativePerformance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetRelativePerformance_Result'>Device_GetRelativePerformance_Result</a></code>
            </td>
        </tr>
</table>

### SetCurrentOperatingPoint {#Device.SetCurrentOperatingPoint}

<p>Set the operating point of this device to the requested operating point.
Returns ZX_OK, if the device is in a working state and the operating point is changed to
requested_opp successfully. out_opp will be same as requested_opp.
Returns error status, if switching to the requested_opp was unsuccessful. out_opp
is the operating performance point (OPP) that the device is currently in.</p>



#### Request {#Device.SetCurrentOperatingPoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>requested_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetCurrentOperatingPoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetCurrentOperatingPoint_Result'>Device_SetCurrentOperatingPoint_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CpuOperatingPointInfo  {#CpuOperatingPointInfo data-text="CpuOperatingPointInfo"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=18)*
<p>A collection of some basic information for a given operating point.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CpuOperatingPointInfo.frequency_hz">
            <td><code>frequency_hz</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="CpuOperatingPointInfo.voltage_uv">
            <td><code>voltage_uv</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetOperatingPointCount_Response  {#Device_GetOperatingPointCount_Response data-text="Device_GetOperatingPointCount_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=53)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetOperatingPointCount_Response.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetOperatingPointInfo_Response  {#Device_GetOperatingPointInfo_Response data-text="Device_GetOperatingPointInfo_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=32)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetOperatingPointInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#CpuOperatingPointInfo'>CpuOperatingPointInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetRelativePerformance_Response  {#Device_GetRelativePerformance_Response data-text="Device_GetRelativePerformance_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=83)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetRelativePerformance_Response.relative_performance">
            <td><code>relative_performance</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_SetCurrentOperatingPoint_Response  {#Device_SetCurrentOperatingPoint_Response data-text="Device_SetCurrentOperatingPoint_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=48)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_SetCurrentOperatingPoint_Response.out_opp">
            <td><code>out_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Device_GetOperatingPointCount_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetOperatingPointCount_Result data-text="Device_GetOperatingPointCount_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=53)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetOperatingPointCount_Result.response">
<td><h3 id="Device_GetOperatingPointCount_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetOperatingPointCount_Response'>Device_GetOperatingPointCount_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetOperatingPointCount_Result.err">
<td><h3 id="Device_GetOperatingPointCount_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetOperatingPointInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetOperatingPointInfo_Result data-text="Device_GetOperatingPointInfo_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=32)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetOperatingPointInfo_Result.response">
<td><h3 id="Device_GetOperatingPointInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetOperatingPointInfo_Response'>Device_GetOperatingPointInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetOperatingPointInfo_Result.err">
<td><h3 id="Device_GetOperatingPointInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetRelativePerformance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetRelativePerformance_Result data-text="Device_GetRelativePerformance_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=83)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetRelativePerformance_Result.response">
<td><h3 id="Device_GetRelativePerformance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetRelativePerformance_Response'>Device_GetRelativePerformance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetRelativePerformance_Result.err">
<td><h3 id="Device_GetRelativePerformance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetCurrentOperatingPoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetCurrentOperatingPoint_Result data-text="Device_SetCurrentOperatingPoint_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=48)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetCurrentOperatingPoint_Result.response">
<td><h3 id="Device_SetCurrentOperatingPoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetCurrentOperatingPoint_Response'>Device_SetCurrentOperatingPoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetCurrentOperatingPoint_Result.err">
<td><h3 id="Device_SetCurrentOperatingPoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="DEVICE_OPERATING_POINT_P0">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=15">DEVICE_OPERATING_POINT_P0</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="FREQUENCY_UNKNOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=12">FREQUENCY_UNKNOWN</a></td>
                <td>
                    <code>-1</code>
                </td>
                <td><code>int64</code></td>
            <td><p>CpuOperatingPointInfo::frequency_hz and CpuOperatingPointInfo::voltage_uv
are set to this if the frequency and voltage for the given operating point
are unknown respectively.</p>
</td>
        </tr>
        <tr id="VOLTAGE_UNKNOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=13">VOLTAGE_UNKNOWN</a></td>
                <td>
                    <code>-1</code>
                </td>
                <td><code>int64</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=88)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=89">device</a></td>
            <td>
                <code>fuchsia.hardware.cpu.ctrl/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
