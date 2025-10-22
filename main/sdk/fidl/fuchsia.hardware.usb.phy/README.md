<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.phy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## ConnectionWatcher {#ConnectionWatcher}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=22)*


### WatchConnectStatusChanged {#ConnectionWatcher.WatchConnectStatusChanged}

<p>Hanging-get that notifies callers when USB has been connected or
disconnected. Returns immediately on the first call, or if the
connection status has changed since the last call.</p>
<p>Returns:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: A hanging-get call was already pending.</li>
</ul>



#### Request {#ConnectionWatcher.WatchConnectStatusChanged_Request}

&lt;EMPTY&gt;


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
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=10)*


### ConnectStatusChanged {#UsbPhy.ConnectStatusChanged}

<p>Informs the PHY when peripheral role connect status changed.</p>



#### Request {#UsbPhy.ConnectStatusChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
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

### ConnectionWatcher_WatchConnectStatusChanged_Response  {#ConnectionWatcher_WatchConnectStatusChanged_Response data-text="ConnectionWatcher_WatchConnectStatusChanged_Response"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=29)*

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
</table>

### UsbPhy_ConnectStatusChanged_Response  {#UsbPhy_ConnectStatusChanged_Response data-text="UsbPhy_ConnectStatusChanged_Response"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=14)*

&lt;EMPTY&gt;


## **ENUMS**

### AmlogicPhyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AmlogicPhyType data-text="AmlogicPhyType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=56)*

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

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=43)*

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

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=38)*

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


*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=62)*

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


*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=50)*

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
</table>


## **UNIONS**

### ConnectionWatcher_WatchConnectStatusChanged_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConnectionWatcher_WatchConnectStatusChanged_Result data-text="ConnectionWatcher_WatchConnectStatusChanged_Result"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=29)*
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
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=14)*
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




## **SERVICES**

### ConnectionWatcherService {#ConnectionWatcherService data-text="ConnectionWatcherService"}

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=34)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="watcher">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=35">watcher</a></td>
            <td>
                <code>fuchsia.hardware.usb.phy/ConnectionWatcher</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=17)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=18">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.phy/UsbPhy</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
