[TOC]

# fuchsia.device.manager


## **PROTOCOLS**

## Administrator {#Administrator}
*Defined in [fuchsia.device.manager/administrator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=21)*

<p>Provides administration services for the device manager service and the device tree it controls.</p>

### Suspend {#Administrator.Suspend}

<p>Ask all devices to enter the suspend state indicated by <code>flags</code>. Flags should be some
combination of <code>DEVICE_SUSPEND_FLAG_*</code> from the DDK.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterSystemStorageForShutdown {#Administrator.UnregisterSystemStorageForShutdown}

<p>This is a temporary API until DriverManager can ensure that base drivers
will be shut down automatically before fshost exits. This will happen
once drivers-as-components is implemented.
In the meantime, this API should only be called by fshost, and it must
be called before fshost exits. This function iterates over the devices
and suspends any device whose driver lives in storage. This API must be
called by fshost before it shuts down. Otherwise the devices that live
in storage may page fault as it access memory that should be provided by
the exited fshost. This function will not return until the devices are
suspended. If there are no devices that live in storage, this function
will immediatetly return.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## BindDebugger {#BindDebugger}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=324)*

<p>Protocol for getting the information needed to debug bind programs from the devcoordinator.</p>

### GetBindRules {#BindDebugger.GetBindRules}

<p>Returns the bind program of the given driver.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path.
ZX_ERR_BUFFER_TOO_SMALL indicates that the driver's bind program is longer than the
maximum number of instructions (BIND_PROGRAM_INSTRUCTIONS_MAX).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BindDebugger_GetBindRules_Result'>BindDebugger_GetBindRules_Result</a></code>
            </td>
        </tr></table>

### GetDeviceProperties {#BindDebugger.GetDeviceProperties}

<p>Returns the list of properties of the given device.
ZX_ERR_NOT_FOUND indicates that there is no device matching the given path.
ZX_ERR_BAD_PATH indicates that the given path is not valid.
ZX_ERR_BUFFER_TOO_SMALL indicates either that the given path is too long,
or that the device has more than the maximum number of properties (PROPERTIES_MAX).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BindDebugger_GetDeviceProperties_Result'>BindDebugger_GetDeviceProperties_Result</a></code>
            </td>
        </tr></table>

## Coordinator {#Coordinator}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=244)*

<p>Interface for the devices in devhosts to coordinate with the devcoordinator.</p>

### AddCompositeDevice {#Coordinator.AddCompositeDevice}

<p>Adds the given composite device.  This causes the devcoordinator to try to match the
fragments against the existing device tree, and to monitor all new device additions
in order to find the fragments as they are created.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[31]</code>
            </td>
        </tr><tr>
            <td><code>comp_desc</code></td>
            <td>
                <code><a class='link' href='#CompositeDeviceDescriptor'>CompositeDeviceDescriptor</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_AddCompositeDevice_Result'>Coordinator_AddCompositeDevice_Result</a></code>
            </td>
        </tr></table>

### AddDevice {#Coordinator.AddDevice}

<p>Record the addition of a new device that can be communicated with via <code>rpc</code>.
For binding purposes, it is has properties <code>props</code>. <code>name</code> and <code>driver_path</code>
are informational and used for debugging.  The device will have <code>protocol_id</code>
as its primary protocol id.  <code>args</code> should only be used for shadowed devices,
and will be forwarded to the shadow device. <code>client_remote</code>, if present,
will be passed to the device as an open connection for the client.
On success, the returned <code>local_device_id</code> is the identifier assigned by devmgr.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>coordinator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Coordinator'>Coordinator</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>device_controller</code></td>
            <td>
                <code><a class='link' href='#DeviceController'>DeviceController</a></code>
            </td>
        </tr><tr>
            <td><code>property_list</code></td>
            <td>
                <code><a class='link' href='#DevicePropertyList'>DevicePropertyList</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[31]</code>
            </td>
        </tr><tr>
            <td><code>protocol_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]?</code>
            </td>
        </tr><tr>
            <td><code>args</code></td>
            <td>
                <code>string[1024]?</code>
            </td>
        </tr><tr>
            <td><code>device_add_config</code></td>
            <td>
                <code><a class='link' href='#AddDeviceConfig'>AddDeviceConfig</a></code>
            </td>
        </tr><tr>
            <td><code>has_init</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>inspect</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>client_remote</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_AddDevice_Result'>Coordinator_AddDevice_Result</a></code>
            </td>
        </tr></table>

### AddMetadata {#Coordinator.AddMetadata}

<p>Add metadata blob associated with this device and the given key.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_AddMetadata_Result'>Coordinator_AddMetadata_Result</a></code>
            </td>
        </tr></table>

### BindDevice {#Coordinator.BindDevice}

<p>Attempt to bind a driver against this device.  If <code>driver_path</code> is null,
this will initiate the driver matching algorithm.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_BindDevice_Result'>Coordinator_BindDevice_Result</a></code>
            </td>
        </tr></table>

### GetMetadata {#Coordinator.GetMetadata}

<p>Retrieve the metadata blob associated with this device and the given key.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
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
                <code><a class='link' href='#Coordinator_GetMetadata_Result'>Coordinator_GetMetadata_Result</a></code>
            </td>
        </tr></table>

### GetMetadataSize {#Coordinator.GetMetadataSize}

<p>Retrieve the metadata size associated with this device and the given key.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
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
                <code><a class='link' href='#Coordinator_GetMetadataSize_Result'>Coordinator_GetMetadataSize_Result</a></code>
            </td>
        </tr></table>

### GetTopologicalPath {#Coordinator.GetTopologicalPath}

<p>Returns the topological path of this device.</p>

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
                <code><a class='link' href='#Coordinator_GetTopologicalPath_Result'>Coordinator_GetTopologicalPath_Result</a></code>
            </td>
        </tr></table>

### LoadFirmware {#Coordinator.LoadFirmware}

<p>Requests that the firmware at the given path be loaded and returned.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>fw_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_LoadFirmware_Result'>Coordinator_LoadFirmware_Result</a></code>
            </td>
        </tr></table>

### MakeVisible {#Coordinator.MakeVisible}

<p>Mark this device as visible.</p>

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
                <code><a class='link' href='#Coordinator_MakeVisible_Result'>Coordinator_MakeVisible_Result</a></code>
            </td>
        </tr></table>

### PublishMetadata {#Coordinator.PublishMetadata}

<p>Behaves like AddMetadata, but instead of associating it with the
requesting device, associates it with the device at <code>device_path</code>.  If
the device at <code>device_path</code> is not a child of the requesting device AND
the requesting device is not running in the sys devhost, then this will
fail.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>key</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_PublishMetadata_Result'>Coordinator_PublishMetadata_Result</a></code>
            </td>
        </tr></table>

### RunCompatibilityTests {#Coordinator.RunCompatibilityTests}

<p>Run Compatibility tests for the driver that binds to this device.
The hook_wait_time is the time that the driver expects to take for
each device hook in nanoseconds.
Returns whether the compatibility tests started, and does not convey
anything about the status of the test.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hook_wait_time</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Coordinator_RunCompatibilityTests_Result'>Coordinator_RunCompatibilityTests_Result</a></code>
            </td>
        </tr></table>

### ScheduleRemove {#Coordinator.ScheduleRemove}

<p>Requests the devcoordinator schedule the removal of this device,
and the unbinding of its children.
If <code>unbind_self</code> is true, the unbind hook for this device will also be called.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>unbind_self</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### ScheduleUnbindChildren {#Coordinator.ScheduleUnbindChildren}

<p>Requests the devcoordinator schedule the unbinding of this device's children.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## DebugDumper {#DebugDumper}
*Defined in [fuchsia.device.manager/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/debug.fidl;l=16)*

<p>Dumps text debug information.</p>
<p>All methods dump ascii text into a VMO, this allows the caller the flexibility to decide
how much data they want. Use the returned <code>written</code> value to read the data, no string
termination is guaranteed.</p>

### DumpBindingProperties {#DebugDumper.DumpBindingProperties}

<p>Print all devices and their binding properties into <code>output</code>, returns bytes <code>written</code>
and bytes <code>available</code> to write.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>written</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>available</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### DumpDrivers {#DebugDumper.DumpDrivers}

<p>Print information about all drivers into <code>output</code>, returns bytes <code>written</code> and bytes <code>available</code> to write.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>written</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>available</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### DumpTree {#DebugDumper.DumpTree}

<p>Print device tree into <code>output</code>, returns bytes <code>written</code> and bytes <code>available</code> to write.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>written</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>available</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## DevhostController {#DevhostController}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=200)*

<p>Protocol for controlling a devhost process from the devcoordinator</p>

### CreateCompositeDevice {#DevhostController.CreateCompositeDevice}

<p>Introduce a composite device that has the given name and properties.
<code>fragments</code> will be a list of all of the composite's fragments,
described using devhost local device ids.  The order of the fragments
will match the original composite creation request.  The new device will
communicate with devcoordinator via <code>rpc</code>.</p>
<p><code>local_device_id</code> will be a unique value within the device's devhost, identifying
the resulting composite device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>coordinator_rpc</code></td>
            <td>
                <code><a class='link' href='#Coordinator'>Coordinator</a></code>
            </td>
        </tr><tr>
            <td><code>device_controller_rpc</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceController'>DeviceController</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>fragments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Fragment'>Fragment</a>&gt;[16]</code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[31]</code>
            </td>
        </tr><tr>
            <td><code>local_device_id</code></td>
            <td>
                <code><a class='link' href='#LocalDeviceId'>LocalDeviceId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### CreateDevice {#DevhostController.CreateDevice}

<p>Create a device in the devhost representing the shadowed half of device
in another devhost.  This new device will communicate with the devcoordinator
via <code>rpc</code>, and with its other half via <code>parent_proxy</code>.</p>
<p>The new device will have the given driver responsible for running its half
of the driver's cross-process protocol.  It's create() method will be invoked,
giving it access to <code>parent_proxy</code> and <code>proxy_args</code>.</p>
<p>parent_proxy, if present, will usually be a channel to the upper half of
a shadowed device.  The one exception is when this method is used
to create the Platform Bus, in which case it will be a channel to a
fuchsia.boot.Items protocol.</p>
<p><code>local_device_id</code> will be a unique value within the device's devhost</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>coordinator_rpc</code></td>
            <td>
                <code><a class='link' href='#Coordinator'>Coordinator</a></code>
            </td>
        </tr><tr>
            <td><code>device_controller_rpc</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceController'>DeviceController</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>driver</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>parent_proxy</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr><tr>
            <td><code>proxy_args</code></td>
            <td>
                <code>string[1024]?</code>
            </td>
        </tr><tr>
            <td><code>local_device_id</code></td>
            <td>
                <code><a class='link' href='#LocalDeviceId'>LocalDeviceId</a></code>
            </td>
        </tr></table>



### CreateDeviceStub {#DevhostController.CreateDeviceStub}

<p>Create a device in the devhost that only implements the device protocol
and claims to support the given <code>protocol_id</code>.  This device will communicate
with the devcoordinator via <code>coordinator</code>. Implements DeviceController on device_controller_rpc</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>coordinator_rpc</code></td>
            <td>
                <code><a class='link' href='#Coordinator'>Coordinator</a></code>
            </td>
        </tr><tr>
            <td><code>device_controller_rpc</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceController'>DeviceController</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>protocol_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>local_device_id</code></td>
            <td>
                <code><a class='link' href='#LocalDeviceId'>LocalDeviceId</a></code>
            </td>
        </tr></table>



### Restart {#DevhostController.Restart}

<p>Request to restart the driver host. Also restarts all children devices and drivers and
rebinds them once the Driver Host has restarted.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DeviceController {#DeviceController}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=151)*

<p>Protocol for controlling devices in a devhost process from the devcoordinator</p>

### BindDriver {#DeviceController.BindDriver}

<p>Bind the requested driver to this device.  <code>driver_path</code> is informational,
but all calls to BindDriver/CreateDevice should use the same <code>driver_path</code>
each time they use a <code>driver</code> VMO with the same contents. Returns a <code>status</code>
and optionally a channel to the driver's test output. <code>test_output</code> will be
not present unless the driver is configured to run its run_unit_tests hook, in
which case the other end of the channel will have been passed to the driver.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>driver</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>test_output</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
        </tr></table>

### CompleteCompatibilityTests {#DeviceController.CompleteCompatibilityTests}

<p>Inform devhost about the compatibility test status when compatibility tests
fail or complete successfully.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#CompatibilityTestStatus'>CompatibilityTestStatus</a></code>
            </td>
        </tr></table>



### CompleteRemoval {#DeviceController.CompleteRemoval}

<p>Ask the devhost to complete the removal of this device, which previously had
invoked <code>ScheduleRemove</code>. This is a special case that can be removed
once <code>device_remove</code> invokes <code>unbind</code>.</p>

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
                <code><a class='link' href='#DeviceController_CompleteRemoval_Result'>DeviceController_CompleteRemoval_Result</a></code>
            </td>
        </tr></table>

### ConnectProxy {#DeviceController.ConnectProxy}

<p>Give this device a channel to its shadow in another process.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>shadow</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Init {#DeviceController.Init}

<p>Ask devhost to call the device init hook.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Resume {#DeviceController.Resume}

<p>Ask devhost to resume this device, using the target system state indicated by
'target_system_state'.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_system_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Suspend {#DeviceController.Suspend}

<p>Ask devhost to suspend this device, using the target state indicated by <code>flags</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Unbind {#DeviceController.Unbind}

<p>Ask devhost to unbind this device. On success, the remote end of this
interface channel will close instead of returning a result.</p>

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
                <code><a class='link' href='#DeviceController_Unbind_Result'>DeviceController_Unbind_Result</a></code>
            </td>
        </tr></table>

## DeviceWatcher {#DeviceWatcher}
*Defined in [fuchsia.device.manager/device-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/device-watcher.fidl;l=12)*

<p>This protocol represents watching a specific class of devices. Each client
that connects will be able to poll <code>NextDevice</code> to be able to get all devices.</p>

### NextDevice {#DeviceWatcher.NextDevice}

<p>A Hanging-Get API that returns the next device. This will not return until
there is a new device available. Call this repeatedly to get all devices.
If there is already an outstanding request then calling this again will return
ZX_ERR_ALREADY_BOUND.</p>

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
                <code><a class='link' href='#DeviceWatcher_NextDevice_Result'>DeviceWatcher_NextDevice_Result</a></code>
            </td>
        </tr></table>

## DriverHostDevelopment {#DriverHostDevelopment}
*Defined in [fuchsia.device.manager/driver-host-development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/driver-host-development.fidl;l=13)*

<p>Interface for restarting Driver Hosts through Driver Manager from the front end.
This interface should only be used for development and disabled in release builds.</p>

### RestartDriverHosts {#DriverHostDevelopment.RestartDriverHosts}

<p>Restart all Driver Hosts containing the driver specified by <code>driver path</code>.
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverHostDevelopment_RestartDriverHosts_Result'>DriverHostDevelopment_RestartDriverHosts_Result</a></code>
            </td>
        </tr></table>

## SystemStateTransition {#SystemStateTransition}
*Defined in [fuchsia.device.manager/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/system-state-transition.fidl;l=14)*

<p>Provides protocol for managing driver manager and all the devices during a
system state transition.</p>

### SetTerminationSystemState {#SystemStateTransition.SetTerminationSystemState}

<p>Sets and updates the termination SystemPowerState of driver_manager.
On Success, the system power state is cached. The next time
driver_manager's stop event is triggered, driver_manager suspends
the system to &quot;state&quot;.
Returns ZX_ERR_INVALID_ARGS if the system power state is not a shutdown/reboot
state(POWEROFF, REBOOT, REBOOT_BOOTLOADER, REBOOT_RECOVERY, MEXEC)
Returns ZX_ERR_BAD_STATE if driver_manager is unable to save the state.
Each time the api is called the termination state is updated and cached.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.statecontrol/'>fuchsia.hardware.power.statecontrol</a>/<a class='link' href='../fuchsia.hardware.power.statecontrol/#SystemPowerState'>SystemPowerState</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SystemStateTransition_SetTerminationSystemState_Result'>SystemStateTransition_SetTerminationSystemState_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BindDebugger_GetBindRules_Response {#BindDebugger_GetBindRules_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=330)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BindDebugger_GetBindRules_Response.bind_rules">
            <td><code>bind_rules</code></td>
            <td>
                <code><a class='link' href='#BindRulesBytecode'>BindRulesBytecode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BindDebugger_GetDeviceProperties_Response {#BindDebugger_GetDeviceProperties_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=339)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BindDebugger_GetDeviceProperties_Response.property_list">
            <td><code>property_list</code></td>
            <td>
                <code><a class='link' href='#DevicePropertyList'>DevicePropertyList</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BindInstruction {#BindInstruction}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BindInstruction.op">
            <td><code>op</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bitfield that encodes the operation and execution conditions</p>
</td>
            <td>No default</td>
        </tr><tr id="BindInstruction.arg">
            <td><code>arg</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bitfield that encodes the arguments</p>
</td>
            <td>No default</td>
        </tr><tr id="BindInstruction.debug">
            <td><code>debug</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bitfield that encodes debugging information</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CompositeDeviceDescriptor {#CompositeDeviceDescriptor}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=131)*

<p>Composite device parts and properties</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CompositeDeviceDescriptor.props">
            <td><code>props</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceProperty'>DeviceProperty</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CompositeDeviceDescriptor.str_props">
            <td><code>str_props</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceStrProperty'>DeviceStrProperty</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CompositeDeviceDescriptor.fragments">
            <td><code>fragments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceFragment'>DeviceFragment</a>&gt;[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CompositeDeviceDescriptor.coresident_device_index">
            <td><code>coresident_device_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CompositeDeviceDescriptor.metadata">
            <td><code>metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceMetadata'>DeviceMetadata</a>&gt;[32]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Coordinator_AddCompositeDevice_Response {#Coordinator_AddCompositeDevice_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=312)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Coordinator_AddDevice_Response {#Coordinator_AddDevice_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=259)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Coordinator_AddDevice_Response.local_device_id">
            <td><code>local_device_id</code></td>
            <td>
                <code><a class='link' href='#LocalDeviceId'>LocalDeviceId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Coordinator_AddMetadata_Response {#Coordinator_AddMetadata_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=298)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Coordinator_BindDevice_Response {#Coordinator_BindDevice_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=276)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Coordinator_GetMetadataSize_Response {#Coordinator_GetMetadataSize_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=291)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Coordinator_GetMetadataSize_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Coordinator_GetMetadata_Response {#Coordinator_GetMetadata_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=287)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Coordinator_GetMetadata_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Coordinator_GetTopologicalPath_Response {#Coordinator_GetTopologicalPath_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=279)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Coordinator_GetTopologicalPath_Response.path">
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Coordinator_LoadFirmware_Response {#Coordinator_LoadFirmware_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=283)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Coordinator_LoadFirmware_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Coordinator_LoadFirmware_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Coordinator_MakeVisible_Response {#Coordinator_MakeVisible_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=270)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Coordinator_PublishMetadata_Response {#Coordinator_PublishMetadata_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=306)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Coordinator_RunCompatibilityTests_Response {#Coordinator_RunCompatibilityTests_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=319)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DeviceController_CompleteRemoval_Response {#DeviceController_CompleteRemoval_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=174)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DeviceController_Unbind_Response {#DeviceController_Unbind_Response}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=169)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DeviceFragment {#DeviceFragment}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=115)*

<p>A piece of a composite device</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceFragment.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceFragment.parts_count">
            <td><code>parts_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceFragment.parts">
            <td><code>parts</code></td>
            <td>
                <code>[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceFragmentPart {#DeviceFragmentPart}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=106)*

<p>A part of a description of a DeviceFragment</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceFragmentPart.match_program_count">
            <td><code>match_program_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceFragmentPart.match_program">
            <td><code>match_program</code></td>
            <td>
                <code>[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceMetadata {#DeviceMetadata}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=125)*

<p>Metadata that can be added to a device</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceMetadata.key">
            <td><code>key</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceMetadata.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceProperty {#DeviceProperty}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=13)*

<p>This has the same structure as zx_device_prop_t.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceProperty.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceProperty.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DevicePropertyList {#DevicePropertyList}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DevicePropertyList.props">
            <td><code>props</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceProperty'>DeviceProperty</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DevicePropertyList.str_props">
            <td><code>str_props</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceStrProperty'>DeviceStrProperty</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceStrProperty {#DeviceStrProperty}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceStrProperty.key">
            <td><code>key</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceStrProperty.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#PropertyValue'>PropertyValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceWatcher_NextDevice_Response {#DeviceWatcher_NextDevice_Response}
*Defined in [fuchsia.device.manager/device-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/device-watcher.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceWatcher_NextDevice_Response.device">
            <td><code>device</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DriverHostDevelopment_RestartDriverHosts_Response {#DriverHostDevelopment_RestartDriverHosts_Response}
*Defined in [fuchsia.device.manager/driver-host-development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/driver-host-development.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fragment {#Fragment}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=194)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Fragment.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Fragment.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#LocalDeviceId'>LocalDeviceId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SystemStateTransition_SetTerminationSystemState_Response {#SystemStateTransition_SetTerminationSystemState_Response}
*Defined in [fuchsia.device.manager/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/system-state-transition.fidl;l=23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### CompatibilityTestStatus {#CompatibilityTestStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=140)*

<p>A enum of CompatibilityTestStatus</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CompatibilityTestStatus.OK">
            <td><code>OK</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="CompatibilityTestStatus.ERR_BIND_NO_DDKADD">
            <td><code>ERR_BIND_NO_DDKADD</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="CompatibilityTestStatus.ERR_BIND_TIMEOUT">
            <td><code>ERR_BIND_TIMEOUT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="CompatibilityTestStatus.ERR_UNBIND_NO_DDKREMOVE">
            <td><code>ERR_UNBIND_NO_DDKREMOVE</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="CompatibilityTestStatus.ERR_UNBIND_TIMEOUT">
            <td><code>ERR_UNBIND_TIMEOUT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="CompatibilityTestStatus.ERR_SUSPEND_DDKREMOVE">
            <td><code>ERR_SUSPEND_DDKREMOVE</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="CompatibilityTestStatus.ERR_INTERNAL">
            <td><code>ERR_INTERNAL</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### BindDebugger_GetBindRules_Result {#BindDebugger_GetBindRules_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=330)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BindDebugger_GetBindRules_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BindDebugger_GetBindRules_Response'>BindDebugger_GetBindRules_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BindDebugger_GetBindRules_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### BindDebugger_GetDeviceProperties_Result {#BindDebugger_GetDeviceProperties_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=339)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BindDebugger_GetDeviceProperties_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BindDebugger_GetDeviceProperties_Response'>BindDebugger_GetDeviceProperties_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BindDebugger_GetDeviceProperties_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### BindRulesBytecode {#BindRulesBytecode}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=46)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BindRulesBytecode.bytecode_v1">
            <td><code>bytecode_v1</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BindInstruction'>BindInstruction</a>&gt;[256]</code>
            </td>
            <td><p>Bind rules in the old bytecode format.</p>
</td>
        </tr><tr id="BindRulesBytecode.bytecode_v2">
            <td><code>bytecode_v2</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Bind rules in the new bytecode format.</p>
</td>
        </tr></table>

### Coordinator_AddCompositeDevice_Result {#Coordinator_AddCompositeDevice_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=312)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_AddCompositeDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_AddCompositeDevice_Response'>Coordinator_AddCompositeDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_AddCompositeDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_AddDevice_Result {#Coordinator_AddDevice_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=259)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_AddDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_AddDevice_Response'>Coordinator_AddDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_AddDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_AddMetadata_Result {#Coordinator_AddMetadata_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=298)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_AddMetadata_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_AddMetadata_Response'>Coordinator_AddMetadata_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_AddMetadata_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_BindDevice_Result {#Coordinator_BindDevice_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=276)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_BindDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_BindDevice_Response'>Coordinator_BindDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_BindDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_GetMetadataSize_Result {#Coordinator_GetMetadataSize_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=291)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_GetMetadataSize_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_GetMetadataSize_Response'>Coordinator_GetMetadataSize_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_GetMetadataSize_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_GetMetadata_Result {#Coordinator_GetMetadata_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=287)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_GetMetadata_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_GetMetadata_Response'>Coordinator_GetMetadata_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_GetMetadata_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_GetTopologicalPath_Result {#Coordinator_GetTopologicalPath_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=279)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_GetTopologicalPath_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_GetTopologicalPath_Response'>Coordinator_GetTopologicalPath_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_GetTopologicalPath_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_LoadFirmware_Result {#Coordinator_LoadFirmware_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=283)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_LoadFirmware_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_LoadFirmware_Response'>Coordinator_LoadFirmware_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_LoadFirmware_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_MakeVisible_Result {#Coordinator_MakeVisible_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=270)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_MakeVisible_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_MakeVisible_Response'>Coordinator_MakeVisible_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_MakeVisible_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_PublishMetadata_Result {#Coordinator_PublishMetadata_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=306)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_PublishMetadata_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_PublishMetadata_Response'>Coordinator_PublishMetadata_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_PublishMetadata_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Coordinator_RunCompatibilityTests_Result {#Coordinator_RunCompatibilityTests_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=319)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Coordinator_RunCompatibilityTests_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Coordinator_RunCompatibilityTests_Response'>Coordinator_RunCompatibilityTests_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Coordinator_RunCompatibilityTests_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DeviceController_CompleteRemoval_Result {#DeviceController_CompleteRemoval_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=174)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceController_CompleteRemoval_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceController_CompleteRemoval_Response'>DeviceController_CompleteRemoval_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceController_CompleteRemoval_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DeviceController_Unbind_Result {#DeviceController_Unbind_Result}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=169)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceController_Unbind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceController_Unbind_Response'>DeviceController_Unbind_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceController_Unbind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DeviceWatcher_NextDevice_Result {#DeviceWatcher_NextDevice_Result}
*Defined in [fuchsia.device.manager/device-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/device-watcher.fidl;l=17)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceWatcher_NextDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceWatcher_NextDevice_Response'>DeviceWatcher_NextDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceWatcher_NextDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DriverHostDevelopment_RestartDriverHosts_Result {#DriverHostDevelopment_RestartDriverHosts_Result}
*Defined in [fuchsia.device.manager/driver-host-development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/driver-host-development.fidl;l=16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverHostDevelopment_RestartDriverHosts_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverHostDevelopment_RestartDriverHosts_Response'>DriverHostDevelopment_RestartDriverHosts_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DriverHostDevelopment_RestartDriverHosts_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PropertyValue {#PropertyValue}
*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PropertyValue.int_value">
            <td><code>int_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="PropertyValue.str_value">
            <td><code>str_value</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr id="PropertyValue.bool_value">
            <td><code>bool_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### SystemStateTransition_SetTerminationSystemState_Result {#SystemStateTransition_SetTerminationSystemState_Result}
*Defined in [fuchsia.device.manager/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/system-state-transition.fidl;l=23)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SystemStateTransition_SetTerminationSystemState_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SystemStateTransition_SetTerminationSystemState_Response'>SystemStateTransition_SetTerminationSystemState_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemStateTransition_SetTerminationSystemState_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### AddDeviceConfig {#AddDeviceConfig}
Type: <code>uint32</code>

*Defined in [fuchsia.device.manager/coordinator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=96)*

<p>Bit flags for device add configuration</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddDeviceConfig.ALLOW_MULTI_COMPOSITE">
            <td>ALLOW_MULTI_COMPOSITE</td>
            <td>1</td>
            <td><p>Device can be a fragment in multiple composite devices</p>
</td>
        </tr><tr id="AddDeviceConfig.INVISIBLE">
            <td>INVISIBLE</td>
            <td>2</td>
            <td><p>Device should be marked invisible initially (used for deprecated DEVICE_ADD_INVISIBLE)</p>
</td>
        </tr><tr id="AddDeviceConfig.SKIP_AUTOBIND">
            <td>SKIP_AUTOBIND</td>
            <td>4</td>
            <td><p>Device should not trigger the auto-bind mechanism</p>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BIND_RULES_INSTRUCTIONS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=93">BIND_RULES_INSTRUCTIONS_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="DEVICE_ARGS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=66">DEVICE_ARGS_MAX</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a device arguments string.</p>
</td>
        </tr>
    <tr id="DEVICE_FRAGMENT_PARTS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=87">DEVICE_FRAGMENT_PARTS_MAX</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of parts that a composite device fragment can have</p>
</td>
        </tr>
    <tr id="DEVICE_FRAGMENT_PART_INSTRUCTIONS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=90">DEVICE_FRAGMENT_PART_INSTRUCTIONS_MAX</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of instructions in the match program of a device fragment part</p>
</td>
        </tr>
    <tr id="DEVICE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=59">DEVICE_NAME_MAX</a></td>
            <td>
                    <code>31</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>This definition must match <code>ZX_DEVICE_NAME_MAX</code> and is checked by a static assert.</p>
</td>
        </tr>
    <tr id="DEVICE_PATH_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=63">DEVICE_PATH_MAX</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a path</p>
</td>
        </tr>
    <tr id="FRAGMENTS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=84">FRAGMENTS_MAX</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of fragments that a composite device can have</p>
</td>
        </tr>
    <tr id="FRAGMENT_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=191">FRAGMENT_NAME_MAX</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="METADATA_BYTES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=69">METADATA_BYTES_MAX</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a metadata payload</p>
</td>
        </tr>
    <tr id="METADATA_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=72">METADATA_MAX</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of metadata that can be added to a device</p>
</td>
        </tr>
    <tr id="PROPERTIES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=75">PROPERTIES_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of properties that can be attached to a device</p>
</td>
        </tr>
    <tr id="STR_LENGTH_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=81">STR_LENGTH_MAX</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a string property key and value.</p>
</td>
        </tr>
    <tr id="STR_PROPERTIES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=78">STR_PROPERTIES_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of string properties that can be attached to a device</p>
</td>
        </tr>
    <tr id="SUSPEND_FLAG_MEXEC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=16">SUSPEND_FLAG_MEXEC</a></td>
            <td>
                    <code>3705406208</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_POWEROFF">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=15">SUSPEND_FLAG_POWEROFF</a></td>
            <td>
                    <code>3705405952</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_REBOOT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=12">SUSPEND_FLAG_REBOOT</a></td>
            <td>
                    <code>3705405696</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>All available suspend flags</p>
</td>
        </tr>
    <tr id="SUSPEND_FLAG_REBOOT_BOOTLOADER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=13">SUSPEND_FLAG_REBOOT_BOOTLOADER</a></td>
            <td>
                    <code>3705405697</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_REBOOT_RECOVERY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=14">SUSPEND_FLAG_REBOOT_RECOVERY</a></td>
            <td>
                    <code>3705405698</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_SUSPEND_RAM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/administrator.fidl;l=17">SUSPEND_FLAG_SUSPEND_RAM</a></td>
            <td>
                    <code>3705406464</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LocalDeviceId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.manager/coordinator.fidl;l=56">LocalDeviceId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr></table>

