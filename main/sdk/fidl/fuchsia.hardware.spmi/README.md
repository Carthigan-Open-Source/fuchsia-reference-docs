<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.spmi

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=143)*


### ConnectTarget {#Debug.ConnectTarget}

<p>Connects to the target device with the given ID. Equivalent to connecting to <code>TargetService</code>
via the corresponding driver node.</p>
<p>Returns <code>INVALID_ARGS</code> if <code>target_id</code> is greater than or equal to <code>MAX_TARGETS</code>.
May return an error if there is no such target on the bus; otherwise errors will be returned
when attempting to access the client.</p>



#### Request {#Debug.ConnectTarget_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>target_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#Device'>Device</a></code>
            </td>
        </tr>
</table>


#### Response {#Debug.ConnectTarget_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_ConnectTarget_Result'>Debug_ConnectTarget_Result</a></code>
            </td>
        </tr>
</table>

### GetControllerProperties {#Debug.GetControllerProperties}

<p>Returns the properties of the host SPMI controller.</p>



#### Request {#Debug.GetControllerProperties_Request}

&lt;EMPTY&gt;


#### Response {#Debug.GetControllerProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugGetControllerPropertiesResponse'>DebugGetControllerPropertiesResponse</a></code>
            </td>
        </tr>
</table>

## Device {#Device}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=51)*
<p>Each instance of <code>Device</code> represents a target/secondary SPMI device on a SPMI bus.
To support multiple SPMI devices, multiple nodes must be instantiated.</p>


### CancelWatchControllerWriteCommands {#Device.CancelWatchControllerWriteCommands}

<p>Cancels an pending call to <code>WatchControllerWriteCommands</code>. <code>address</code> and <code>size</code> must
exactly match a previous call to <code>WatchControllerWriteCommands()</code>, otherwise <code>NOT_FOUND</code>
is returned.</p>



#### Request {#Device.CancelWatchControllerWriteCommands_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
</table>


#### Response {#Device.CancelWatchControllerWriteCommands_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_CancelWatchControllerWriteCommands_Result'>Device_CancelWatchControllerWriteCommands_Result</a></code>
            </td>
        </tr>
</table>

### GetProperties {#Device.GetProperties}

<p>Get the properties of the SPMI device.</p>



#### Request {#Device.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Result'>Device_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### RegisterRead {#Device.RegisterRead}

<p>Issue register read commands to the SPMI device.
The implementation may choose which SPMI variation (e.g. extended, long) to use.
When successful, it returns <code>size_bytes</code> in <code>data</code> read contiguously starting from
<code>address</code> in the device.</p>



#### Request {#Device.RegisterRead_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>size_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.RegisterRead_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterRead_Result'>Device_RegisterRead_Result</a></code>
            </td>
        </tr>
</table>

### RegisterWrite {#Device.RegisterWrite}

<p>Issue register write commands to the SPMI device.
The implementation may choose which SPMI variation (e.g. extended, long) to use.
When this command is successful, <code>data</code> will be written contiguously starting from
<code>address</code> in the device.</p>



#### Request {#Device.RegisterWrite_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.RegisterWrite_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterWrite_Result'>Device_RegisterWrite_Result</a></code>
            </td>
        </tr>
</table>

### WatchControllerWriteCommands {#Device.WatchControllerWriteCommands}

<p>Hanging-get method to receive controller write commands from the device. <code>address</code> and
<code>size</code> specify the register range to monitor for commands. Multiple overlapping calls to
this method are not allowed.
Returns <code>INVALID_ARGS</code> if <code>address</code> or <code>size</code> are invalid, or <code>BAD_STATE</code> if another call
is pending for this register range. Returns <code>CANCELED</code> if
<code>CancelWatchControllerWriteCommands()</code> was called for this register range.</p>
<p>If this method is meant to keep the system awake (prevents suspension) while watch is setup,
use the passed-in <code>setup_wake_lease</code> <code>LeaseToken</code>. Then, when the watch is triggered this
method will return a second <code>wake_lease</code> <code>LeaseToken</code> to prevent suspension.</p>
<p>These keep alive wake lease tokens are provided by the Power Framework's System Activity
Governor. A driver supporting keep alive must be able to get <code>wake_lease</code> from System
Activity Governor.</p>
<p>When <code>wake_lease</code> is closed, then the created wake lease keeping the system from suspending
at the time of watch triggering is dropped. Hence, to guarantee that the system is not
suspended by the Power Framework a client must either keep this <code>wake_lease</code> for as long as
the system needs to stay awake, or a client must get its own wake lease from the Power
Framework before it drops <code>wake_lease</code> to prevent suspension.</p>



#### Request {#Device.WatchControllerWriteCommands_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>setup_wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.WatchControllerWriteCommands_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WatchControllerWriteCommands_Result'>Device_WatchControllerWriteCommands_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Debug_ConnectTarget_Response  {#Debug_ConnectTarget_Response data-text="Debug_ConnectTarget_Response"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=153)*

&lt;EMPTY&gt;

### Device_CancelWatchControllerWriteCommands_Response  {#Device_CancelWatchControllerWriteCommands_Response data-text="Device_CancelWatchControllerWriteCommands_Response"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=128)*

&lt;EMPTY&gt;

### Device_RegisterRead_Response  {#Device_RegisterRead_Response data-text="Device_RegisterRead_Response"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=59)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_RegisterRead_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_RegisterWrite_Response  {#Device_RegisterWrite_Response data-text="Device_RegisterWrite_Response"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=70)*

&lt;EMPTY&gt;

### Device_WatchControllerWriteCommands_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_WatchControllerWriteCommands_Response data-text="Device_WatchControllerWriteCommands_Response"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=117)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_WatchControllerWriteCommands_Response.writes">
            <td><code>writes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Register8'>Register8</a>&gt;:256</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_WatchControllerWriteCommands_Response.wake_lease">
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Register8  {#Register8 data-text="Register8"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=43)*
<p>A single register read from or written to with an SPMI command that uses an 8-bit address.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Register8.address">
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Register8.data">
            <td><code>data</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DriverError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriverError data-text="DriverError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=17)*
<p>Errors that this driver may return.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DriverError.INTERNAL">
<td><h3 id="DriverError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>The driver encountered an otherwise unspecified error while performing the operation.</p>
</td>
        </tr>
        <tr id="DriverError.NOT_SUPPORTED">
<td><h3 id="DriverError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The operation is not implemented, supported, or enabled.</p>
</td>
        </tr>
        <tr id="DriverError.INVALID_ARGS">
<td><h3 id="DriverError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>An argument is invalid.</p>
</td>
        </tr>
        <tr id="DriverError.BAD_STATE">
<td><h3 id="DriverError.BAD_STATE" class="add-link hide-from-toc">BAD_STATE</h3></td>
            <td><code>4</code></td>
            <td><p>The operation failed because the current state of the driver does not allow it, or a
precondition of the operation is not satisfied.</p>
</td>
        </tr>
        <tr id="DriverError.IO_REFUSED">
<td><h3 id="DriverError.IO_REFUSED" class="add-link hide-from-toc">IO_REFUSED</h3></td>
            <td><code>5</code></td>
            <td><p>The device returned a NACK (negative Acknowledgment).
The client may retry the operation after a NACK was sent for instance due to a parity error.</p>
</td>
        </tr>
        <tr id="DriverError.CANCELED">
<td><h3 id="DriverError.CANCELED" class="add-link hide-from-toc">CANCELED</h3></td>
            <td><code>6</code></td>
            <td><p>The hanging-get method was canceled.</p>
</td>
        </tr>
        <tr id="DriverError.NOT_FOUND">
<td><h3 id="DriverError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>7</code></td>
            <td><p>No pending hanging-get method was found for the given arguments.</p>
</td>
        </tr>
</table>


## **TABLES**

### ControllerInfo  {#ControllerInfo data-text="ControllerInfo"}


*Defined in [fuchsia.hardware.spmi/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/metadata.fidl;l=38)*
<p><code>ControllerInfo</code> is passed to SPMI controller drivers via metadata.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerInfo.id">
<td><h3 id="ControllerInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board-specific controller ID. Optional.</p>
</td>
        </tr>
        <tr id="ControllerInfo.targets">
<td><h3 id="ControllerInfo.targets" class="add-link hide-from-toc">2</h3></td>
            <td><code>targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TargetInfo'>TargetInfo</a>&gt;:16</code>
            </td>
            <td><p>SPMI target devices on this bus. Optional.</p>
</td>
        </tr>
</table>

### DebugGetControllerPropertiesResponse  {#DebugGetControllerPropertiesResponse data-text="DebugGetControllerPropertiesResponse"}


*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=156)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugGetControllerPropertiesResponse.name">
<td><h3 id="DebugGetControllerPropertiesResponse.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>User friendly string for the controller name. If not set, the controller name is
unknown. If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### Device_GetProperties_Response  {#Device_GetProperties_Response data-text="Device_GetProperties_Response"}


*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=73)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetProperties_Response.sid">
<td><h3 id="Device_GetProperties_Response.sid" class="add-link hide-from-toc">1</h3></td>
            <td><code>sid</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Unique SPMI target/secondary identifier, corresponds to the SPMI specification sid.
Up to 16 secondaries are identifed with an id from 0 to 15 inclusive.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="Device_GetProperties_Response.name">
<td><h3 id="Device_GetProperties_Response.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>User friendly string for the device name. If not set, the device name is unknown.
If included, this string must be non-empty.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="Device_GetProperties_Response.register_width_bytes">
<td><h3 id="Device_GetProperties_Response.register_width_bytes" class="add-link hide-from-toc">3</h3></td>
            <td><code>register_width_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Width in bytes of each register in the device. If not set, the register width
defaults to 1 byte.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### SubTargetInfo  {#SubTargetInfo data-text="SubTargetInfo"}


*Defined in [fuchsia.hardware.spmi/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/metadata.fidl;l=10)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SubTargetInfo.address">
<td><h3 id="SubTargetInfo.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The SPMI base register address. Accesses to this sub-target will be restricted to the range
[0, <code>size</code>) and offset by <code>address</code>. Required.</p>
</td>
        </tr>
        <tr id="SubTargetInfo.size">
<td><h3 id="SubTargetInfo.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size of the SPMI register region accessible to this sub-target. The sum of <code>address</code> and
<code>size</code> must be less than or equal to 65536. Required.</p>
</td>
        </tr>
        <tr id="SubTargetInfo.name">
<td><h3 id="SubTargetInfo.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The name of this sub-target to be used for bind properties. Optional.</p>
</td>
        </tr>
        <tr id="SubTargetInfo.display_name">
<td><h3 id="SubTargetInfo.display_name" class="add-link hide-from-toc">4</h3></td>
            <td><code>display_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A human-readable name for this sub-target. Optional.</p>
</td>
        </tr>
        <tr id="SubTargetInfo.global_id">
<td><h3 id="SubTargetInfo.global_id" class="add-link hide-from-toc">5</h3></td>
            <td><code>global_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Globally unique ID across all SPMI sub-targets. Required.</p>
</td>
        </tr>
</table>

### TargetInfo  {#TargetInfo data-text="TargetInfo"}


*Defined in [fuchsia.hardware.spmi/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/metadata.fidl;l=25)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TargetInfo.id">
<td><h3 id="TargetInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>SPMI target ID in [0, <code>MAX_TARGETS</code>), unique for this controller. Required.</p>
</td>
        </tr>
        <tr id="TargetInfo.sub_targets">
<td><h3 id="TargetInfo.sub_targets" class="add-link hide-from-toc">2</h3></td>
            <td><code>sub_targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SubTargetInfo'>SubTargetInfo</a>&gt;:65536</code>
            </td>
            <td><p>Sub-target register regions within this target. Optional.</p>
</td>
        </tr>
        <tr id="TargetInfo.name">
<td><h3 id="TargetInfo.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The name of this target to be used for bind properties. Optional.</p>
</td>
        </tr>
        <tr id="TargetInfo.display_name">
<td><h3 id="TargetInfo.display_name" class="add-link hide-from-toc">4</h3></td>
            <td><code>display_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A human-readable name for this target. Optional.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Debug_ConnectTarget_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_ConnectTarget_Result data-text="Debug_ConnectTarget_Result"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=153)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_ConnectTarget_Result.response">
<td><h3 id="Debug_ConnectTarget_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_ConnectTarget_Response'>Debug_ConnectTarget_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_ConnectTarget_Result.err">
<td><h3 id="Debug_ConnectTarget_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_CancelWatchControllerWriteCommands_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_CancelWatchControllerWriteCommands_Result data-text="Device_CancelWatchControllerWriteCommands_Result"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=128)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_CancelWatchControllerWriteCommands_Result.response">
<td><h3 id="Device_CancelWatchControllerWriteCommands_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_CancelWatchControllerWriteCommands_Response'>Device_CancelWatchControllerWriteCommands_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_CancelWatchControllerWriteCommands_Result.err">
<td><h3 id="Device_CancelWatchControllerWriteCommands_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_CancelWatchControllerWriteCommands_Result.framework_err">
<td><h3 id="Device_CancelWatchControllerWriteCommands_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetProperties_Result data-text="Device_GetProperties_Result"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=73)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetProperties_Result.response">
<td><h3 id="Device_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Response'>Device_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetProperties_Result.framework_err">
<td><h3 id="Device_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RegisterRead_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RegisterRead_Result data-text="Device_RegisterRead_Result"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=59)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RegisterRead_Result.response">
<td><h3 id="Device_RegisterRead_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterRead_Response'>Device_RegisterRead_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterRead_Result.err">
<td><h3 id="Device_RegisterRead_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterRead_Result.framework_err">
<td><h3 id="Device_RegisterRead_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RegisterWrite_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RegisterWrite_Result data-text="Device_RegisterWrite_Result"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=70)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RegisterWrite_Result.response">
<td><h3 id="Device_RegisterWrite_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterWrite_Response'>Device_RegisterWrite_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterWrite_Result.err">
<td><h3 id="Device_RegisterWrite_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterWrite_Result.framework_err">
<td><h3 id="Device_RegisterWrite_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WatchControllerWriteCommands_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_WatchControllerWriteCommands_Result data-text="Device_WatchControllerWriteCommands_Result"}
*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=117)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WatchControllerWriteCommands_Result.response">
<td><h3 id="Device_WatchControllerWriteCommands_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WatchControllerWriteCommands_Response'>Device_WatchControllerWriteCommands_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WatchControllerWriteCommands_Result.err">
<td><h3 id="Device_WatchControllerWriteCommands_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WatchControllerWriteCommands_Result.framework_err">
<td><h3 id="Device_WatchControllerWriteCommands_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_CONTROLLER_WRITE_COMMANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=14">MAX_CONTROLLER_WRITE_COMMANDS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>An arbitrary limit on the number of register writes that can be returned to
<code>WatchControllerWriteCommands()</code>.</p>
</td>
        </tr>
        <tr id="MAX_SPMI_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=10">MAX_SPMI_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the SPMI device name.</p>
</td>
        </tr>
        <tr id="MAX_SUB_TARGETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/metadata.fidl;l=8">MAX_SUB_TARGETS</a></td>
                <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_TARGETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/metadata.fidl;l=7">MAX_TARGETS</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### DebugService {#DebugService data-text="DebugService"}

*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=167)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=168">device</a></td>
            <td>
                <code>fuchsia.hardware.spmi/Debug</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### SubTargetService {#SubTargetService data-text="SubTargetService"}

*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=139)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=140">device</a></td>
            <td>
                <code>fuchsia.hardware.spmi/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### TargetService {#TargetService data-text="TargetService"}

*Defined in [fuchsia.hardware.spmi/spmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=133)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spmi/spmi.fidl;l=134">device</a></td>
            <td>
                <code>fuchsia.hardware.spmi/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
