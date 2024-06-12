<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.phy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UsbPhy {#UsbPhy}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=11)*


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

### UsbPhy_ConnectStatusChanged_Response  {#UsbPhy_ConnectStatusChanged_Response data-text="UsbPhy_ConnectStatusChanged_Response"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=15)*

&lt;EMPTY&gt;




## **UNIONS**

### UsbPhy_ConnectStatusChanged_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbPhy_ConnectStatusChanged_Result data-text="UsbPhy_ConnectStatusChanged_Result"}
*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=15)*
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

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.usb.phy/usb-phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=18)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.phy/usb-phy.fidl;l=19">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.phy/UsbPhy</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
