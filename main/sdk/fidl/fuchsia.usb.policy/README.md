<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.usb.policy

<p>The fuchsia.usb.policy interfaces provide mechanisms for clients to query and monitor
the overall state of USB devices and the USB subsystem, independent of the underlying
hardware driver implementations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=107)*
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
and binding the newly specified functions. The call completes once the peripheral
controller and underlying function drivers are registered and ready.</p>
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=91)*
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=98)*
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=169)*

&lt;EMPTY&gt;

### Configuration_DisconnectCable_Response  {#Configuration_DisconnectCable_Response data-text="Configuration_DisconnectCable_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=164)*

&lt;EMPTY&gt;

### Configuration_GetConfiguration_Response  {#Configuration_GetConfiguration_Response data-text="Configuration_GetConfiguration_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=114)*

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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=137)*

&lt;EMPTY&gt;


## **ENUMS**

### CableStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CableStatus data-text="CableStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=13)*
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

*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=19)*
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


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=28)*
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


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=44)*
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

### HealthReport  {#HealthReport data-text="HealthReport"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=74)*
<p>A snapshot of the USB controller's current status and health.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthReport.state">
<td><h3 id="HealthReport.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.policy/'>fuchsia.hardware.usb.policy</a>/<a class='link' href='../fuchsia.hardware.usb.policy/#DeviceState'>DeviceState</a></code>
            </td>
            <td><p>Describes the current state of the device as defined by the USB 2.0 spec.</p>
</td>
        </tr>
        <tr id="HealthReport.address">
<td><h3 id="HealthReport.address" class="add-link hide-from-toc">2</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The address assigned to the USB device.</p>
</td>
        </tr>
        <tr id="HealthReport.cable_status">
<td><h3 id="HealthReport.cable_status" class="add-link hide-from-toc">3</h3></td>
            <td><code>cable_status</code></td>
            <td>
                <code><a class='link' href='#CableStatus'>CableStatus</a></code>
            </td>
            <td><p>Indicates whether the USB physical cable / <code>VBUS</code> is attached ([CableStatus]).</p>
</td>
        </tr>
        <tr id="HealthReport.adb">
<td><h3 id="HealthReport.adb" class="add-link hide-from-toc">4</h3></td>
            <td><code>adb</code></td>
            <td>
                <code><a class='link' href='#AdbHealth'>AdbHealth</a></code>
            </td>
            <td><p>Describes the health status of the ADB function subsystem ([AdbHealth]).</p>
</td>
        </tr>
        <tr id="HealthReport.cdc_ethernet">
<td><h3 id="HealthReport.cdc_ethernet" class="add-link hide-from-toc">5</h3></td>
            <td><code>cdc_ethernet</code></td>
            <td>
                <code><a class='link' href='#CdcEthernetHealth'>CdcEthernetHealth</a></code>
            </td>
            <td><p>Describes the health status of the CDC Ethernet function subsystem ([CdcEthernetHealth]).</p>
</td>
        </tr>
        <tr id="HealthReport.vsock">
<td><h3 id="HealthReport.vsock" class="add-link hide-from-toc">6</h3></td>
            <td><code>vsock</code></td>
            <td>
                <code><a class='link' href='#VsockHealth'>VsockHealth</a></code>
            </td>
            <td><p>Describes the health status of the VSOCK function subsystem ([VsockHealth]).</p>
</td>
        </tr>
</table>

### VsockHealth  {#VsockHealth data-text="VsockHealth"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=56)*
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


## **UNIONS**

### Configuration_ConnectCable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_ConnectCable_Result data-text="Configuration_ConnectCable_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=169)*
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=164)*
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=114)*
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=137)*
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

### Health_GetReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Health_GetReport_Result data-text="Health_GetReport_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=93)*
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
        <tr id="MAX_DETAILS_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=10">MAX_DETAILS_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
