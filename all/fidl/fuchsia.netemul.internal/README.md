<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.netemul.internal



## **PROTOCOLS**

## NetworkDeviceInstance {#NetworkDeviceInstance}
*Defined in [fuchsia.netemul.internal/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul/lib/fidl/internal.fidl;l=16)*

<p>A Network Device instance which also implements <code>fuchsia.device/Controller</code>.</p>
<p>Netemul's network devices implement this protocol instead of just
<code>fuchsia.hardware.network/DeviceInstance</code> as network devices are backed
by network-tun, which does not provide <code>fuchsia.device/Controller</code>.
We provide a fake implementation so netemul-backed devfs looks similar to
the real one. Note, clients expect that both the device-specific protocol
and <code>fuchsia.device/Controller</code> are served on the same channel.</p>


### Bind {#NetworkDeviceInstance.Bind}

<p>Attempt to bind the requested driver to this device. This should just be the name of the
shared object for the driver e.g. &quot;fvm.so&quot;. A full path can be specified but this is
deprecated.</p>


#### Request {#NetworkDeviceInstance.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_Bind_Result'>Controller_Bind_Result</a></code>
            </td>
        </tr></table>

### ConfigureAutoSuspend {#NetworkDeviceInstance.ConfigureAutoSuspend}

<p>Configure autosuspend of device to this deepest sleep state.</p>


#### Request {#NetworkDeviceInstance.ConfigureAutoSuspend_Request}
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
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.ConfigureAutoSuspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetCurrentPerformanceState {#NetworkDeviceInstance.GetCurrentPerformanceState}

<p>Gets the current performance state of the device.
out_state is the state_id published via GetDevicePerformanceStates.
If the device is in non-working state, this will be the performance
state that the device will be in, after it is resumed.</p>


#### Request {#NetworkDeviceInstance.GetCurrentPerformanceState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetCurrentPerformanceState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetDevice {#NetworkDeviceInstance.GetDevice}

<p>Connects to the <a class='link' href='#Device'>Device</a> implementation.</p>
<ul>
<li>request <code>device</code> device handle.</li>
</ul>


#### Request {#NetworkDeviceInstance.GetDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



### GetDeviceName {#NetworkDeviceInstance.GetDeviceName}

<p>Return the name of the device</p>


#### Request {#NetworkDeviceInstance.GetDeviceName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetDeviceName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### GetDevicePerformanceStates {#NetworkDeviceInstance.GetDevicePerformanceStates}

<p>Gets the device performance states. Used by the system wide power manager
to manage power for this device.</p>


#### Request {#NetworkDeviceInstance.GetDevicePerformanceStates_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetDevicePerformanceStates_Response}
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

### GetDevicePowerCaps {#NetworkDeviceInstance.GetDevicePowerCaps}

<p>Gets the device power capabilities. Used by the system wide power manager
to manage power for this device.</p>


#### Request {#NetworkDeviceInstance.GetDevicePowerCaps_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetDevicePowerCaps_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_GetDevicePowerCaps_Result'>Controller_GetDevicePowerCaps_Result</a></code>
            </td>
        </tr></table>

### GetDriverLogFlags {#NetworkDeviceInstance.GetDriverLogFlags}

<p>Return the current logging flags for this device's driver</p>


#### Request {#NetworkDeviceInstance.GetDriverLogFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetDriverLogFlags_Response}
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

### GetDriverName {#NetworkDeviceInstance.GetDriverName}

<p>Return the name of the driver managing this the device</p>


#### Request {#NetworkDeviceInstance.GetDriverName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetDriverName_Response}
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

### GetEventHandle {#NetworkDeviceInstance.GetEventHandle}

<p>Get an event for monitoring device conditions (see <code>DEVICE_SIGNAL_*</code> constants)</p>


#### Request {#NetworkDeviceInstance.GetEventHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetEventHandle_Response}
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

### GetPowerStateMapping {#NetworkDeviceInstance.GetPowerStateMapping}

<p>Get the mapping between system power states to device power states. Used by the system
wide power manager to manage power for this device.</p>


#### Request {#NetworkDeviceInstance.GetPowerStateMapping_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetPowerStateMapping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_GetPowerStateMapping_Result'>Controller_GetPowerStateMapping_Result</a></code>
            </td>
        </tr></table>

### GetTopologicalPath {#NetworkDeviceInstance.GetTopologicalPath}

<p>Return the topological path for this device</p>


#### Request {#NetworkDeviceInstance.GetTopologicalPath_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.GetTopologicalPath_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_GetTopologicalPath_Result'>Controller_GetTopologicalPath_Result</a></code>
            </td>
        </tr></table>

### Rebind {#NetworkDeviceInstance.Rebind}

<p>This api will unbind all the children of this device and bind the
requested driver. If the driver is empty, it will autobind.
The Rebind will not return until the bind completes. The name is the same as for the Bind
call.</p>


#### Request {#NetworkDeviceInstance.Rebind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.Rebind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_Rebind_Result'>Controller_Rebind_Result</a></code>
            </td>
        </tr></table>

### Resume {#NetworkDeviceInstance.Resume}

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


#### Request {#NetworkDeviceInstance.Resume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.Resume_Response}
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
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr><tr>
            <td><code>out_perf_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### RunCompatibilityTests {#NetworkDeviceInstance.RunCompatibilityTests}

<p>Runs compatibility tests for the driver that binds to this device.
The <code>hook_wait_time</code> is the time that the driver expects to take for
each device hook in nanoseconds.
Returns whether the driver passed the compatibility check.</p>


#### Request {#NetworkDeviceInstance.RunCompatibilityTests_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hook_wait_time</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.RunCompatibilityTests_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ScheduleUnbind {#NetworkDeviceInstance.ScheduleUnbind}

<p>Disconnect this device and allow its parent to be bound again.
This may not complete before it returns.</p>


#### Request {#NetworkDeviceInstance.ScheduleUnbind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.ScheduleUnbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_ScheduleUnbind_Result'>Controller_ScheduleUnbind_Result</a></code>
            </td>
        </tr></table>

### SetDriverLogFlags {#NetworkDeviceInstance.SetDriverLogFlags}

<p>Set the logging flags for this device's driver.
Each set bit in <code>clear_flags</code> will be cleared in the log flags state.
Each set bit in <code>set_flags</code> will then be set in the log flags state.</p>


#### Request {#NetworkDeviceInstance.SetDriverLogFlags_Request}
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


#### Response {#NetworkDeviceInstance.SetDriverLogFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetPerformanceState {#NetworkDeviceInstance.SetPerformanceState}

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


#### Request {#NetworkDeviceInstance.SetPerformanceState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.SetPerformanceState_Response}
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

### Suspend {#NetworkDeviceInstance.Suspend}

<p>Transition this device from a working to a sleep state or from a sleep state to a deeper sleep
state.
On success, the out_state is same as requested_state.
On failure, the out_state is the state the device is currently in.</p>


#### Request {#NetworkDeviceInstance.Suspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.Suspend_Response}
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
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>

### UnbindChildren {#NetworkDeviceInstance.UnbindChildren}

<p>This api will unbind all the children of this device synchronously.
This will avoid watching for device removal by the clients.</p>


#### Request {#NetworkDeviceInstance.UnbindChildren_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NetworkDeviceInstance.UnbindChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_UnbindChildren_Result'>Controller_UnbindChildren_Result</a></code>
            </td>
        </tr></table>

### UpdatePowerStateMapping {#NetworkDeviceInstance.UpdatePowerStateMapping}

<p>Updates the mapping between system power states to device power states. Used by the system
wide power manager to manage power for this device</p>


#### Request {#NetworkDeviceInstance.UpdatePowerStateMapping_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mapping</code></td>
            <td>
                <code>[7]</code>
            </td>
        </tr></table>


#### Response {#NetworkDeviceInstance.UpdatePowerStateMapping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_UpdatePowerStateMapping_Result'>Controller_UpdatePowerStateMapping_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**













