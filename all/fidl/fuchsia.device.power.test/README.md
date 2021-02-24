[TOC]

# fuchsia.device.power.test


## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=21)*


### AddDeviceWithPowerArgs {#fuchsia.device.power.test/TestDevice.AddDeviceWithPowerArgs}

<p>Add Test Device with some powerargs</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerStateInfo'>DevicePowerStateInfo</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>perf_state_info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePerformanceStateInfo'>DevicePerformanceStateInfo</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>make_visible</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddDeviceWithPowerArgs_Result'>TestDevice_AddDeviceWithPowerArgs_Result</a></code>
            </td>
        </tr></table>

### GetCurrentDeviceAutoSuspendConfig {#fuchsia.device.power.test/TestDevice.GetCurrentDeviceAutoSuspendConfig}

<p>Get current auto suspend status and deepest_sleep_state</p>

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
                <code><a class='link' href='#TestDevice_GetCurrentDeviceAutoSuspendConfig_Result'>TestDevice_GetCurrentDeviceAutoSuspendConfig_Result</a></code>
            </td>
        </tr></table>

### GetCurrentDevicePowerState {#fuchsia.device.power.test/TestDevice.GetCurrentDevicePowerState}

<p>Get current power state of the device</p>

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
                <code><a class='link' href='#TestDevice_GetCurrentDevicePowerState_Result'>TestDevice_GetCurrentDevicePowerState_Result</a></code>
            </td>
        </tr></table>

### GetCurrentSuspendReason {#fuchsia.device.power.test/TestDevice.GetCurrentSuspendReason}

<p>Get the suspend reason of the last suspend call</p>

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
                <code><a class='link' href='#TestDevice_GetCurrentSuspendReason_Result'>TestDevice_GetCurrentSuspendReason_Result</a></code>
            </td>
        </tr></table>

### GetSuspendCompletionEvent {#fuchsia.device.power.test/TestDevice.GetSuspendCompletionEvent}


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
                <code><a class='link' href='#TestDevice_GetSuspendCompletionEvent_Result'>TestDevice_GetSuspendCompletionEvent_Result</a></code>
            </td>
        </tr></table>

### SetTestStatusInfo {#fuchsia.device.power.test/TestDevice.SetTestStatusInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_info</code></td>
            <td>
                <code><a class='link' href='#TestStatusInfo'>TestStatusInfo</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_SetTestStatusInfo_Result'>TestDevice_SetTestStatusInfo_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_AddDeviceWithPowerArgs_Response {#TestDevice_AddDeviceWithPowerArgs_Response}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_GetCurrentDeviceAutoSuspendConfig_Response {#TestDevice_GetCurrentDeviceAutoSuspendConfig_Response}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetCurrentDeviceAutoSuspendConfig_Response.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestDevice_GetCurrentDeviceAutoSuspendConfig_Response.deepest_sleep_state">
            <td><code>deepest_sleep_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_GetCurrentDevicePowerState_Response {#TestDevice_GetCurrentDevicePowerState_Response}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetCurrentDevicePowerState_Response.cur_state">
            <td><code>cur_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_GetCurrentSuspendReason_Response {#TestDevice_GetCurrentSuspendReason_Response}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetCurrentSuspendReason_Response.cur_suspend_reason">
            <td><code>cur_suspend_reason</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_GetSuspendCompletionEvent_Response {#TestDevice_GetSuspendCompletionEvent_Response}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetSuspendCompletionEvent_Response.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_SetTestStatusInfo_Response {#TestDevice_SetTestStatusInfo_Response}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestStatusInfo {#TestStatusInfo}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestStatusInfo.suspend_status">
            <td><code>suspend_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Driver will respond to suspend hook with this status.</p>
</td>
            <td>No default</td>
        </tr><tr id="TestStatusInfo.resume_status">
            <td><code>resume_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Driver will respond to resume hook with this status.</p>
</td>
            <td>No default</td>
        </tr><tr id="TestStatusInfo.out_power_state">
            <td><code>out_power_state</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>This is the out_power_state we want as a reply.</p>
</td>
            <td>No default</td>
        </tr><tr id="TestStatusInfo.out_performance_state">
            <td><code>out_performance_state</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>This is the out_perf_state we want as a reply.</p>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TestDevice_AddDeviceWithPowerArgs_Result {#TestDevice_AddDeviceWithPowerArgs_Result}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=24)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_AddDeviceWithPowerArgs_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddDeviceWithPowerArgs_Response'>TestDevice_AddDeviceWithPowerArgs_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_AddDeviceWithPowerArgs_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_GetCurrentDeviceAutoSuspendConfig_Result {#TestDevice_GetCurrentDeviceAutoSuspendConfig_Result}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetCurrentDeviceAutoSuspendConfig_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetCurrentDeviceAutoSuspendConfig_Response'>TestDevice_GetCurrentDeviceAutoSuspendConfig_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetCurrentDeviceAutoSuspendConfig_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_GetCurrentDevicePowerState_Result {#TestDevice_GetCurrentDevicePowerState_Result}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=26)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetCurrentDevicePowerState_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetCurrentDevicePowerState_Response'>TestDevice_GetCurrentDevicePowerState_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetCurrentDevicePowerState_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_GetCurrentSuspendReason_Result {#TestDevice_GetCurrentSuspendReason_Result}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetCurrentSuspendReason_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetCurrentSuspendReason_Response'>TestDevice_GetCurrentSuspendReason_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetCurrentSuspendReason_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_GetSuspendCompletionEvent_Result {#TestDevice_GetSuspendCompletionEvent_Result}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=34)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetSuspendCompletionEvent_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetSuspendCompletionEvent_Response'>TestDevice_GetSuspendCompletionEvent_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetSuspendCompletionEvent_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_SetTestStatusInfo_Result {#TestDevice_SetTestStatusInfo_Result}
*Defined in [fuchsia.device.power.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-power/test.fidl;l=32)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_SetTestStatusInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_SetTestStatusInfo_Response'>TestDevice_SetTestStatusInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_SetTestStatusInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







