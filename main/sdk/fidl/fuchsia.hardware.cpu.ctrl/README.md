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

### GetCurrentOperatingPointLimits {#Device.GetCurrentOperatingPointLimits}

<p>Returns the current minimum and maximum operating point limits.</p>
<p>Returns ZX_OK on success.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device does not support limits.</p>



#### Request {#Device.GetCurrentOperatingPointLimits_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetCurrentOperatingPointLimits_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetCurrentOperatingPointLimits_Result'>Device_GetCurrentOperatingPointLimits_Result</a></code>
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
<p><b>DEPRECATED </b>- Use GetRelativePerformance2 instead</p>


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

### GetRelativePerformance2 {#Device.GetRelativePerformance2}

<p>The relative performance of this domain as configured by the platform,
if known.</p>
<p>The relative performance is a unitless value. To calculate normalized
performance rates from the relative rates, a user would need to query
each performance domain to determine the maximum performance value
before calculating normalized values.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the performance level is unknown.</p>



#### Request {#Device.GetRelativePerformance2_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetRelativePerformance2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetRelativePerformance2_Result'>Device_GetRelativePerformance2_Result</a></code>
            </td>
        </tr>
</table>

### SetCurrentOperatingPoint {#Device.SetCurrentOperatingPoint}

<p>Set the operating point of this device to the requested operating point.</p>
<p>Operating points are in numeric P-state order, such that the maximum
operating performance point is 0 and the minimum is n-1, where n is the
number of operating points returned by GetOperatingPointCount().</p>
<p>The requested operating point may be clamped to the range [min, max]
when operating point limits are supported. See SetOperatingPointLimits
for details.</p>
<p>Returns ZX_OK, if the device is in a working state and the operating
point is changed to requested_opp successfully. out_opp will be same as
requested_opp.</p>
<p>Returns ZX_ERR_OUT_OF_RANGE if the minimum_opp is outside of the range
[n-1, 0], where n is the number of operating points returned by
GetOperatingPointCount().</p>
<p>Returns error status, if switching to the requested_opp was
unsuccessful. out_opp is the operating performance point (OPP) that the
device is currently in.</p>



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

### SetMaximumOperatingPointLimit {#Device.SetMaximumOperatingPointLimit}

<p>Sets the maximum operating point to use, particularly when the kernel
automatically controls the operating points of this device.</p>
<p>See SetOperatingPointLimits for details on the semantics of operating
point limits.</p>
<p>Returns ZX_OK on success.</p>
<p>Returns ZX_ERR_OUT_OF_RANGE if the maximum_opp is outside of the range
[n-1, 0], where n is the number of operating points returned by
GetOperatingPointCount().</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device does not support limits.</p>



#### Request {#Device.SetMaximumOperatingPointLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>maximum_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetMaximumOperatingPointLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetMaximumOperatingPointLimit_Result'>Device_SetMaximumOperatingPointLimit_Result</a></code>
            </td>
        </tr>
</table>

### SetMinimumOperatingPointLimit {#Device.SetMinimumOperatingPointLimit}

<p>Sets the minimum operating point to use, particularly when the kernel
automatically controls the operating points of this device.</p>
<p>See SetOperatingPointLimits for details on the semantics of operating
point limits.</p>
<p>Returns ZX_OK on success.</p>
<p>Returns ZX_ERR_OUT_OF_RANGE if the minimum_opp is outside of the range
[n-1, 0], where n is the number of operating points returned by
GetOperatingPointCount().</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device does not support limits.</p>



#### Request {#Device.SetMinimumOperatingPointLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>minimum_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetMinimumOperatingPointLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetMinimumOperatingPointLimit_Result'>Device_SetMinimumOperatingPointLimit_Result</a></code>
            </td>
        </tr>
</table>

### SetOperatingPointLimits {#Device.SetOperatingPointLimits}

<p>Sets the operational boundaries (minimum and maximum operating points)
for the device, when supported.</p>
<p>Limits define the allowable performance range for the performance
domain. They are primarily used for:</p>
<ul>
<li>Thermal Mitigation: Progressively lowering the maximum operating point
(moving from 0 toward n-1) to reduce power dissipation.</li>
<li>Performance Boosting: Raising the minimum operating point (moving
from n-1 toward 0) when automatic performance matching is insufficient
for the current workload.</li>
</ul>
<p>Limits are useful on platforms where ether hardware or the kernel
automatically manages performance. By setting boundaries, userspace can
enforce power and performance policies while allowing the underlying
system to react to high-fidelity signals in real-time.</p>
<p>When limits are applied, the active operating point is clamped to the range:
<code>[max(minimum_opp, maximim_opp), maximum_opp]</code>.</p>
<p>Note that <code>maximim_opp</code> and <code>minimum_opp</code> reside in the P-state range [n-1, 0].
This logic ensures that the <code>minimum_opp</code> can be adjusted independently while
always respecting the ceiling imposed by the <code>maximim_opp</code>.</p>
<p>Set the operating point limits to (n-1, 0) to effectively remove the limits.</p>
<p>Returns ZX_OK on success.</p>
<p>Returns ZX_ERR_OUT_OF_RANGE if the minimum_opp or maximum_opp is outside
of the range [n-1, 0], where n is the number of operating points
returned by GetOperatingPointCount().</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device does not support limits.</p>



#### Request {#Device.SetOperatingPointLimits_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>minimum_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>maximum_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetOperatingPointLimits_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetOperatingPointLimits_Result'>Device_SetOperatingPointLimits_Result</a></code>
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

### Device_GetCurrentOperatingPointLimits_Response  {#Device_GetCurrentOperatingPointLimits_Response data-text="Device_GetCurrentOperatingPointLimits_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=144)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetCurrentOperatingPointLimits_Response.minimum_opp">
            <td><code>minimum_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetCurrentOperatingPointLimits_Response.maximum_opp">
            <td><code>maximum_opp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetOperatingPointCount_Response  {#Device_GetOperatingPointCount_Response data-text="Device_GetOperatingPointCount_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=150)*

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

### Device_GetRelativePerformance2_Response  {#Device_GetRelativePerformance2_Response data-text="Device_GetRelativePerformance2_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=194)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetRelativePerformance2_Response.relative_performance">
            <td><code>relative_performance</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetRelativePerformance_Response  {#Device_GetRelativePerformance_Response data-text="Device_GetRelativePerformance_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=181)*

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
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=64)*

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

### Device_SetMaximumOperatingPointLimit_Response  {#Device_SetMaximumOperatingPointLimit_Response data-text="Device_SetMaximumOperatingPointLimit_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=100)*

&lt;EMPTY&gt;

### Device_SetMinimumOperatingPointLimit_Response  {#Device_SetMinimumOperatingPointLimit_Response data-text="Device_SetMinimumOperatingPointLimit_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=83)*

&lt;EMPTY&gt;

### Device_SetOperatingPointLimits_Response  {#Device_SetOperatingPointLimits_Response data-text="Device_SetOperatingPointLimits_Response"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=137)*

&lt;EMPTY&gt;




## **UNIONS**

### Device_GetCurrentOperatingPointLimits_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetCurrentOperatingPointLimits_Result data-text="Device_GetCurrentOperatingPointLimits_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=144)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetCurrentOperatingPointLimits_Result.response">
<td><h3 id="Device_GetCurrentOperatingPointLimits_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetCurrentOperatingPointLimits_Response'>Device_GetCurrentOperatingPointLimits_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetCurrentOperatingPointLimits_Result.err">
<td><h3 id="Device_GetCurrentOperatingPointLimits_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetOperatingPointCount_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetOperatingPointCount_Result data-text="Device_GetOperatingPointCount_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=150)*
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

### Device_GetRelativePerformance2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetRelativePerformance2_Result data-text="Device_GetRelativePerformance2_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=194)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetRelativePerformance2_Result.response">
<td><h3 id="Device_GetRelativePerformance2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetRelativePerformance2_Response'>Device_GetRelativePerformance2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetRelativePerformance2_Result.err">
<td><h3 id="Device_GetRelativePerformance2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetRelativePerformance2_Result.framework_err">
<td><h3 id="Device_GetRelativePerformance2_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetRelativePerformance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetRelativePerformance_Result data-text="Device_GetRelativePerformance_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=181)*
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
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=64)*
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

### Device_SetMaximumOperatingPointLimit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetMaximumOperatingPointLimit_Result data-text="Device_SetMaximumOperatingPointLimit_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetMaximumOperatingPointLimit_Result.response">
<td><h3 id="Device_SetMaximumOperatingPointLimit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetMaximumOperatingPointLimit_Response'>Device_SetMaximumOperatingPointLimit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetMaximumOperatingPointLimit_Result.err">
<td><h3 id="Device_SetMaximumOperatingPointLimit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetMinimumOperatingPointLimit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetMinimumOperatingPointLimit_Result data-text="Device_SetMinimumOperatingPointLimit_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=83)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetMinimumOperatingPointLimit_Result.response">
<td><h3 id="Device_SetMinimumOperatingPointLimit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetMinimumOperatingPointLimit_Response'>Device_SetMinimumOperatingPointLimit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetMinimumOperatingPointLimit_Result.err">
<td><h3 id="Device_SetMinimumOperatingPointLimit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetOperatingPointLimits_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetOperatingPointLimits_Result data-text="Device_SetOperatingPointLimits_Result"}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=137)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetOperatingPointLimits_Result.response">
<td><h3 id="Device_SetOperatingPointLimits_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetOperatingPointLimits_Response'>Device_SetOperatingPointLimits_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetOperatingPointLimits_Result.err">
<td><h3 id="Device_SetOperatingPointLimits_Result.err" class="add-link hide-from-toc">2</h3></td>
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

*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=199)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.ctrl/ctrl.fidl;l=200">device</a></td>
            <td>
                <code>fuchsia.hardware.cpu.ctrl/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
