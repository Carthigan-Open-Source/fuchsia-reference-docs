<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=132)*

<p>Interface for manipulating a device in a devhost</p>


### Bind {#Controller.Bind}

<p>Attempt to bind the requested driver to this device. This should just be the name of the
shared object for the driver e.g. &quot;fvm.so&quot;. A full path can be specified but this is
deprecated.</p>


#### Request {#Controller.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#Controller.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Bind_Result'>Controller_Bind_Result</a></code>
            </td>
        </tr></table>

### ConfigureAutoSuspend {#Controller.ConfigureAutoSuspend}

<p>Configure autosuspend of device to this deepest sleep state.</p>


#### Request {#Controller.ConfigureAutoSuspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>requested_deepest_sleep_state</code></td>
            <td>
                <code><a class='link' href='#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>


#### Response {#Controller.ConfigureAutoSuspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetCurrentPerformanceState {#Controller.GetCurrentPerformanceState}

<p>Gets the current performance state of the device.
out_state is the state_id published via GetDevicePerformanceStates.
If the device is in non-working state, this will be the performance
state that the device will be in, after it is resumed.</p>


#### Request {#Controller.GetCurrentPerformanceState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetCurrentPerformanceState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetDeviceName {#Controller.GetDeviceName}

<p>Return the name of the device</p>


#### Request {#Controller.GetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetDeviceName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### GetDevicePerformanceStates {#Controller.GetDevicePerformanceStates}

<p>Gets the device performance states. Used by the system wide power manager
to manage power for this device.</p>


#### Request {#Controller.GetDevicePerformanceStates_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetDevicePerformanceStates_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>states</code></td>
            <td>
                <code>[20]</code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetDevicePowerCaps {#Controller.GetDevicePowerCaps}

<p>Gets the device power capabilities. Used by the system wide power manager
to manage power for this device.</p>


#### Request {#Controller.GetDevicePowerCaps_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetDevicePowerCaps_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_GetDevicePowerCaps_Result'>Controller_GetDevicePowerCaps_Result</a></code>
            </td>
        </tr></table>

### GetDriverLogFlags {#Controller.GetDriverLogFlags}

<p>Return the current logging flags for this device's driver</p>


#### Request {#Controller.GetDriverLogFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetDriverLogFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetDriverName {#Controller.GetDriverName}

<p>Return the name of the driver managing this the device</p>


#### Request {#Controller.GetDriverName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetDriverName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### GetEventHandle {#Controller.GetEventHandle}

<p>Get an event for monitoring device conditions (see <code>DEVICE_SIGNAL_*</code> constants)</p>


#### Request {#Controller.GetEventHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetEventHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;?</code>
            </td>
        </tr></table>

### GetPowerStateMapping {#Controller.GetPowerStateMapping}

<p>Get the mapping between system power states to device power states. Used by the system
wide power manager to manage power for this device.</p>


#### Request {#Controller.GetPowerStateMapping_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetPowerStateMapping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_GetPowerStateMapping_Result'>Controller_GetPowerStateMapping_Result</a></code>
            </td>
        </tr></table>

### GetTopologicalPath {#Controller.GetTopologicalPath}

<p>Return the topological path for this device</p>


#### Request {#Controller.GetTopologicalPath_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetTopologicalPath_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_GetTopologicalPath_Result'>Controller_GetTopologicalPath_Result</a></code>
            </td>
        </tr></table>

### Rebind {#Controller.Rebind}

<p>This api will unbind all the children of this device and bind the
requested driver. If the driver is empty, it will autobind.
The Rebind will not return until the bind completes. The name is the same as for the Bind
call.</p>


#### Request {#Controller.Rebind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#Controller.Rebind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Rebind_Result'>Controller_Rebind_Result</a></code>
            </td>
        </tr></table>

### Resume {#Controller.Resume}

<p>Transition this device from a sleep state to a working state.
out_power_state is the power state the device is currently in.
out_perf_state is the performance state the device is currently in.</p>
<p>Returns ZX_OK, if resume is successful. out_power_state will be DEVICE_POWER_STATE_D0
out_perf_state will be the performance state that was previously set(if any) or
DEVICE_PERFORMANCE_STATE_P0.</p>
<p>Returns error, if the device is unable to resume successfully or unable to resume
to a previously set performance state(if any).
If out_power_state is DEVICE_POWER_STATE_D0, out_perf_state will have the actual
performance state the device is in.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if auto-suspend is configured/the resume hook is not
provided by the driver. The out_power_state and out_perf_state do not mean anything
in this case.</p>


#### Request {#Controller.Resume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.Resume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_power_state</code></td>
            <td>
                <code><a class='link' href='#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr><tr>
            <td><code>out_perf_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### RunCompatibilityTests {#Controller.RunCompatibilityTests}

<p>Runs compatibility tests for the driver that binds to this device.
The <code>hook_wait_time</code> is the time that the driver expects to take for
each device hook in nanoseconds.
Returns whether the driver passed the compatibility check.</p>


#### Request {#Controller.RunCompatibilityTests_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hook_wait_time</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#Controller.RunCompatibilityTests_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ScheduleUnbind {#Controller.ScheduleUnbind}

<p>Disconnect this device and allow its parent to be bound again.
This may not complete before it returns.</p>


#### Request {#Controller.ScheduleUnbind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.ScheduleUnbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_ScheduleUnbind_Result'>Controller_ScheduleUnbind_Result</a></code>
            </td>
        </tr></table>

### SetDriverLogFlags {#Controller.SetDriverLogFlags}

<p>Set the logging flags for this device's driver.
Each set bit in <code>clear_flags</code> will be cleared in the log flags state.
Each set bit in <code>set_flags</code> will then be set in the log flags state.</p>


#### Request {#Controller.SetDriverLogFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clear_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>set_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Controller.SetDriverLogFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetPerformanceState {#Controller.SetPerformanceState}

<p>Set the performance state of this device to the requested performance state. This is only
called for the current device and none of the descendants are aware of the state
transition.
Returns ZX_OK if the device is not in working state. When the device resumes
from the non working state, it resumes to the requested performance state. out_state will
be same as the requested state. If the device fails to resume to the performance state
that was set, the resume will fail with an error.
Returns ZX_OK, if the device is in a working state and the performance state is changed to
requested_state successfully. out_state will be same as requested_state.
Returns error status, if switching to the requested_state was unsuccessful. out_state
is the state that the device is currently in.</p>


#### Request {#Controller.SetPerformanceState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Controller.SetPerformanceState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Suspend {#Controller.Suspend}

<p>Transition this device from a working to a sleep state or from a sleep state to a deeper sleep
state.
On success, the out_state is same as requested_state.
On failure, the out_state is the state the device is currently in.</p>


#### Request {#Controller.Suspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code><a class='link' href='#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Suspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_state</code></td>
            <td>
                <code><a class='link' href='#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>

### UnbindChildren {#Controller.UnbindChildren}

<p>This api will unbind all the children of this device synchronously.
This will avoid watching for device removal by the clients.</p>


#### Request {#Controller.UnbindChildren_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.UnbindChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_UnbindChildren_Result'>Controller_UnbindChildren_Result</a></code>
            </td>
        </tr></table>

### UpdatePowerStateMapping {#Controller.UpdatePowerStateMapping}

<p>Updates the mapping between system power states to device power states. Used by the system
wide power manager to manage power for this device</p>


#### Request {#Controller.UpdatePowerStateMapping_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mapping</code></td>
            <td>
                <code>[7]</code>
            </td>
        </tr></table>


#### Response {#Controller.UpdatePowerStateMapping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_UpdatePowerStateMapping_Result'>Controller_UpdatePowerStateMapping_Result</a></code>
            </td>
        </tr></table>

## NameProvider {#NameProvider}
*Defined in [fuchsia.device/name-provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=16)*

<p>Interface for getting device names.</p>


### GetDeviceName {#NameProvider.GetDeviceName}

<p>Return the name of this Fuchsia device.</p>


#### Request {#NameProvider.GetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NameProvider.GetDeviceName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NameProvider_GetDeviceName_Result'>NameProvider_GetDeviceName_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Controller_Bind_Response  {#Controller_Bind_Response data-text="Controller_Bind_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=138)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_GetDevicePowerCaps_Response  {#Controller_GetDevicePowerCaps_Response data-text="Controller_GetDevicePowerCaps_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=204)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_GetDevicePowerCaps_Response.dpstates">
            <td><code>dpstates</code></td>
            <td>
                <code>[5]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_GetPowerStateMapping_Response  {#Controller_GetPowerStateMapping_Response data-text="Controller_GetPowerStateMapping_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=232)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_GetPowerStateMapping_Response.mapping">
            <td><code>mapping</code></td>
            <td>
                <code>[7]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_GetTopologicalPath_Response  {#Controller_GetTopologicalPath_Response data-text="Controller_GetTopologicalPath_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=167)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_GetTopologicalPath_Response.path">
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_Rebind_Response  {#Controller_Rebind_Response data-text="Controller_Rebind_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=146)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_ScheduleUnbind_Response  {#Controller_ScheduleUnbind_Response data-text="Controller_ScheduleUnbind_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=154)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_UnbindChildren_Response  {#Controller_UnbindChildren_Response data-text="Controller_UnbindChildren_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=150)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_UpdatePowerStateMapping_Response  {#Controller_UpdatePowerStateMapping_Response data-text="Controller_UpdatePowerStateMapping_Response"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=228)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DevicePerformanceStateInfo  {#DevicePerformanceStateInfo data-text="DevicePerformanceStateInfo"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=108)*

<p>Performance state info for a device. A performance state is relevant only
when the device is in non-sleeping working device power state.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DevicePerformanceStateInfo.state_id">
            <td><code>state_id</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DevicePerformanceStateInfo.restore_latency">
            <td><code>restore_latency</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Restore time for coming out of this state to fully working performance state.</p>

</td>
            <td>No default</td>
        </tr><tr id="DevicePerformanceStateInfo.is_supported">
            <td><code>is_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is this state supported?</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DevicePowerStateInfo  {#DevicePowerStateInfo data-text="DevicePowerStateInfo"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=90)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DevicePowerStateInfo.state_id">
            <td><code>state_id</code></td>
            <td>
                <code><a class='link' href='#DevicePowerState'>DevicePowerState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DevicePowerStateInfo.is_supported">
            <td><code>is_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is this state supported?</p>

</td>
            <td>No default</td>
        </tr><tr id="DevicePowerStateInfo.restore_latency">
            <td><code>restore_latency</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Restore time for coming out of this state to working D0 state.</p>

</td>
            <td>No default</td>
        </tr><tr id="DevicePowerStateInfo.wakeup_capable">
            <td><code>wakeup_capable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is this device wakeup_capable?</p>

</td>
            <td>No default</td>
        </tr><tr id="DevicePowerStateInfo.system_wake_state">
            <td><code>system_wake_state</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Deepest system system sleep state that the device can wake the system from.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### NameProvider_GetDeviceName_Response  {#NameProvider_GetDeviceName_Response data-text="NameProvider_GetDeviceName_Response"}
*Defined in [fuchsia.device/name-provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NameProvider_GetDeviceName_Response.name">
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SystemPowerStateInfo  {#SystemPowerStateInfo data-text="SystemPowerStateInfo"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=118)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SystemPowerStateInfo.suspend_flag">
            <td><code>suspend_flag</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SystemPowerStateInfo.wakeup_enable">
            <td><code>wakeup_enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Should wakeup be enabled from this system state?</p>

</td>
            <td>No default</td>
        </tr><tr id="SystemPowerStateInfo.dev_state">
            <td><code>dev_state</code></td>
            <td>
                <code><a class='link' href='#DevicePowerState'>DevicePowerState</a></code>
            </td>
            <td><p>Device power state that the device should be in, for this system power state.</p>

</td>
            <td>No default</td>
        </tr><tr id="SystemPowerStateInfo.performance_state">
            <td><code>performance_state</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Performance state that the device should be in, for this system power state.
Only applicable, if the dev_state is a working state (DEVICE_POWER_STATE_D0).</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### DevicePowerState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DevicePowerState}
Type: <code>uint8</code>

*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=42)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DevicePowerState.DEVICE_POWER_STATE_D0">
            <td><code>DEVICE_POWER_STATE_D0</code></td>
            <td><code>0</code></td>
            <td><p>Mandatory Working state. Device is fully functional, can take I/O,
issue interrrupts. This state is mandatory for all devices
The device enters into this state by default, when powered on.</p>

</td>
        </tr><tr id="DevicePowerState.DEVICE_POWER_STATE_D1">
            <td><code>DEVICE_POWER_STATE_D1</code></td>
            <td><code>1</code></td>
            <td><p>[OPTIONAL] Device is not working when in this state. It cannot process
I/O nor issue interrupts, unless it is armed for some special interrupts
that can wake up the system/device. When in this state, the restore time
of getting back to working state is less than other low-power states
Power savings in this state are lesser than other low power states.
Device may retain some hardware context and full initialization
may not be needed when resuming from this state.</p>

</td>
        </tr><tr id="DevicePowerState.DEVICE_POWER_STATE_D2">
            <td><code>DEVICE_POWER_STATE_D2</code></td>
            <td><code>2</code></td>
            <td><p>[OPTIONAL] Device is not working when in this state. It cannot process
I/O nor issue interrupts, unless it is armed for some special interrupts
that can wake up the system/device. When in this state, the restore time
of getting back to working state is more than DEVICE_POWER_STATE_D1 and
less than restore time of getting back from DEVICE_POWER_STATE_D3HOT,
DEVICE_POWER_STATE_D3COLD. Power savings in this state are lesser
than DEVICE_POWER_STATE_D3COLD, DEVICE_POWER_STATE_D3HOT.
Device may retain some hardware context and full initialization
may not be needed when resuming from this state.</p>

</td>
        </tr><tr id="DevicePowerState.DEVICE_POWER_STATE_D3HOT">
            <td><code>DEVICE_POWER_STATE_D3HOT</code></td>
            <td><code>3</code></td>
            <td><p>[OPTIONAL] Device is not working when in this state. It cannot process
I/O nor issue interrupts, unless it is armed for some special interrupts
that can wake up the system/device. When in this state, the restore time
of getting back to working state is more than DEVICE_POWER_STATE_D1,
DEVICE_POWER_STATE_D3HOT and less than restore time of getting back from
DEVICE_POWER_STATE_D3COLD. Power savings in this state are lesser
than DEVICE_POWER_STATE_D3COLD. Device has no context and full initialization
by the device driver when resuming from this state.
Although the device is completely off, it is still powered on and is enumerable.</p>

</td>
        </tr><tr id="DevicePowerState.DEVICE_POWER_STATE_D3COLD">
            <td><code>DEVICE_POWER_STATE_D3COLD</code></td>
            <td><code>4</code></td>
            <td><p>[MANDATORY] Device is not working when in this state. It cannot process
I/O nor issue interrupts, unless it is armed for some special interrupts
that can wake up the system/device. When in this state, the restore time
of getting back to working state is more than all other low power states.
Power savings are more compared to all other low-power states.
Device has no context and full initialization by the device driver when
resuming from this state. In this state, the power to this device is turned off.
Device may be powered by other auxiliary supplies to support wake capability.</p>

</td>
        </tr></table>





## **UNIONS**

### Controller_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_Bind_Result data-text="Controller_Bind_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=138)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_Bind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Bind_Response'>Controller_Bind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Bind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_GetDevicePowerCaps_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetDevicePowerCaps_Result data-text="Controller_GetDevicePowerCaps_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=204)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_GetDevicePowerCaps_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetDevicePowerCaps_Response'>Controller_GetDevicePowerCaps_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_GetDevicePowerCaps_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_GetPowerStateMapping_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetPowerStateMapping_Result data-text="Controller_GetPowerStateMapping_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=232)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_GetPowerStateMapping_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetPowerStateMapping_Response'>Controller_GetPowerStateMapping_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_GetPowerStateMapping_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_GetTopologicalPath_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetTopologicalPath_Result data-text="Controller_GetTopologicalPath_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=167)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_GetTopologicalPath_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetTopologicalPath_Response'>Controller_GetTopologicalPath_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_GetTopologicalPath_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_Rebind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_Rebind_Result data-text="Controller_Rebind_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=146)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_Rebind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Rebind_Response'>Controller_Rebind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Rebind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_ScheduleUnbind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_ScheduleUnbind_Result data-text="Controller_ScheduleUnbind_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=154)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_ScheduleUnbind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ScheduleUnbind_Response'>Controller_ScheduleUnbind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_ScheduleUnbind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_UnbindChildren_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_UnbindChildren_Result data-text="Controller_UnbindChildren_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=150)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_UnbindChildren_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_UnbindChildren_Response'>Controller_UnbindChildren_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_UnbindChildren_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_UpdatePowerStateMapping_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_UpdatePowerStateMapping_Result data-text="Controller_UpdatePowerStateMapping_Result"}
*Defined in [fuchsia.device/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=228)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_UpdatePowerStateMapping_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_UpdatePowerStateMapping_Response'>Controller_UpdatePowerStateMapping_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_UpdatePowerStateMapping_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### NameProvider_GetDeviceName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#NameProvider_GetDeviceName_Result data-text="NameProvider_GetDeviceName_Result"}
*Defined in [fuchsia.device/name-provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NameProvider_GetDeviceName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NameProvider_GetDeviceName_Response'>NameProvider_GetDeviceName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NameProvider_GetDeviceName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="DEFAULT_DEVICE_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=8">DEFAULT_DEVICE_NAME</a></td>
            <td><code>fuchsia</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    <tr id="DEVICE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/name-provider.fidl;l=12">DEVICE_NAME_MAX</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a device name (without a null byte), based on
HOST_NAME_MAX as defined by &lt;limits.h&gt;.</p>

</td>
        </tr>
    <tr id="DEVICE_PERFORMANCE_STATE_P0">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=87">DEVICE_PERFORMANCE_STATE_P0</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>[MANDATORY] Default performance state when the device is in DEVICE_POWER_STATE_D0</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=37">DEVICE_SIGNAL_ERROR</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#DEVICE_SIGNAL_ERROR'>DEVICE_SIGNAL_ERROR</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on a device event handle if the device has encountered an error.
This is primarily used by the PTY support.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_HANGUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=40">DEVICE_SIGNAL_HANGUP</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#DEVICE_SIGNAL_HANGUP'>DEVICE_SIGNAL_HANGUP</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on a device event handle if the device has been disconnected.
This is primarily used by the PTY support.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_OOB">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=31">DEVICE_SIGNAL_OOB</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#DEVICE_SIGNAL_OOB'>DEVICE_SIGNAL_OOB</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on a device event handle if the device has some out-of-band
mechanism that needs attention.
This is primarily used by the PTY support.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_READABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=27">DEVICE_SIGNAL_READABLE</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#DEVICE_SIGNAL_READABLE'>DEVICE_SIGNAL_READABLE</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on a device event handle if the device's read() method
will return data.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_WRITABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=34">DEVICE_SIGNAL_WRITABLE</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#DEVICE_SIGNAL_WRITABLE'>DEVICE_SIGNAL_WRITABLE</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on a device event handle if the device's write() method
will accept data.</p>

</td>
        </tr>
    <tr id="MAX_DEVICE_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=11">MAX_DEVICE_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maxmium length for a device name</p>

</td>
        </tr>
    <tr id="MAX_DEVICE_PATH_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=13">MAX_DEVICE_PATH_LEN</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length of a device path</p>

</td>
        </tr>
    <tr id="MAX_DEVICE_PERFORMANCE_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=22">MAX_DEVICE_PERFORMANCE_STATES</a></td>
            <td>
                    <code>20</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_DEVICE_POWER_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=20">MAX_DEVICE_POWER_STATES</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum device power states. In future this should account
for performance states.</p>

</td>
        </tr>
    <tr id="MAX_DRIVER_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=15">MAX_DRIVER_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maxmium length for a driver name</p>

</td>
        </tr>
    <tr id="MAX_DRIVER_PATH_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=17">MAX_DRIVER_PATH_LEN</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length for a driver path</p>

</td>
        </tr>
    <tr id="MIN_DEVICE_PERFORMANCE_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=23">MIN_DEVICE_PERFORMANCE_STATES</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MIN_DEVICE_POWER_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device/controller.fidl;l=21">MIN_DEVICE_POWER_STATES</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



