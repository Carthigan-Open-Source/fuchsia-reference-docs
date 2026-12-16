<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.google.nanohub

<p>The <code>fuchsia.hardware.google.nanohub</code> library defines the display protocol for
interacting with a display driver connected to a microcontroller unit (MCU).
This interface targets a specific piece of hardware, and may be revised in the future,
and aims to be an exact translation of an existing API.</p>
<p>This protocol provides methods to:</p>
<ul>
<li>Query the current operational mode and state of the display.</li>
<li>Retrieve synchronization information, including brightness levels for
different modes.</li>
<li>Select the active display from a predefined set of options.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## DataChannel {#DataChannel}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=121)*
<p>DataChannel Implementation</p>


### GetIdentifier {#DataChannel.GetIdentifier}

<p>Returns the identifier associated with this connection.</p>



#### Request {#DataChannel.GetIdentifier_Request}

&lt;EMPTY&gt;


#### Response {#DataChannel.GetIdentifier_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataChannel_GetIdentifier_Result'>DataChannel_GetIdentifier_Result</a></code>
            </td>
        </tr>
</table>

### Read {#DataChannel.Read}

<p>The call will return the next datagram to be read from the channel.
If there is more data to be read, SIGNAL_READABLE will remain asserted
after this call returns.</p>



#### Request {#DataChannel.Read_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataChannelReadRequest'>DataChannelReadRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DataChannel.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataChannel_Read_Result'>DataChannel_Read_Result</a></code>
            </td>
        </tr>
</table>

### Register {#DataChannel.Register}

<p>Set event used to signal device state. Discards existing event
after having transferred device state to the new event.
This must be called before invoking Read or Write, and can fail with
ZX_ERR_NO_RESOURCES if the underlying channel is busy.</p>



#### Request {#DataChannel.Register_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DataChannel.Register_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataChannel_Register_Result'>DataChannel_Register_Result</a></code>
            </td>
        </tr>
</table>

### Write {#DataChannel.Write}

<p>The call will return once the data is fully committed.</p>
<p>If the driver is not ready for a write, it will return
ZX_ERR_NO_RESOURCES and the caller should await SIGNAL_WRITABLE to be
asserted.</p>



#### Request {#DataChannel.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataChannelWriteRequest'>DataChannelWriteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DataChannel.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataChannel_Write_Result'>DataChannel_Write_Result</a></code>
            </td>
        </tr>
</table>

## Device {#Device}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=41)*
<p>Client is expected to pass the vmo handle to nanohub when issuing a DownloadFirmware request.</p>


### DownloadFirmware {#Device.DownloadFirmware}

<p>Request to sent to nanohub to load the firmware.</p>



#### Request {#Device.DownloadFirmware_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>firmware</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.DownloadFirmware_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DownloadFirmware_Result'>Device_DownloadFirmware_Result</a></code>
            </td>
        </tr>
</table>

### GetFirmwareName {#Device.GetFirmwareName}

<p>The name of the firmware binary running on the MCU.</p>



#### Request {#Device.GetFirmwareName_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetFirmwareName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>firmware_name</code></td>
            <td>
                <code><a class='link' href='#FirmwareName'>FirmwareName</a></code>
            </td>
        </tr>
</table>

### GetFirmwareVersion {#Device.GetFirmwareVersion}

<p>The version of the firmware binary running on the MCU.</p>



#### Request {#Device.GetFirmwareVersion_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetFirmwareVersion_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>version_info</code></td>
            <td>
                <code><a class='link' href='#McuVersionInfo'>McuVersionInfo</a></code>
            </td>
        </tr>
</table>

### GetTimeSync {#Device.GetTimeSync}

<p>The time since boot recorded by the AP and the MCU.</p>



#### Request {#Device.GetTimeSync_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetTimeSync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetTimeSync_Result'>Device_GetTimeSync_Result</a></code>
            </td>
        </tr>
</table>

### GetWakeUpEventDuration {#Device.GetWakeUpEventDuration}

<p>Get the current duration of time the MCU will remain awake.</p>



#### Request {#Device.GetWakeUpEventDuration_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetWakeUpEventDuration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetWakeUpEventDuration_Result'>Device_GetWakeUpEventDuration_Result</a></code>
            </td>
        </tr>
</table>

### HardwareReset {#Device.HardwareReset}

<p>Initiates a hardware reset.</p>



#### Request {#Device.HardwareReset_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>isp_pin_0</code></td>
            <td>
                <code><a class='link' href='#PinState'>PinState</a></code>
            </td>
        </tr>
        <tr>
            <td><code>isp_pin_1</code></td>
            <td>
                <code><a class='link' href='#PinState'>PinState</a></code>
            </td>
        </tr>
        <tr>
            <td><code>isp_pin_2</code></td>
            <td>
                <code><a class='link' href='#PinState'>PinState</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.HardwareReset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_HardwareReset_Result'>Device_HardwareReset_Result</a></code>
            </td>
        </tr>
</table>

### SetWakeLock {#Device.SetWakeLock}

<p>Set an MCU wake lock request to prevent the MCU from entering a low-power state.</p>



#### Request {#Device.SetWakeLock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#McuWakeLockValue'>McuWakeLockValue</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.SetWakeLock_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetWakeLock_Result'>Device_SetWakeLock_Result</a></code>
            </td>
        </tr>
</table>

### SetWakeUpEventDuration {#Device.SetWakeUpEventDuration}

<p>Set a duration of time for the MCU to remain awake.</p>



#### Request {#Device.SetWakeUpEventDuration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.SetWakeUpEventDuration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetWakeUpEventDuration_Result'>Device_SetWakeUpEventDuration_Result</a></code>
            </td>
        </tr>
</table>

## DisplayDevice {#DisplayDevice}
*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=52)*
<p>Protocol for interacting with the Google-specific display hardware.</p>


### GetDisplayInfo {#DisplayDevice.GetDisplayInfo}

<p>Gets synchronization information for the display. This can include
the display's mode, panel mode, and brightness levels.</p>



#### Request {#DisplayDevice.GetDisplayInfo_Request}

&lt;EMPTY&gt;


#### Response {#DisplayDevice.GetDisplayInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayDevice_GetDisplayInfo_Result'>DisplayDevice_GetDisplayInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetDisplaySelect {#DisplayDevice.GetDisplaySelect}

<p>Gets the current display owner, which is either the AP (Application
Processor) or the MCU (Microcontroller Unit).</p>



#### Request {#DisplayDevice.GetDisplaySelect_Request}

&lt;EMPTY&gt;


#### Response {#DisplayDevice.GetDisplaySelect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayDevice_GetDisplaySelect_Result'>DisplayDevice_GetDisplaySelect_Result</a></code>
            </td>
        </tr>
</table>

### GetDisplayState {#DisplayDevice.GetDisplayState}

<p>Gets the current state of the display.</p>



#### Request {#DisplayDevice.GetDisplayState_Request}

&lt;EMPTY&gt;


#### Response {#DisplayDevice.GetDisplayState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayDevice_GetDisplayState_Result'>DisplayDevice_GetDisplayState_Result</a></code>
            </td>
        </tr>
</table>

### SetDisplaySelect {#DisplayDevice.SetDisplaySelect}

<p>Sets the display owner to be either the AP (Application Processor) or
the MCU (Microcontroller Unit).</p>



#### Request {#DisplayDevice.SetDisplaySelect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayDeviceSetDisplaySelectRequest'>DisplayDeviceSetDisplaySelectRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DisplayDevice.SetDisplaySelect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayDevice_SetDisplaySelect_Result'>DisplayDevice_SetDisplaySelect_Result</a></code>
            </td>
        </tr>
</table>

## HangingDataChannel {#HangingDataChannel}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=85)*
<p>Provides a bound / connected session to a particular DataChannel. New connections should use the
UnboundHangingDataChannel to open a session of this procotol.
Calls to Read() on a HangingDataChannel will operate as a Hanging-Get, only returning once data
becomes available.</p>


### Read {#HangingDataChannel.Read}

<p>The call will return the next datagram to be read from the channel.
This call has hanging get semantics and will return once data is available.</p>



#### Request {#HangingDataChannel.Read_Request}

&lt;EMPTY&gt;


#### Response {#HangingDataChannel.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HangingDataChannel_Read_Result'>HangingDataChannel_Read_Result</a></code>
            </td>
        </tr>
</table>

### Write {#HangingDataChannel.Write}

<p>The call will return once the data is fully committed.</p>
<p>If the driver is not ready for a write, it will return
ZX_ERR_NO_RESOURCES</p>



#### Request {#HangingDataChannel.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HangingDataChannelWriteRequest'>HangingDataChannelWriteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#HangingDataChannel.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HangingDataChannel_Write_Result'>HangingDataChannel_Write_Result</a></code>
            </td>
        </tr>
</table>

## LifecycleObserver {#LifecycleObserver}
*Defined in [fuchsia.hardware.google.nanohub/lifecycle.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/lifecycle.fidl;l=19)*
<p>Observer interface for lifecycle events.</p>


### OnLifecycleChange {#LifecycleObserver.OnLifecycleChange}

<p>Called when the lifecycle state changes.</p>




#### Response {#LifecycleObserver.OnLifecycleChange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#LifecycleEvent'>LifecycleEvent</a></code>
            </td>
        </tr>
</table>

## UnboundHangingDataChannel {#UnboundHangingDataChannel}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=68)*


### Bind {#UnboundHangingDataChannel.Bind}

<p>Returns a bound client
Will return ZX_ERR_ALREADY_BOUND if no instances are available</p>



#### Request {#UnboundHangingDataChannel.Bind_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UnboundHangingDataChannelBindRequest'>UnboundHangingDataChannelBindRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#UnboundHangingDataChannel.Bind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UnboundHangingDataChannel_Bind_Result'>UnboundHangingDataChannel_Bind_Result</a></code>
            </td>
        </tr>
</table>

### GetIdentifier {#UnboundHangingDataChannel.GetIdentifier}

<p>Returns the identifier associated with this connection.</p>



#### Request {#UnboundHangingDataChannel.GetIdentifier_Request}

&lt;EMPTY&gt;


#### Response {#UnboundHangingDataChannel.GetIdentifier_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UnboundHangingDataChannel_GetIdentifier_Result'>UnboundHangingDataChannel_GetIdentifier_Result</a></code>
            </td>
        </tr>
</table>

## UnboundWaitableDataChannel {#UnboundWaitableDataChannel}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=28)*
<p>Provides both service instance disambiguation as well as a notion of a disconnected data channel
via bind interface. Callers should use this protocol to acquire a bound WaitableDataChannel.</p>


### Bind {#UnboundWaitableDataChannel.Bind}

<p>Set event used to signal device state, using the signals above,
and returns a bound client.
Will return ZX_ERR_ALREADY_BOUND if no instances are available.</p>



#### Request {#UnboundWaitableDataChannel.Bind_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UnboundWaitableDataChannelBindRequest'>UnboundWaitableDataChannelBindRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#UnboundWaitableDataChannel.Bind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UnboundWaitableDataChannel_Bind_Result'>UnboundWaitableDataChannel_Bind_Result</a></code>
            </td>
        </tr>
</table>

### GetIdentifier {#UnboundWaitableDataChannel.GetIdentifier}

<p>Returns the identifier associated with this connection.</p>



#### Request {#UnboundWaitableDataChannel.GetIdentifier_Request}

&lt;EMPTY&gt;


#### Response {#UnboundWaitableDataChannel.GetIdentifier_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UnboundWaitableDataChannel_GetIdentifier_Result'>UnboundWaitableDataChannel_GetIdentifier_Result</a></code>
            </td>
        </tr>
</table>

## WaitableDataChannel {#WaitableDataChannel}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=47)*
<p>Provides a bound / connected session to a particular DataChannel. New connections should use the
UnboundWaitableDataChannel to open a session of this procotol.
Calls to Read() on a WaitableDataChannel will operate as a non-blocking operation. Callers
will need to use the event exchanged in the Bind() call to flag when data is available to read</p>


### Read {#WaitableDataChannel.Read}

<p>The call will return the next datagram to be read from the channel.
If there is more data to be read, SIGNAL_READABLE will remain asserted
after this call returns.
If there is no data to be read, this call will return ZX_ERR_SHOULD_WAIT</p>



#### Request {#WaitableDataChannel.Read_Request}

&lt;EMPTY&gt;


#### Response {#WaitableDataChannel.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WaitableDataChannel_Read_Result'>WaitableDataChannel_Read_Result</a></code>
            </td>
        </tr>
</table>

### Write {#WaitableDataChannel.Write}

<p>The call will return once the data is fully committed.</p>
<p>If the driver is not ready for a write, it will return
ZX_ERR_NO_RESOURCES and the caller should await SIGNAL_WRITABLE to be
asserted.</p>



#### Request {#WaitableDataChannel.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WaitableDataChannelWriteRequest'>WaitableDataChannelWriteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WaitableDataChannel.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WaitableDataChannel_Write_Result'>WaitableDataChannel_Write_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### DataChannel_Register_Response  {#DataChannel_Register_Response data-text="DataChannel_Register_Response"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=128)*

&lt;EMPTY&gt;

### DataChannel_Write_Response  {#DataChannel_Write_Response data-text="DataChannel_Write_Response"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=155)*

&lt;EMPTY&gt;

### Device_DownloadFirmware_Response  {#Device_DownloadFirmware_Response data-text="Device_DownloadFirmware_Response"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=48)*

&lt;EMPTY&gt;

### Device_GetWakeUpEventDuration_Response  {#Device_GetWakeUpEventDuration_Response data-text="Device_GetWakeUpEventDuration_Response"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=69)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetWakeUpEventDuration_Response.duration">
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_HardwareReset_Response  {#Device_HardwareReset_Response data-text="Device_HardwareReset_Response"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=79)*

&lt;EMPTY&gt;

### Device_SetWakeLock_Response  {#Device_SetWakeLock_Response data-text="Device_SetWakeLock_Response"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=66)*

&lt;EMPTY&gt;

### Device_SetWakeUpEventDuration_Response  {#Device_SetWakeUpEventDuration_Response data-text="Device_SetWakeUpEventDuration_Response"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=76)*

&lt;EMPTY&gt;

### DisplayDevice_SetDisplaySelect_Response  {#DisplayDevice_SetDisplaySelect_Response data-text="DisplayDevice_SetDisplaySelect_Response"}
*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=67)*

&lt;EMPTY&gt;

### HangingDataChannel_Write_Response  {#HangingDataChannel_Write_Response data-text="HangingDataChannel_Write_Response"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=99)*

&lt;EMPTY&gt;

### HardwareResetPinStates  {#HardwareResetPinStates data-text="HardwareResetPinStates"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=33)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HardwareResetPinStates.isp_pin_0">
            <td><code>isp_pin_0</code></td>
            <td>
                <code><a class='link' href='#PinState'>PinState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HardwareResetPinStates.isp_pin_1">
            <td><code>isp_pin_1</code></td>
            <td>
                <code><a class='link' href='#PinState'>PinState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HardwareResetPinStates.isp_pin_2">
            <td><code>isp_pin_2</code></td>
            <td>
                <code><a class='link' href='#PinState'>PinState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### McuVersionInfo  {#McuVersionInfo data-text="McuVersionInfo"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=10)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="McuVersionInfo.hardware_type">
            <td><code>hardware_type</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="McuVersionInfo.hardware_version">
            <td><code>hardware_version</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="McuVersionInfo.bootloader_version">
            <td><code>bootloader_version</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="McuVersionInfo.os_version">
            <td><code>os_version</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="McuVersionInfo.variant_version">
            <td><code>variant_version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnboundHangingDataChannel_Bind_Response  {#UnboundHangingDataChannel_Bind_Response data-text="UnboundHangingDataChannel_Bind_Response"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=73)*

&lt;EMPTY&gt;

### UnboundWaitableDataChannel_Bind_Response  {#UnboundWaitableDataChannel_Bind_Response data-text="UnboundWaitableDataChannel_Bind_Response"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=35)*

&lt;EMPTY&gt;

### WaitableDataChannel_Write_Response  {#WaitableDataChannel_Write_Response data-text="WaitableDataChannel_Write_Response"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=63)*

&lt;EMPTY&gt;


## **ENUMS**

### DisplayMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DisplayMode data-text="DisplayMode"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=9)*
<p>Represents the various modes the MCU display can be in.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DisplayMode.NONE">
<td><h3 id="DisplayMode.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>The display is not in a known state.</p>
</td>
        </tr>
        <tr id="DisplayMode.INIT">
<td><h3 id="DisplayMode.INIT" class="add-link hide-from-toc">INIT</h3></td>
            <td><code>1</code></td>
            <td><p>The MCU stack is driving the display initializing.</p>
</td>
        </tr>
        <tr id="DisplayMode.OFF">
<td><h3 id="DisplayMode.OFF" class="add-link hide-from-toc">OFF</h3></td>
            <td><code>2</code></td>
            <td><p>The display is off.</p>
</td>
        </tr>
        <tr id="DisplayMode.IDLE">
<td><h3 id="DisplayMode.IDLE" class="add-link hide-from-toc">IDLE</h3></td>
            <td><code>3</code></td>
            <td><p>The display is in an idle, low-power state.</p>
</td>
        </tr>
        <tr id="DisplayMode.ON">
<td><h3 id="DisplayMode.ON" class="add-link hide-from-toc">ON</h3></td>
            <td><code>4</code></td>
            <td><p>The display is on.</p>
</td>
        </tr>
        <tr id="DisplayMode.HIGH_BRIGHTNESS">
<td><h3 id="DisplayMode.HIGH_BRIGHTNESS" class="add-link hide-from-toc">HIGH_BRIGHTNESS</h3></td>
            <td><code>5</code></td>
            <td><p>The display is in a high-brightness mode.</p>
</td>
        </tr>
</table>

### DisplaySelect [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DisplaySelect data-text="DisplaySelect"}
Type: <code>int64</code>

*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=43)*
<p>Selects which processor has ownership of the display.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DisplaySelect.MCU">
<td><h3 id="DisplaySelect.MCU" class="add-link hide-from-toc">MCU</h3></td>
            <td><code>0</code></td>
            <td><p>The MCU (Microcontroller Unit) has control of the display.</p>
</td>
        </tr>
        <tr id="DisplaySelect.AP">
<td><h3 id="DisplaySelect.AP" class="add-link hide-from-toc">AP</h3></td>
            <td><code>1</code></td>
            <td><p>The AP (Application Processor) has control of the display.</p>
</td>
        </tr>
</table>

### LifecycleEvent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LifecycleEvent data-text="LifecycleEvent"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.google.nanohub/lifecycle.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/lifecycle.fidl;l=7)*
<p>Events related to the lifecycle of the MCU.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LifecycleEvent.UNCONFIGURED">
<td><h3 id="LifecycleEvent.UNCONFIGURED" class="add-link hide-from-toc">UNCONFIGURED</h3></td>
            <td><code>0</code></td>
            <td><p>Indicates the MCU is not currently configured.</p>
</td>
        </tr>
        <tr id="LifecycleEvent.START">
<td><h3 id="LifecycleEvent.START" class="add-link hide-from-toc">START</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates the MCU is starting up.</p>
</td>
        </tr>
        <tr id="LifecycleEvent.READY">
<td><h3 id="LifecycleEvent.READY" class="add-link hide-from-toc">READY</h3></td>
            <td><code>2</code></td>
            <td><p>Indicates the MCU is ready to accept commands and data.</p>
</td>
        </tr>
        <tr id="LifecycleEvent.SHUTDOWN">
<td><h3 id="LifecycleEvent.SHUTDOWN" class="add-link hide-from-toc">SHUTDOWN</h3></td>
            <td><code>3</code></td>
            <td><p>Indicates the MCU is shutting down.</p>
</td>
        </tr>
</table>

### McuWakeLockValue [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#McuWakeLockValue data-text="McuWakeLockValue"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=23)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="McuWakeLockValue.RELEASE">
<td><h3 id="McuWakeLockValue.RELEASE" class="add-link hide-from-toc">RELEASE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="McuWakeLockValue.ACQUIRE">
<td><h3 id="McuWakeLockValue.ACQUIRE" class="add-link hide-from-toc">ACQUIRE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### PinState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PinState data-text="PinState"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=28)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PinState.LOW">
<td><h3 id="PinState.LOW" class="add-link hide-from-toc">LOW</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="PinState.HIGH">
<td><h3 id="PinState.HIGH" class="add-link hide-from-toc">HIGH</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### DataChannelReadRequest  {#DataChannelReadRequest data-text="DataChannelReadRequest"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=138)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannelReadRequest.blocking">
<td><h3 id="DataChannelReadRequest.blocking" class="add-link hide-from-toc">1</h3></td>
            <td><code>blocking</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If specified and set to false, then the call will return immediately
if there is no data to read with ZX_ERR_SHOULD_WAIT. Otherwise the
call has hanging get semantics and will return once data is available.</p>
</td>
        </tr>
</table>

### DataChannelWriteRequest  {#DataChannelWriteRequest data-text="DataChannelWriteRequest"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=153)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannelWriteRequest.data">
<td><h3 id="DataChannelWriteRequest.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:255</code>
            </td>
            <td></td>
        </tr>
</table>

### DataChannel_GetIdentifier_Response  {#DataChannel_GetIdentifier_Response data-text="DataChannel_GetIdentifier_Response"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=131)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannel_GetIdentifier_Response.name">
<td><h3 id="DataChannel_GetIdentifier_Response.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
            <td></td>
        </tr>
</table>

### DataChannel_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataChannel_Read_Response data-text="DataChannel_Read_Response"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=143)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannel_Read_Response.data">
<td><h3 id="DataChannel_Read_Response.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:255</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Read_Response.wake_lease">
<td><h3 id="DataChannel_Read_Response.wake_lease" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayDeviceSetDisplaySelectRequest  {#DisplayDeviceSetDisplaySelectRequest data-text="DisplayDeviceSetDisplaySelectRequest"}


*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=65)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayDeviceSetDisplaySelectRequest.display_select">
<td><h3 id="DisplayDeviceSetDisplaySelectRequest.display_select" class="add-link hide-from-toc">1</h3></td>
            <td><code>display_select</code></td>
            <td>
                <code><a class='link' href='#DisplaySelect'>DisplaySelect</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayDevice_GetDisplaySelect_Response  {#DisplayDevice_GetDisplaySelect_Response data-text="DisplayDevice_GetDisplaySelect_Response"}


*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=60)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayDevice_GetDisplaySelect_Response.display_select">
<td><h3 id="DisplayDevice_GetDisplaySelect_Response.display_select" class="add-link hide-from-toc">1</h3></td>
            <td><code>display_select</code></td>
            <td>
                <code><a class='link' href='#DisplaySelect'>DisplaySelect</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayState  {#DisplayState data-text="DisplayState"}


*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=25)*
<p>Represents the current state of the MCU display.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayState.mode">
<td><h3 id="DisplayState.mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#DisplayMode'>DisplayMode</a></code>
            </td>
            <td><p>The current mode of the display.</p>
</td>
        </tr>
</table>

### DisplaySyncInfo  {#DisplaySyncInfo data-text="DisplaySyncInfo"}


*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=31)*
<p>Contains synchronization information for the MCU display.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplaySyncInfo.display_mode">
<td><h3 id="DisplaySyncInfo.display_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>display_mode</code></td>
            <td>
                <code><a class='link' href='#DisplayMode'>DisplayMode</a></code>
            </td>
            <td><p>The current mode of the display.</p>
</td>
        </tr>
        <tr id="DisplaySyncInfo.panel_mode">
<td><h3 id="DisplaySyncInfo.panel_mode" class="add-link hide-from-toc">2</h3></td>
            <td><code>panel_mode</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The current panel mode.</p>
</td>
        </tr>
        <tr id="DisplaySyncInfo.normal_brightness">
<td><h3 id="DisplaySyncInfo.normal_brightness" class="add-link hide-from-toc">3</h3></td>
            <td><code>normal_brightness</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The normal brightness mode brightness level.</p>
</td>
        </tr>
        <tr id="DisplaySyncInfo.always_on_display_brightness">
<td><h3 id="DisplaySyncInfo.always_on_display_brightness" class="add-link hide-from-toc">4</h3></td>
            <td><code>always_on_display_brightness</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The always-on-display brightness level.</p>
</td>
        </tr>
</table>

### HangingDataChannelWriteRequest  {#HangingDataChannelWriteRequest data-text="HangingDataChannelWriteRequest"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=97)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HangingDataChannelWriteRequest.data">
<td><h3 id="HangingDataChannelWriteRequest.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:255</code>
            </td>
            <td></td>
        </tr>
</table>

### HangingDataChannel_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HangingDataChannel_Read_Response data-text="HangingDataChannel_Read_Response"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=88)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HangingDataChannel_Read_Response.data">
<td><h3 id="HangingDataChannel_Read_Response.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:255</code>
            </td>
            <td></td>
        </tr>
        <tr id="HangingDataChannel_Read_Response.wake_lease">
<td><h3 id="HangingDataChannel_Read_Response.wake_lease" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### McuTimeSyncInfo  {#McuTimeSyncInfo data-text="McuTimeSyncInfo"}


*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=18)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="McuTimeSyncInfo.ap_boot_time">
<td><h3 id="McuTimeSyncInfo.ap_boot_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>ap_boot_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="McuTimeSyncInfo.mcu_boot_time">
<td><h3 id="McuTimeSyncInfo.mcu_boot_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>mcu_boot_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundHangingDataChannelBindRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#UnboundHangingDataChannelBindRequest data-text="UnboundHangingDataChannelBindRequest"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=71)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundHangingDataChannelBindRequest.server">
<td><h3 id="UnboundHangingDataChannelBindRequest.server" class="add-link hide-from-toc">1</h3></td>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#HangingDataChannel'>HangingDataChannel</a></code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundHangingDataChannel_GetIdentifier_Response  {#UnboundHangingDataChannel_GetIdentifier_Response data-text="UnboundHangingDataChannel_GetIdentifier_Response"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=76)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundHangingDataChannel_GetIdentifier_Response.name">
<td><h3 id="UnboundHangingDataChannel_GetIdentifier_Response.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundWaitableDataChannelBindRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#UnboundWaitableDataChannelBindRequest data-text="UnboundWaitableDataChannelBindRequest"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=32)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundWaitableDataChannelBindRequest.event">
<td><h3 id="UnboundWaitableDataChannelBindRequest.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundWaitableDataChannelBindRequest.server">
<td><h3 id="UnboundWaitableDataChannelBindRequest.server" class="add-link hide-from-toc">2</h3></td>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#WaitableDataChannel'>WaitableDataChannel</a></code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundWaitableDataChannel_GetIdentifier_Response  {#UnboundWaitableDataChannel_GetIdentifier_Response data-text="UnboundWaitableDataChannel_GetIdentifier_Response"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=38)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundWaitableDataChannel_GetIdentifier_Response.name">
<td><h3 id="UnboundWaitableDataChannel_GetIdentifier_Response.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
            <td></td>
        </tr>
</table>

### WaitableDataChannelWriteRequest  {#WaitableDataChannelWriteRequest data-text="WaitableDataChannelWriteRequest"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=61)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WaitableDataChannelWriteRequest.data">
<td><h3 id="WaitableDataChannelWriteRequest.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:255</code>
            </td>
            <td></td>
        </tr>
</table>

### WaitableDataChannel_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WaitableDataChannel_Read_Response data-text="WaitableDataChannel_Read_Response"}


*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=52)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WaitableDataChannel_Read_Response.data">
<td><h3 id="WaitableDataChannel_Read_Response.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:255</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### DataChannel_GetIdentifier_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataChannel_GetIdentifier_Result data-text="DataChannel_GetIdentifier_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=131)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannel_GetIdentifier_Result.response">
<td><h3 id="DataChannel_GetIdentifier_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataChannel_GetIdentifier_Response'>DataChannel_GetIdentifier_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_GetIdentifier_Result.framework_err">
<td><h3 id="DataChannel_GetIdentifier_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DataChannel_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataChannel_Read_Result data-text="DataChannel_Read_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=143)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannel_Read_Result.response">
<td><h3 id="DataChannel_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataChannel_Read_Response'>DataChannel_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Read_Result.err">
<td><h3 id="DataChannel_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Read_Result.framework_err">
<td><h3 id="DataChannel_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DataChannel_Register_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataChannel_Register_Result data-text="DataChannel_Register_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=128)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannel_Register_Result.response">
<td><h3 id="DataChannel_Register_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataChannel_Register_Response'>DataChannel_Register_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Register_Result.err">
<td><h3 id="DataChannel_Register_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Register_Result.framework_err">
<td><h3 id="DataChannel_Register_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DataChannel_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataChannel_Write_Result data-text="DataChannel_Write_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=155)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataChannel_Write_Result.response">
<td><h3 id="DataChannel_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataChannel_Write_Response'>DataChannel_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Write_Result.err">
<td><h3 id="DataChannel_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataChannel_Write_Result.framework_err">
<td><h3 id="DataChannel_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_DownloadFirmware_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_DownloadFirmware_Result data-text="Device_DownloadFirmware_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=48)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_DownloadFirmware_Result.response">
<td><h3 id="Device_DownloadFirmware_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DownloadFirmware_Response'>Device_DownloadFirmware_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_DownloadFirmware_Result.err">
<td><h3 id="Device_DownloadFirmware_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetTimeSync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetTimeSync_Result data-text="Device_GetTimeSync_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=61)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetTimeSync_Result.response">
<td><h3 id="Device_GetTimeSync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#McuTimeSyncInfo'>McuTimeSyncInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetTimeSync_Result.err">
<td><h3 id="Device_GetTimeSync_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetWakeUpEventDuration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetWakeUpEventDuration_Result data-text="Device_GetWakeUpEventDuration_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetWakeUpEventDuration_Result.response">
<td><h3 id="Device_GetWakeUpEventDuration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetWakeUpEventDuration_Response'>Device_GetWakeUpEventDuration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetWakeUpEventDuration_Result.err">
<td><h3 id="Device_GetWakeUpEventDuration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_HardwareReset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_HardwareReset_Result data-text="Device_HardwareReset_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=79)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_HardwareReset_Result.response">
<td><h3 id="Device_HardwareReset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_HardwareReset_Response'>Device_HardwareReset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_HardwareReset_Result.err">
<td><h3 id="Device_HardwareReset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetWakeLock_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetWakeLock_Result data-text="Device_SetWakeLock_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetWakeLock_Result.response">
<td><h3 id="Device_SetWakeLock_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetWakeLock_Response'>Device_SetWakeLock_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetWakeLock_Result.err">
<td><h3 id="Device_SetWakeLock_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetWakeUpEventDuration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetWakeUpEventDuration_Result data-text="Device_SetWakeUpEventDuration_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetWakeUpEventDuration_Result.response">
<td><h3 id="Device_SetWakeUpEventDuration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetWakeUpEventDuration_Response'>Device_SetWakeUpEventDuration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetWakeUpEventDuration_Result.err">
<td><h3 id="Device_SetWakeUpEventDuration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayDevice_GetDisplayInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DisplayDevice_GetDisplayInfo_Result data-text="DisplayDevice_GetDisplayInfo_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayDevice_GetDisplayInfo_Result.response">
<td><h3 id="DisplayDevice_GetDisplayInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DisplaySyncInfo'>DisplaySyncInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayDevice_GetDisplayInfo_Result.err">
<td><h3 id="DisplayDevice_GetDisplayInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayDevice_GetDisplaySelect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DisplayDevice_GetDisplaySelect_Result data-text="DisplayDevice_GetDisplaySelect_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=60)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayDevice_GetDisplaySelect_Result.response">
<td><h3 id="DisplayDevice_GetDisplaySelect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DisplayDevice_GetDisplaySelect_Response'>DisplayDevice_GetDisplaySelect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayDevice_GetDisplaySelect_Result.err">
<td><h3 id="DisplayDevice_GetDisplaySelect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayDevice_GetDisplayState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DisplayDevice_GetDisplayState_Result data-text="DisplayDevice_GetDisplayState_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayDevice_GetDisplayState_Result.response">
<td><h3 id="DisplayDevice_GetDisplayState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DisplayState'>DisplayState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayDevice_GetDisplayState_Result.err">
<td><h3 id="DisplayDevice_GetDisplayState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DisplayDevice_SetDisplaySelect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DisplayDevice_SetDisplaySelect_Result data-text="DisplayDevice_SetDisplaySelect_Result"}
*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=67)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayDevice_SetDisplaySelect_Result.response">
<td><h3 id="DisplayDevice_SetDisplaySelect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DisplayDevice_SetDisplaySelect_Response'>DisplayDevice_SetDisplaySelect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayDevice_SetDisplaySelect_Result.err">
<td><h3 id="DisplayDevice_SetDisplaySelect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### HangingDataChannel_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HangingDataChannel_Read_Result data-text="HangingDataChannel_Read_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HangingDataChannel_Read_Result.response">
<td><h3 id="HangingDataChannel_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HangingDataChannel_Read_Response'>HangingDataChannel_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HangingDataChannel_Read_Result.err">
<td><h3 id="HangingDataChannel_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HangingDataChannel_Read_Result.framework_err">
<td><h3 id="HangingDataChannel_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### HangingDataChannel_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#HangingDataChannel_Write_Result data-text="HangingDataChannel_Write_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=99)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HangingDataChannel_Write_Result.response">
<td><h3 id="HangingDataChannel_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HangingDataChannel_Write_Response'>HangingDataChannel_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HangingDataChannel_Write_Result.err">
<td><h3 id="HangingDataChannel_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HangingDataChannel_Write_Result.framework_err">
<td><h3 id="HangingDataChannel_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundHangingDataChannel_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UnboundHangingDataChannel_Bind_Result data-text="UnboundHangingDataChannel_Bind_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=73)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundHangingDataChannel_Bind_Result.response">
<td><h3 id="UnboundHangingDataChannel_Bind_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UnboundHangingDataChannel_Bind_Response'>UnboundHangingDataChannel_Bind_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundHangingDataChannel_Bind_Result.err">
<td><h3 id="UnboundHangingDataChannel_Bind_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundHangingDataChannel_Bind_Result.framework_err">
<td><h3 id="UnboundHangingDataChannel_Bind_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundHangingDataChannel_GetIdentifier_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UnboundHangingDataChannel_GetIdentifier_Result data-text="UnboundHangingDataChannel_GetIdentifier_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundHangingDataChannel_GetIdentifier_Result.response">
<td><h3 id="UnboundHangingDataChannel_GetIdentifier_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UnboundHangingDataChannel_GetIdentifier_Response'>UnboundHangingDataChannel_GetIdentifier_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundHangingDataChannel_GetIdentifier_Result.framework_err">
<td><h3 id="UnboundHangingDataChannel_GetIdentifier_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundWaitableDataChannel_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UnboundWaitableDataChannel_Bind_Result data-text="UnboundWaitableDataChannel_Bind_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=35)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundWaitableDataChannel_Bind_Result.response">
<td><h3 id="UnboundWaitableDataChannel_Bind_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UnboundWaitableDataChannel_Bind_Response'>UnboundWaitableDataChannel_Bind_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundWaitableDataChannel_Bind_Result.err">
<td><h3 id="UnboundWaitableDataChannel_Bind_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundWaitableDataChannel_Bind_Result.framework_err">
<td><h3 id="UnboundWaitableDataChannel_Bind_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UnboundWaitableDataChannel_GetIdentifier_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UnboundWaitableDataChannel_GetIdentifier_Result data-text="UnboundWaitableDataChannel_GetIdentifier_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UnboundWaitableDataChannel_GetIdentifier_Result.response">
<td><h3 id="UnboundWaitableDataChannel_GetIdentifier_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UnboundWaitableDataChannel_GetIdentifier_Response'>UnboundWaitableDataChannel_GetIdentifier_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UnboundWaitableDataChannel_GetIdentifier_Result.framework_err">
<td><h3 id="UnboundWaitableDataChannel_GetIdentifier_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WaitableDataChannel_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WaitableDataChannel_Read_Result data-text="WaitableDataChannel_Read_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WaitableDataChannel_Read_Result.response">
<td><h3 id="WaitableDataChannel_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WaitableDataChannel_Read_Response'>WaitableDataChannel_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WaitableDataChannel_Read_Result.err">
<td><h3 id="WaitableDataChannel_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WaitableDataChannel_Read_Result.framework_err">
<td><h3 id="WaitableDataChannel_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WaitableDataChannel_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WaitableDataChannel_Write_Result data-text="WaitableDataChannel_Write_Result"}
*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=63)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WaitableDataChannel_Write_Result.response">
<td><h3 id="WaitableDataChannel_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WaitableDataChannel_Write_Response'>WaitableDataChannel_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WaitableDataChannel_Write_Result.err">
<td><h3 id="WaitableDataChannel_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WaitableDataChannel_Write_Result.framework_err">
<td><h3 id="WaitableDataChannel_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_ID_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=10">MAX_ID_NAME_SIZE</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_MESSAGE_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=9">MAX_MESSAGE_SIZE</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum sized message that is supported</p>
</td>
        </tr>
        <tr id="SIGNAL_READABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=14">SIGNAL_READABLE</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on event handle if the Read() method
will return data.</p>
</td>
        </tr>
        <tr id="SIGNAL_WAKELOCK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=23">SIGNAL_WAKELOCK</a></td>
                <td>
                    <code>67108864</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be asserted when SIGNAL_READABLE is set and remains
asserted until a driver-defined timeout passes after the call to Read
This is primarily intended for integration with Starnix</p>
</td>
        </tr>
        <tr id="SIGNAL_WRITABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=18">SIGNAL_WRITABLE</a></td>
                <td>
                    <code>33554432</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on event handle if the Write() method
will accept data.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FirmwareName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=8">FirmwareName</a></td>
            <td>
                <code>string</code>[<code>64</code>]</td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### DataChannelService {#DataChannelService data-text="DataChannelService"}

*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=161)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=162">device</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/DataChannel</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="lifecycle">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=163">lifecycle</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/LifecycleObserver</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### DisplayService {#DisplayService data-text="DisplayService"}

*Defined in [fuchsia.hardware.google.nanohub/nanohubdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=71)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="mcudisplay">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohubdisplay.fidl;l=73">mcudisplay</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/DisplayDevice</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### DriverDataChannelService {#DriverDataChannelService data-text="DriverDataChannelService"}

*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=103)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="hanging">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=104">hanging</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/UnboundHangingDataChannel</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="waitable">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=105">waitable</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/UnboundWaitableDataChannel</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="lifecycle">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=106">lifecycle</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/LifecycleObserver</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.google.nanohub/nanohub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=82)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="nanohub">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/nanohub.fidl;l=83">nanohub</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### StarnixDataChannelService {#StarnixDataChannelService data-text="StarnixDataChannelService"}

*Defined in [fuchsia.hardware.google.nanohub/datachannel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=111)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="hanging">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=112">hanging</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/UnboundHangingDataChannel</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="waitable">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=113">waitable</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/UnboundWaitableDataChannel</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="lifecycle">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.google.nanohub/datachannel.fidl;l=114">lifecycle</a></td>
            <td>
                <code>fuchsia.hardware.google.nanohub/LifecycleObserver</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
