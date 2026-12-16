<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.policy

<p>Communication between USB driver components and the USB policy manager
In this context, the USB policy manager is the client and the
USB driver components - such as the dwc3 driver - are the servers.</p>
<p>Supported driver components include USB controller drivers (such as dwc3, serving <code>Controller</code>
via <code>Service</code>) and USB PHY or role-reporting drivers (serving <code>RoleWatcher</code> via <code>RoleService</code>).
Any data which does not apply to the current mode of the hardware should be left undefined.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.hardware.usb.policy/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=43)*
<p>Protocol for communicating with a low-level USB hardware controller.</p>
<p>This interface allows the USB policy component to act as a client and monitor
the hardware's state.</p>


### WatchDeviceState {#Controller.WatchDeviceState}

<p>Notify a client of an updated device state value via a hanging get.
The first time this is called, it will return right away with the
current state. Subsequent calls will hang until there is a change
to report.
Returns a table containing the updated device state.</p>



#### Request {#Controller.WatchDeviceState_Request}

&lt;EMPTY&gt;


#### Response {#Controller.WatchDeviceState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DeviceStateWatcher_WatchDeviceState_Result'>DeviceStateWatcher_WatchDeviceState_Result</a></code>
            </td>
        </tr>
</table>

## DeviceStateWatcher {#DeviceStateWatcher}
*Defined in [fuchsia.hardware.usb.policy/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=30)*
<p>An interface to watch for updates to the USB device state.</p>


### WatchDeviceState {#DeviceStateWatcher.WatchDeviceState}

<p>Notify a client of an updated device state value via a hanging get.
The first time this is called, it will return right away with the
current state. Subsequent calls will hang until there is a change
to report.
Returns a table containing the updated device state.</p>



#### Request {#DeviceStateWatcher.WatchDeviceState_Request}

&lt;EMPTY&gt;


#### Response {#DeviceStateWatcher.WatchDeviceState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DeviceStateWatcher_WatchDeviceState_Result'>DeviceStateWatcher_WatchDeviceState_Result</a></code>
            </td>
        </tr>
</table>

## RoleWatcher {#RoleWatcher}
*Defined in [fuchsia.hardware.usb.policy/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/role.fidl;l=39)*
<p>Interface for watching the active USB data role applied by a USB driver (such as a PHY).</p>
<p>Unlike <code>fuchsia.hardware.usb.connector/Connector</code>, which delivers requested connector state
with suspend wake leases to downstream drivers, this protocol is passive telemetry reporting
the role the PHY/controller stack has actually reconciled.</p>


### WatchRole {#RoleWatcher.WatchRole}

<p>Hanging get for the active USB data role.</p>
<p>The first call on a connection returns immediately with the driver's
current active role (<code>NONE</code> if disconnected, tearing down during a role
switch, or not yet reconciled). Subsequent calls hang until the active
role changes since the last returned value. Unlike
<code>fuchsia.hardware.usb.connector/Connector</code>, intermediate transitions
occurring while no <code>WatchRole</code> call is pending may be coalesced to the
latest active role.</p>
<p>Returns:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: A <code>WatchRole</code> call is already pending on this
channel; the existing pending call remains intact.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Role reporting is not supported on this
driver instance.</li>
</ul>



#### Request {#RoleWatcher.WatchRole_Request}

&lt;EMPTY&gt;


#### Response {#RoleWatcher.WatchRole_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RoleWatcher_WatchRole_Result'>RoleWatcher_WatchRole_Result</a></code>
            </td>
        </tr>
</table>



## **ENUMS**

### DeviceState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceState data-text="DeviceState"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.policy/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=9)*
<p>Device States mirrors the descriptions in Section 9.1 of the USB 2.0 spec</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceState.NOT_ATTACHED">
<td><h3 id="DeviceState.NOT_ATTACHED" class="add-link hide-from-toc">NOT_ATTACHED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="DeviceState.ATTACHED">
<td><h3 id="DeviceState.ATTACHED" class="add-link hide-from-toc">ATTACHED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DeviceState.POWERED">
<td><h3 id="DeviceState.POWERED" class="add-link hide-from-toc">POWERED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="DeviceState.DEFAULT">
<td><h3 id="DeviceState.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td><code>5</code></td>
            <td><p>3 is reserved for RECONNECTING, which is an unused legacy value for wireless USB
4 is reserved for UNAUTHENTICATED, which is an unused legacy value for wireless USB</p>
</td>
        </tr>
        <tr id="DeviceState.ADDRESS">
<td><h3 id="DeviceState.ADDRESS" class="add-link hide-from-toc">ADDRESS</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="DeviceState.CONFIGURED">
<td><h3 id="DeviceState.CONFIGURED" class="add-link hide-from-toc">CONFIGURED</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="DeviceState.SUSPENDED">
<td><h3 id="DeviceState.SUSPENDED" class="add-link hide-from-toc">SUSPENDED</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### DeviceStateUpdate  {#DeviceStateUpdate data-text="DeviceStateUpdate"}


*Defined in [fuchsia.hardware.usb.policy/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=22)*
<p>A table representing the current state of a USB device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceStateUpdate.state">
<td><h3 id="DeviceStateUpdate.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#DeviceState'>DeviceState</a></code>
            </td>
            <td><p>The current USB device state.</p>
</td>
        </tr>
        <tr id="DeviceStateUpdate.address">
<td><h3 id="DeviceStateUpdate.address" class="add-link hide-from-toc">2</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The USB device address.</p>
</td>
        </tr>
</table>

### RoleUpdate  {#RoleUpdate data-text="RoleUpdate"}


*Defined in [fuchsia.hardware.usb.policy/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/role.fidl;l=13)*
<p>A snapshot of the active USB data role applied by a USB driver (such as a PHY).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleUpdate.data_role">
<td><h3 id="RoleUpdate.data_role" class="add-link hide-from-toc">1</h3></td>
            <td><code>data_role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.connector/'>fuchsia.hardware.usb.connector</a>/<a class='link' href='../fuchsia.hardware.usb.connector/#DataRole'>DataRole</a></code>
            </td>
            <td><p>The active USB data role applied by the hardware driver.</p>
<p>Always set by the server.</p>
</td>
        </tr>
        <tr id="RoleUpdate.port_id">
<td><h3 id="RoleUpdate.port_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>port_id</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Optional stable identifier for the physical or logical USB port reported by this
watcher (for example, <code>"usb-c"</code> or <code>"usb-a"</code>).</p>
<p>Omitted by single-port drivers that do not distinguish multiple ports. When set, the
identifier should remain constant for the lifetime of the <code>RoleWatcher</code> connection.</p>
</td>
        </tr>
        <tr id="RoleUpdate.fixed_role">
<td><h3 id="RoleUpdate.fixed_role" class="add-link hide-from-toc">3</h3></td>
            <td><code>fixed_role</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether this port's data role is statically configured (for example, a fixed USB Type-A
host-only port with no physical cable-attach detection).</p>
<p>Defaults to <code>false</code> when omitted, meaning <code>data_role</code> reflects detected physical cable
attachment (such as Type-C CC pins or an OTG ID pin). When <code>true</code>, consumers must not
infer physical cable presence from <code>data_role</code> alone.</p>
</td>
        </tr>
</table>


## **UNIONS**

### DeviceStateWatcher_WatchDeviceState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DeviceStateWatcher_WatchDeviceState_Result data-text="DeviceStateWatcher_WatchDeviceState_Result"}
*Defined in [fuchsia.hardware.usb.policy/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=36)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceStateWatcher_WatchDeviceState_Result.response">
<td><h3 id="DeviceStateWatcher_WatchDeviceState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceStateUpdate'>DeviceStateUpdate</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceStateWatcher_WatchDeviceState_Result.err">
<td><h3 id="DeviceStateWatcher_WatchDeviceState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceStateWatcher_WatchDeviceState_Result.framework_err">
<td><h3 id="DeviceStateWatcher_WatchDeviceState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleWatcher_WatchRole_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RoleWatcher_WatchRole_Result data-text="RoleWatcher_WatchRole_Result"}
*Defined in [fuchsia.hardware.usb.policy/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/role.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleWatcher_WatchRole_Result.response">
<td><h3 id="RoleWatcher_WatchRole_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RoleUpdate'>RoleUpdate</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleWatcher_WatchRole_Result.err">
<td><h3 id="RoleWatcher_WatchRole_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleWatcher_WatchRole_Result.framework_err">
<td><h3 id="RoleWatcher_WatchRole_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_PORT_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/role.fidl;l=10">MAX_PORT_ID_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum byte length of a port identifier string.</p>
</td>
        </tr>
</table>

## **SERVICES**

### RoleService {#RoleService data-text="RoleService"}

*Defined in [fuchsia.hardware.usb.policy/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/role.fidl;l=64)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="watcher">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/role.fidl;l=66">watcher</a></td>
            <td>
                <code>fuchsia.hardware.usb.policy/RoleWatcher</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.usb.policy/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=48)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="controller">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.policy/controller.fidl;l=50">controller</a></td>
            <td>
                <code>fuchsia.hardware.usb.policy/Controller</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
