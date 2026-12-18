<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.phy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## ConnectionWatcher {#ConnectionWatcher}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=47)*


### WatchConnectStatusChanged {#ConnectionWatcher.WatchConnectStatusChanged}

<p>Hanging-get that notifies callers when USB has been connected or
disconnected. Returns immediately on the first call, or if the
connection status has changed since the last call.</p>
<p>If present, <code>setup_wake_lease</code> will be used to keep the system awake while the call is being
processed. In this case a new wake lease will be acquired and passed back through
<code>wake_lease</code>. <code>wake_lease</code> will be present iff <code>setup_wake_lease</code> was present.</p>
<p>Returns:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: A hanging-get call was already pending.</li>
<li><code>ZX_ERR_NO_RESOURCES</code>: <code>setup_wake_lease</code> was present but a new wake lease could not be
acquired.</li>
</ul>



#### Request {#ConnectionWatcher.WatchConnectStatusChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>setup_wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#ConnectionWatcher.WatchConnectStatusChanged_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionWatcher_WatchConnectStatusChanged_Result'>ConnectionWatcher_WatchConnectStatusChanged_Result</a></code>
            </td>
        </tr>
</table>

## UsbPhy {#UsbPhy}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=11)*


### ConnectStatusChanged {#UsbPhy.ConnectStatusChanged}

<p>Informs the PHY when a controller or partner connection or host bringup status changes.</p>
<ul>
<li>On peripheral-role service instances (such as <code>"dwc2-phy"</code> or <code>"dwc3-phy"</code>), reports
whether the peripheral controller is connected (<code>connected == true</code>) or disconnected /
drained (<code>connected == false</code>).</li>
<li>On host-role service instances (such as <code>"xhci"</code> or <code>"xhci-phy"</code>), <code>connected == true</code>
notifies the PHY synchronously after host controller reset (<code>USBCMD.HCRST</code> and
<code>USBSTS.CNR</code> clear while halted) so dual-role PHY drivers can restore shared host-mode
state before controller start. Because the host controller awaits this reply during
bringup, servers must complete or close the call in bounded time without waiting on host
child removal (servers whose outgoing directory runs on a power-managed dispatcher must
not await host child removal during system suspend unless the host service is served on an
always-on dispatcher or suspend is prevented while the host child is starting or active),
and closing the call during bringup must still leave controller MMIO clocked until host
child removal completes. On host teardown, <code>xhci</code> closes its <code>UsbPhy</code> client channel
rather than calling <code>ConnectStatusChanged(false)</code>.</li>
</ul>
<p>When provided by a suspend-enabled caller, <code>wake_lease</code> holds a wake lease that the callee
can use to keep the system awake while the call is being processed (omitted by host-role
<code>xhci</code> notifications).</p>
<p>Returns a domain error if the PHY could not apply the reported state; for host-role callers,
a domain error is non-fatal to host bringup and retains the <code>UsbPhy</code> client channel until
teardown (unlike peer closure).</p>



#### Request {#UsbPhy.ConnectStatusChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#UsbPhy.ConnectStatusChanged_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbPhy_ConnectStatusChanged_Result'>UsbPhy_ConnectStatusChanged_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ConnectionWatcher_WatchConnectStatusChanged_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionWatcher_WatchConnectStatusChanged_Response data-text="ConnectionWatcher_WatchConnectStatusChanged_Response"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=62)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ConnectionWatcher_WatchConnectStatusChanged_Response.connected">
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ConnectionWatcher_WatchConnectStatusChanged_Response.wake_lease">
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbPhy_ConnectStatusChanged_Response  {#UsbPhy_ConnectStatusChanged_Response data-text="UsbPhy_ConnectStatusChanged_Response"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=39)*

&lt;EMPTY&gt;


## **ENUMS**

### AmlogicPhyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AmlogicPhyType data-text="AmlogicPhyType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=100)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AmlogicPhyType.G12_A">
<td><h3 id="AmlogicPhyType.G12_A" class="add-link hide-from-toc">G12_A</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AmlogicPhyType.G12_B">
<td><h3 id="AmlogicPhyType.G12_B" class="add-link hide-from-toc">G12_B</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### Mode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Mode data-text="Mode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=77)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Mode.UNKNOWN">
<td><h3 id="Mode.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Mode.HOST">
<td><h3 id="Mode.HOST" class="add-link hide-from-toc">HOST</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Mode.PERIPHERAL">
<td><h3 id="Mode.PERIPHERAL" class="add-link hide-from-toc">PERIPHERAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Mode.OTG">
<td><h3 id="Mode.OTG" class="add-link hide-from-toc">OTG</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### ProtocolVersion [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ProtocolVersion data-text="ProtocolVersion"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=72)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ProtocolVersion.USB_2_0">
<td><h3 id="ProtocolVersion.USB_2_0" class="add-link hide-from-toc">USB_2_0</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolVersion.USB_3_0">
<td><h3 id="ProtocolVersion.USB_3_0" class="add-link hide-from-toc">USB_3_0</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=106)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.usb_phy_modes">
<td><h3 id="Metadata.usb_phy_modes" class="add-link hide-from-toc">1</h3></td>
            <td><code>usb_phy_modes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UsbPhyMode'>UsbPhyMode</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Metadata.phy_type">
<td><h3 id="Metadata.phy_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>phy_type</code></td>
            <td>
                <code><a class='link' href='#AmlogicPhyType'>AmlogicPhyType</a></code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
</table>

### UsbPhyMode  {#UsbPhyMode data-text="UsbPhyMode"}


*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=88)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbPhyMode.protocol">
<td><h3 id="UsbPhyMode.protocol" class="add-link hide-from-toc">1</h3></td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolVersion'>ProtocolVersion</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbPhyMode.dr_mode">
<td><h3 id="UsbPhyMode.dr_mode" class="add-link hide-from-toc">2</h3></td>
            <td><code>dr_mode</code></td>
            <td>
                <code><a class='link' href='#Mode'>Mode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbPhyMode.is_otg_capable">
<td><h3 id="UsbPhyMode.is_otg_capable" class="add-link hide-from-toc">3</h3></td>
            <td><code>is_otg_capable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbPhyMode.port_id">
<td><h3 id="UsbPhyMode.port_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>port_id</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Optional stable identifier for the physical or logical USB port backed by this PHY
(for example, <code>"usb-c"</code> or <code>"usb-a"</code>), reported in
<code>fuchsia.hardware.usb.policy/RoleUpdate.port_id</code>. Multiple PHYs sharing one logical port
(such as USB 2.0 and USB 3.0 lanes of the same host controller) may specify the same
<code>port_id</code>.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ConnectionWatcher_WatchConnectStatusChanged_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionWatcher_WatchConnectStatusChanged_Result data-text="ConnectionWatcher_WatchConnectStatusChanged_Result"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionWatcher_WatchConnectStatusChanged_Result.response">
<td><h3 id="ConnectionWatcher_WatchConnectStatusChanged_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConnectionWatcher_WatchConnectStatusChanged_Response'>ConnectionWatcher_WatchConnectStatusChanged_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionWatcher_WatchConnectStatusChanged_Result.err">
<td><h3 id="ConnectionWatcher_WatchConnectStatusChanged_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionWatcher_WatchConnectStatusChanged_Result.framework_err">
<td><h3 id="ConnectionWatcher_WatchConnectStatusChanged_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbPhy_ConnectStatusChanged_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbPhy_ConnectStatusChanged_Result data-text="UsbPhy_ConnectStatusChanged_Result"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=39)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbPhy_ConnectStatusChanged_Result.response">
<td><h3 id="UsbPhy_ConnectStatusChanged_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbPhy_ConnectStatusChanged_Response'>UsbPhy_ConnectStatusChanged_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbPhy_ConnectStatusChanged_Result.err">
<td><h3 id="UsbPhy_ConnectStatusChanged_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbPhy_ConnectStatusChanged_Result.framework_err">
<td><h3 id="UsbPhy_ConnectStatusChanged_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=86">MAX_PORT_ID_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum byte length of a physical or logical USB port identifier.
Matches <code>fuchsia.hardware.usb.policy.MAX_PORT_ID_LENGTH</code>.</p>
</td>
        </tr>
</table>

## **SERVICES**

### ConnectionWatcherService {#ConnectionWatcherService data-text="ConnectionWatcherService"}

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=68)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="watcher">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=69">watcher</a></td>
            <td>
                <code>fuchsia.hardware.usb.phy/ConnectionWatcher</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=42)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=43">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.phy/UsbPhy</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
