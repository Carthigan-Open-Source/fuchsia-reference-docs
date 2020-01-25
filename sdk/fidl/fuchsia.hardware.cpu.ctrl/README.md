[TOC]

# fuchsia.hardware.cpu.ctrl


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#24)*


### GetPerformanceStateInfo {#GetPerformanceStateInfo}

<p>Returns information about a given performance state for this performance
domain.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetPerformanceStateInfo_Result'>Device_GetPerformanceStateInfo_Result</a></code>
            </td>
        </tr></table>

### GetNumLogicalCores {#GetNumLogicalCores}

<p>Returns the number of logical cores contained within this performance
domain.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetLogicalCoreId {#GetLogicalCoreId}

<p>Returns a global system-wide core ID for the nth core in this
performance domain. <code>index</code> must be a value in the range [0, n) where
n is the value returned by GetNumLogicalCores().</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#27)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>state</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetPerformanceStateInfo_Response {#Device_GetPerformanceStateInfo_Response}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#27)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#CpuPerformanceStateInfo'>CpuPerformanceStateInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#27)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetPerformanceStateInfo_Result'>Device_GetPerformanceStateInfo_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#31)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#36)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#36)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CpuPerformanceStateInfo {#CpuPerformanceStateInfo}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#16)*



<p>A collection of some basic information for a given performance state.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>frequency_hz</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Frequency the core is operating at in hertz.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>voltage_uv</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_GetPerformanceStateInfo_Result {#Device_GetPerformanceStateInfo_Result}
*Defined in [fuchsia.hardware.cpu.ctrl/ctrl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#27)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPerformanceStateInfo_Response'>Device_GetPerformanceStateInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="FREQUENCY_UNKNOWN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#12">FREQUENCY_UNKNOWN</a></td>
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
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-cpu-ctrl/ctrl.fidl#13">VOLTAGE_UNKNOWN</a></td>
            <td>
                    <code>-1</code>
                </td>
                <td><code>int64</code></td>
            <td></td>
        </tr>
    
</table>



