<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.usb.policy

<p>The fuchsia.usb.policy interfaces provide mechanisms for clients to query and monitor
the overall state of USB devices and the USB subsystem, independent of the underlying
hardware driver implementations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=209)*
<p>Protocol for querying and dynamically reconfiguring USB peripheral functions.</p>
<p>Enables policy managers and system command-line tools to inspect active USB peripheral
configurations and reconfigure the peripheral device function stack at runtime.</p>


### ConnectCable {#Configuration.ConnectCable}

<p>Reconnects the Type-C port CC lines via the USB power debug service after
a previous <code>DisconnectCable</code> call, cancelling any pending automatic
reconnect alarm.</p>



#### Request {#Configuration.ConnectCable_Request}

&lt;EMPTY&gt;


#### Response {#Configuration.ConnectCable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_ConnectCable_Result'>Configuration_ConnectCable_Result</a></code>
            </td>
        </tr>
</table>

### DisconnectCable {#Configuration.DisconnectCable}

<p>Disconnects the Type-C port CC lines via the USB power debug service
to simulate a physical cable unplug.</p>
<p>If <code>duration</code> is positive, schedules an automatic Type-C cable reconnect
after <code>duration</code> using a hardware wake alarm in the persistent usb-policy
service so reconnect still completes even if the calling CLI session is
terminated when the USB link drops.</p>
<p>If <code>wait</code> is true, the reply is sent once the scheduled reconnect has
restored the CC lines instead of right after the disconnect. Closing the
channel while waiting doesn't cancel the reconnect.</p>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: <code>duration &lt; 0</code>, or <code>wait</code> is true with
<code>duration == 0</code>.</li>
<li><code>ZX_ERR_UNAVAILABLE</code>: USB power debug or wake alarm service is
unavailable.</li>
<li><code>ZX_ERR_CANCELED</code>: The pending reconnect was cancelled by a concurrent
<code>ConnectCable</code> or <code>DisconnectCable</code> while waiting.</li>
<li><code>ZX_ERR_INTERNAL</code>: Failed to arm the wake alarm or update the Type-C
cable connection state.</li>
</ul>



#### Request {#Configuration.DisconnectCable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
        <tr>
            <td><code>wait</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Configuration.DisconnectCable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_DisconnectCable_Result'>Configuration_DisconnectCable_Result</a></code>
            </td>
        </tr>
</table>

### GetConfiguration {#Configuration.GetConfiguration}

<p>Retrieves the current USB device descriptor and active configuration descriptors.</p>
<p>When no peripheral functions are currently configured (for example, after
clearing all functions via an empty <code>SetConfiguration</code> call), returns an
empty <code>config_descriptors</code> vector with <code>b_num_configurations == 0</code>,
<code>id_product == 0</code>, and an empty product string. The vendor ID and the
manufacturer and serial strings are kept.</p>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Peripheral function querying is not supported on the target
hardware.</li>
</ul>



#### Request {#Configuration.GetConfiguration_Request}

&lt;EMPTY&gt;


#### Response {#Configuration.GetConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_GetConfiguration_Result'>Configuration_GetConfiguration_Result</a></code>
            </td>
        </tr>
</table>

### SetConfiguration {#Configuration.SetConfiguration}

<p>Sets and activates a new USB peripheral function configuration.</p>
<p>Teardown of the previous peripheral function stack occurs before initializing
and binding the newly specified functions. Passing an empty <code>config_descriptors</code>
vector tears down all active peripheral functions and leaves the peripheral
controller stopped with no functions bound; <code>device_desc</code> is ignored in that case.
Otherwise, <code>b_num_configurations</code> is set to the length of <code>config_descriptors</code>, and
the call completes once the peripheral controller and underlying function drivers
are registered and ready.</p>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: Configuration parameters are invalid.</li>
<li><code>ZX_ERR_ALREADY_BOUND</code>: An existing peripheral configuration is locked or undergoing
transition.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The requested combination of functions cannot be supported
simultaneously.</li>
</ul>



#### Request {#Configuration.SetConfiguration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
        </tr>
        <tr>
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#ConfigurationDescriptor'>ConfigurationDescriptor</a>&gt;:5</code>
            </td>
        </tr>
</table>


#### Response {#Configuration.SetConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_SetConfiguration_Result'>Configuration_SetConfiguration_Result</a></code>
            </td>
        </tr>
</table>

## Health {#Health}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=193)*
<p>Protocol for retrieving diagnostic and health information from the USB system.</p>


### GetReport {#Health.GetReport}

<p>Returns a snapshot of the current USB health and device state.</p>



#### Request {#Health.GetReport_Request}

&lt;EMPTY&gt;


#### Response {#Health.GetReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Health_GetReport_Result'>Health_GetReport_Result</a></code>
            </td>
        </tr>
</table>

## PolicyProvider {#PolicyProvider}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=200)*
<p>An interface to monitor dynamic changes to the USB device state.</p>


### WatchDeviceState {#PolicyProvider.WatchDeviceState}

<p>Notify a client of an updated device state value via a hanging get.
The first time this is called, it will return right away with the
current state. Subsequent calls will hang until there is a change
to report.
Returns a table containing the updated device state.</p>



#### Request {#PolicyProvider.WatchDeviceState_Request}

&lt;EMPTY&gt;


#### Response {#PolicyProvider.WatchDeviceState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.policy/'>fuchsia.hardware.usb.policy</a>/<a class='link' href='../fuchsia.hardware.usb.policy/#DeviceStateWatcher_WatchDeviceState_Result'>DeviceStateWatcher_WatchDeviceState_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Configuration_ConnectCable_Response  {#Configuration_ConnectCable_Response data-text="Configuration_ConnectCable_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=281)*

&lt;EMPTY&gt;

### Configuration_DisconnectCable_Response  {#Configuration_DisconnectCable_Response data-text="Configuration_DisconnectCable_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=276)*

&lt;EMPTY&gt;

### Configuration_GetConfiguration_Response  {#Configuration_GetConfiguration_Response data-text="Configuration_GetConfiguration_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=222)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Configuration_GetConfiguration_Response.device_desc">
            <td><code>device_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Configuration_GetConfiguration_Response.config_descriptors">
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#ConfigurationDescriptor'>ConfigurationDescriptor</a>&gt;:5</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Configuration_SetConfiguration_Response  {#Configuration_SetConfiguration_Response data-text="Configuration_SetConfiguration_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=249)*

&lt;EMPTY&gt;


## **ENUMS**

### CableStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CableStatus data-text="CableStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=27)*
<p>Status of the physical USB cable connection.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CableStatus.DISCONNECTED">
<td><h3 id="CableStatus.DISCONNECTED" class="add-link hide-from-toc">DISCONNECTED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CableStatus.CONNECTED">
<td><h3 id="CableStatus.CONNECTED" class="add-link hide-from-toc">CONNECTED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### FunctionStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FunctionStatus data-text="FunctionStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=33)*
<p>Health status of a USB function driver or connection.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FunctionStatus.DISABLED">
<td><h3 id="FunctionStatus.DISABLED" class="add-link hide-from-toc">DISABLED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="FunctionStatus.DISCONNECTED">
<td><h3 id="FunctionStatus.DISCONNECTED" class="add-link hide-from-toc">DISCONNECTED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="FunctionStatus.CONNECTED">
<td><h3 id="FunctionStatus.CONNECTED" class="add-link hide-from-toc">CONNECTED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="FunctionStatus.ERROR">
<td><h3 id="FunctionStatus.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### AdbHealth  {#AdbHealth data-text="AdbHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=42)*
<p>Health information for the USB ADB function subsystem.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdbHealth.status">
<td><h3 id="AdbHealth.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#FunctionStatus'>FunctionStatus</a></code>
            </td>
            <td><p>Describes the high-level policy and configuration state of the ADB function.</p>
</td>
        </tr>
        <tr id="AdbHealth.details">
<td><h3 id="AdbHealth.details" class="add-link hide-from-toc">2</h3></td>
            <td><code>details</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Provides additional diagnostic details or state description.</p>
</td>
        </tr>
        <tr id="AdbHealth.online">
<td><h3 id="AdbHealth.online" class="add-link hide-from-toc">3</h3></td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the underlying ADB daemon connection and transport are actively online and
communicating with the host. In contrast to <code>status == CONNECTED</code> (which indicates the USB
peripheral function descriptor is configured and bound), <code>online</code> indicates that end-to-end
ADB transport is active.</p>
</td>
        </tr>
        <tr id="AdbHealth.driver_state">
<td><h3 id="AdbHealth.driver_state" class="add-link hide-from-toc">4</h3></td>
            <td><code>driver_state</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Describes the runtime execution state reported by the ADB function driver
(e.g. "kAwaitingUsbConnection", "kOnline", "kStoppingForReconnect", "kStoppingForUnbind").</p>
</td>
        </tr>
</table>

### CdcEthernetHealth  {#CdcEthernetHealth data-text="CdcEthernetHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=58)*
<p>Health information for the USB CDC Ethernet function subsystem.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CdcEthernetHealth.status">
<td><h3 id="CdcEthernetHealth.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#FunctionStatus'>FunctionStatus</a></code>
            </td>
            <td><p>Describes the high-level policy and configuration state of the CDC Ethernet function.</p>
</td>
        </tr>
        <tr id="CdcEthernetHealth.details">
<td><h3 id="CdcEthernetHealth.details" class="add-link hide-from-toc">2</h3></td>
            <td><code>details</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Provides additional diagnostic details or state description.</p>
</td>
        </tr>
        <tr id="CdcEthernetHealth.online">
<td><h3 id="CdcEthernetHealth.online" class="add-link hide-from-toc">3</h3></td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the underlying Ethernet network interface and link are actively online and ready
for network traffic. In contrast to <code>status == CONNECTED</code> (which indicates the USB CDC
interface is configured on the bus), <code>online</code> indicates that the link state is up.</p>
</td>
        </tr>
</table>

### ControllerHealth  {#ControllerHealth data-text="ControllerHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=171)*
<p>Health and runtime state for a single USB controller (peripheral or host).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerHealth.id">
<td><h3 id="ControllerHealth.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Stable identifier for the controller (for example, a driver moniker).
Omitted when no controller identifier is available.</p>
</td>
        </tr>
        <tr id="ControllerHealth.details">
<td><h3 id="ControllerHealth.details" class="add-link hide-from-toc">2</h3></td>
            <td><code>details</code></td>
            <td>
                <code><a class='link' href='#ControllerDetails'>ControllerDetails</a></code>
            </td>
            <td><p>Controller-specific health details ([ControllerDetails]).</p>
</td>
        </tr>
</table>

### HealthReport  {#HealthReport data-text="HealthReport"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=180)*
<p>A snapshot of the USB subsystem's current ports and controllers.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthReport.ports">
<td><h3 id="HealthReport.ports" class="add-link hide-from-toc">1</h3></td>
            <td><code>ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortHealth'>PortHealth</a>&gt;:32</code>
            </td>
            <td><p>Physical USB ports with cable attachment and/or data-role telemetry.
Omitted or empty on systems without port or cable telemetry (such as host-only boards
without a role provider).</p>
</td>
        </tr>
        <tr id="HealthReport.controllers">
<td><h3 id="HealthReport.controllers" class="add-link hide-from-toc">2</h3></td>
            <td><code>controllers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ControllerHealth'>ControllerHealth</a>&gt;:32</code>
            </td>
            <td><p>Active USB controllers (zero, one, or multiple peripheral and/or host controllers).
Omitted or empty when no controller is active (for example, when disconnected in <code>NONE</code>
data role).</p>
</td>
        </tr>
</table>

### HostDeviceInfo  {#HostDeviceInfo data-text="HostDeviceInfo"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=124)*
<p>Summary of a USB device enumerated by an xHCI host controller.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HostDeviceInfo.slot_id">
<td><h3 id="HostDeviceInfo.slot_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>slot_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The xHCI device slot identifier assigned to the device (1-based).</p>
</td>
        </tr>
        <tr id="HostDeviceInfo.vendor_id">
<td><h3 id="HostDeviceInfo.vendor_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>vendor_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The USB vendor identifier (<code>idVendor</code>) from the device descriptor.</p>
</td>
        </tr>
        <tr id="HostDeviceInfo.product_id">
<td><h3 id="HostDeviceInfo.product_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>product_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The USB product identifier (<code>idProduct</code>) from the device descriptor.</p>
</td>
        </tr>
</table>

### PeripheralHealth  {#PeripheralHealth data-text="PeripheralHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=108)*
<p>Health and runtime state for a USB peripheral controller and its function drivers.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PeripheralHealth.state">
<td><h3 id="PeripheralHealth.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.policy/'>fuchsia.hardware.usb.policy</a>/<a class='link' href='../fuchsia.hardware.usb.policy/#DeviceState'>DeviceState</a></code>
            </td>
            <td><p>Describes the current state of the device as defined by the USB 2.0 spec.
Omitted when no peripheral policy controller is bound.</p>
</td>
        </tr>
        <tr id="PeripheralHealth.address">
<td><h3 id="PeripheralHealth.address" class="add-link hide-from-toc">2</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The address assigned to the USB device.
Omitted when no peripheral policy controller is bound.</p>
</td>
        </tr>
        <tr id="PeripheralHealth.adb">
<td><h3 id="PeripheralHealth.adb" class="add-link hide-from-toc">3</h3></td>
            <td><code>adb</code></td>
            <td>
                <code><a class='link' href='#AdbHealth'>AdbHealth</a></code>
            </td>
            <td><p>Describes the health status of the ADB function subsystem ([AdbHealth]).</p>
</td>
        </tr>
        <tr id="PeripheralHealth.cdc_ethernet">
<td><h3 id="PeripheralHealth.cdc_ethernet" class="add-link hide-from-toc">4</h3></td>
            <td><code>cdc_ethernet</code></td>
            <td>
                <code><a class='link' href='#CdcEthernetHealth'>CdcEthernetHealth</a></code>
            </td>
            <td><p>Describes the health status of the CDC Ethernet function subsystem ([CdcEthernetHealth]).</p>
</td>
        </tr>
        <tr id="PeripheralHealth.vsock">
<td><h3 id="PeripheralHealth.vsock" class="add-link hide-from-toc">5</h3></td>
            <td><code>vsock</code></td>
            <td>
                <code><a class='link' href='#VsockHealth'>VsockHealth</a></code>
            </td>
            <td><p>Describes the health status of the VSOCK function subsystem ([VsockHealth]).</p>
</td>
        </tr>
</table>

### PortHealth  {#PortHealth data-text="PortHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=88)*
<p>Health and runtime state for a physical USB port (such as a Type-C connector or PHY).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PortHealth.id">
<td><h3 id="PortHealth.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Stable identifier for the port (for example, a board port name or driver moniker).
Omitted when no port identifier is available.</p>
</td>
        </tr>
        <tr id="PortHealth.cable_status">
<td><h3 id="PortHealth.cable_status" class="add-link hide-from-toc">2</h3></td>
            <td><code>cable_status</code></td>
            <td>
                <code><a class='link' href='#CableStatus'>CableStatus</a></code>
            </td>
            <td><p>Indicates whether the physical USB connection is attached ([CableStatus]).
Reports <code>CONNECTED</code> when <code>data_role</code> is <code>HOST</code> on a cable-detected port or when a
peripheral controller is attached, <code>DISCONNECTED</code> when unplugged or when <code>data_role</code> is
<code>NONE</code> without an attached peripheral controller (including data-less chargers), or
omitted when attachment state is unknown (such as on fixed host-only ports without
physical cable-attach detection).</p>
</td>
        </tr>
        <tr id="PortHealth.data_role">
<td><h3 id="PortHealth.data_role" class="add-link hide-from-toc">3</h3></td>
            <td><code>data_role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.connector/'>fuchsia.hardware.usb.connector</a>/<a class='link' href='../fuchsia.hardware.usb.connector/#DataRole'>DataRole</a></code>
            </td>
            <td><p>Current USB data role reported by <a class='link' href='../fuchsia.hardware.usb.policy/'>fuchsia.hardware.usb.policy</a>/<a class='link' href='../fuchsia.hardware.usb.policy/#RoleWatcher'>RoleWatcher</a>.
Omitted when no role provider is connected or before the first update is received.</p>
</td>
        </tr>
        <tr id="PortHealth.active_controller_id">
<td><h3 id="PortHealth.active_controller_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>active_controller_id</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Identifier of the active controller currently bound to this port, matching
<a class='link' href='#ControllerHealth.id'>ControllerHealth.id</a>, when known.</p>
</td>
        </tr>
</table>

### VsockHealth  {#VsockHealth data-text="VsockHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=70)*
<p>Health information for the USB VSOCK function subsystem.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VsockHealth.status">
<td><h3 id="VsockHealth.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#FunctionStatus'>FunctionStatus</a></code>
            </td>
            <td><p>Describes the high-level policy and configuration state of the VSOCK function.</p>
</td>
        </tr>
        <tr id="VsockHealth.active_channels">
<td><h3 id="VsockHealth.active_channels" class="add-link hide-from-toc">2</h3></td>
            <td><code>active_channels</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of currently active or open multiplexed VSOCK socket channels. If unknown or
unsupported by the function driver, this field is absent (None).</p>
</td>
        </tr>
        <tr id="VsockHealth.details">
<td><h3 id="VsockHealth.details" class="add-link hide-from-toc">3</h3></td>
            <td><code>details</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Provides additional diagnostic details or state description.</p>
</td>
        </tr>
        <tr id="VsockHealth.online">
<td><h3 id="VsockHealth.online" class="add-link hide-from-toc">4</h3></td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the underlying VSOCK transport driver is actively online and ready for traffic.
In contrast to <code>status == CONNECTED</code> (which indicates the USB function is configured on the bus),
<code>online</code> indicates that the VSOCK service is bound and ready to accept connections.</p>
</td>
        </tr>
        <tr id="VsockHealth.driver_state">
<td><h3 id="VsockHealth.driver_state" class="add-link hide-from-toc">5</h3></td>
            <td><code>driver_state</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Describes the runtime execution state reported by the VSOCK function driver
(e.g. "Unconfigured", "Running").</p>
</td>
        </tr>
</table>

### XhciHealth  {#XhciHealth data-text="XhciHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=134)*
<p>Health and runtime statistics for an active xHCI host controller.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="XhciHealth.status">
<td><h3 id="XhciHealth.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#FunctionStatus'>FunctionStatus</a></code>
            </td>
            <td><p>High-level availability status of the xHCI host controller. <code>CONNECTED</code> indicates the xHCI
driver is bound and initialized, regardless of whether any USB devices are attached.</p>
</td>
        </tr>
        <tr id="XhciHealth.hci_version">
<td><h3 id="XhciHealth.hci_version" class="add-link hide-from-toc">2</h3></td>
            <td><code>hci_version</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Binary-coded decimal xHCI interface version (for example, <code>0x0110</code> for xHCI 1.10).</p>
</td>
        </tr>
        <tr id="XhciHealth.max_ports">
<td><h3 id="XhciHealth.max_ports" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_ports</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum number of root hub ports reported by <code>HCSPARAMS1</code>.</p>
</td>
        </tr>
        <tr id="XhciHealth.max_device_slots">
<td><h3 id="XhciHealth.max_device_slots" class="add-link hide-from-toc">4</h3></td>
            <td><code>max_device_slots</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum number of device slots reported by <code>HCSPARAMS1</code>.</p>
</td>
        </tr>
        <tr id="XhciHealth.max_interrupters">
<td><h3 id="XhciHealth.max_interrupters" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_interrupters</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum number of interrupters reported by <code>HCSPARAMS1</code>.</p>
</td>
        </tr>
        <tr id="XhciHealth.has_64_bit_addressing">
<td><h3 id="XhciHealth.has_64_bit_addressing" class="add-link hide-from-toc">6</h3></td>
            <td><code>has_64_bit_addressing</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the controller supports 64-bit addressing (<code>HCCPARAMS1.AC64</code>).</p>
</td>
        </tr>
        <tr id="XhciHealth.context_size_bytes">
<td><h3 id="XhciHealth.context_size_bytes" class="add-link hide-from-toc">7</h3></td>
            <td><code>context_size_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device context size in bytes (32 or 64, from <code>HCCPARAMS1.CSZ</code>).</p>
</td>
        </tr>
        <tr id="XhciHealth.total_irqs">
<td><h3 id="XhciHealth.total_irqs" class="add-link hide-from-toc">8</h3></td>
            <td><code>total_irqs</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Sum of interrupt requests serviced across all active interrupters.</p>
</td>
        </tr>
        <tr id="XhciHealth.total_event_trbs">
<td><h3 id="XhciHealth.total_event_trbs" class="add-link hide-from-toc">9</h3></td>
            <td><code>total_event_trbs</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Sum of event TRBs processed across all active interrupters.</p>
</td>
        </tr>
        <tr id="XhciHealth.port_status_change_events">
<td><h3 id="XhciHealth.port_status_change_events" class="add-link hide-from-toc">10</h3></td>
            <td><code>port_status_change_events</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Sum of port status change events observed across all active interrupters.</p>
</td>
        </tr>
        <tr id="XhciHealth.host_controller_events">
<td><h3 id="XhciHealth.host_controller_events" class="add-link hide-from-toc">11</h3></td>
            <td><code>host_controller_events</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Sum of host controller error or status events observed across all active interrupters.</p>
</td>
        </tr>
        <tr id="XhciHealth.devices">
<td><h3 id="XhciHealth.devices" class="add-link hide-from-toc">12</h3></td>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HostDeviceInfo'>HostDeviceInfo</a>&gt;:255</code>
            </td>
            <td><p>USB devices currently enumerated by the xHCI controller, ordered by <code>slot_id</code>.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Configuration_ConnectCable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_ConnectCable_Result data-text="Configuration_ConnectCable_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=281)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_ConnectCable_Result.response">
<td><h3 id="Configuration_ConnectCable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_ConnectCable_Response'>Configuration_ConnectCable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_ConnectCable_Result.err">
<td><h3 id="Configuration_ConnectCable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_ConnectCable_Result.framework_err">
<td><h3 id="Configuration_ConnectCable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Configuration_DisconnectCable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_DisconnectCable_Result data-text="Configuration_DisconnectCable_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=276)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_DisconnectCable_Result.response">
<td><h3 id="Configuration_DisconnectCable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_DisconnectCable_Response'>Configuration_DisconnectCable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_DisconnectCable_Result.err">
<td><h3 id="Configuration_DisconnectCable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_DisconnectCable_Result.framework_err">
<td><h3 id="Configuration_DisconnectCable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Configuration_GetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_GetConfiguration_Result data-text="Configuration_GetConfiguration_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=222)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_GetConfiguration_Result.response">
<td><h3 id="Configuration_GetConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_GetConfiguration_Response'>Configuration_GetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_GetConfiguration_Result.err">
<td><h3 id="Configuration_GetConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_GetConfiguration_Result.framework_err">
<td><h3 id="Configuration_GetConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Configuration_SetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_SetConfiguration_Result data-text="Configuration_SetConfiguration_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=249)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_SetConfiguration_Result.response">
<td><h3 id="Configuration_SetConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_SetConfiguration_Response'>Configuration_SetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_SetConfiguration_Result.err">
<td><h3 id="Configuration_SetConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_SetConfiguration_Result.framework_err">
<td><h3 id="Configuration_SetConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ControllerDetails [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ControllerDetails data-text="ControllerDetails"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=163)*
<p>Controller-specific health details for a single USB controller.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerDetails.peripheral">
<td><h3 id="ControllerDetails.peripheral" class="add-link hide-from-toc">1</h3></td>
            <td><code>peripheral</code></td>
            <td>
                <code><a class='link' href='#PeripheralHealth'>PeripheralHealth</a></code>
            </td>
            <td><p>Health and runtime state for a USB peripheral controller and its function drivers.</p>
</td>
        </tr>
        <tr id="ControllerDetails.xhci">
<td><h3 id="ControllerDetails.xhci" class="add-link hide-from-toc">2</h3></td>
            <td><code>xhci</code></td>
            <td>
                <code><a class='link' href='#XhciHealth'>XhciHealth</a></code>
            </td>
            <td><p>Health and runtime statistics for an xHCI host controller.</p>
</td>
        </tr>
</table>

### Health_GetReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Health_GetReport_Result data-text="Health_GetReport_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=195)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Health_GetReport_Result.response">
<td><h3 id="Health_GetReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HealthReport'>HealthReport</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Health_GetReport_Result.err">
<td><h3 id="Health_GetReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Health_GetReport_Result.framework_err">
<td><h3 id="Health_GetReport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_CONTROLLERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=20">MAX_CONTROLLERS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of USB controllers reported in a single health snapshot.</p>
</td>
        </tr>
        <tr id="MAX_DETAILS_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=11">MAX_DETAILS_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_HOST_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=24">MAX_HOST_DEVICES</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of attached USB host devices reported per xHCI controller.
Matches the xHCI architectural limit of 255 device slots (1..=255).</p>
</td>
        </tr>
        <tr id="MAX_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=14">MAX_ID_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum byte length of a port or controller identifier string (such as a driver moniker).</p>
</td>
        </tr>
        <tr id="MAX_PORTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=17">MAX_PORTS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of physical USB ports reported in a single health snapshot.</p>
</td>
        </tr>
</table>
