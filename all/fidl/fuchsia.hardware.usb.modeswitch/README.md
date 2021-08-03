<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.modeswitch



## **PROTOCOLS**

## UsbModeSwitch {#UsbModeSwitch}
*Defined in [fuchsia.hardware.usb.modeswitch/usb-mode-switch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.modeswitch/usb-mode-switch.fidl;l=18)*



### SetMode {#UsbModeSwitch.SetMode}

<p>Sets the current USB mode.</p>


#### Request {#UsbModeSwitch.SetMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#UsbMode'>UsbMode</a></code>
            </td>
        </tr></table>


#### Response {#UsbModeSwitch.SetMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### UsbMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UsbMode}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.modeswitch/usb-mode-switch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.modeswitch/usb-mode-switch.fidl;l=9)*

<p>Values for <code>SetMode</code>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsbMode.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="UsbMode.HOST">
            <td><code>HOST</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="UsbMode.PERIPHERAL">
            <td><code>PERIPHERAL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="UsbMode.OTG">
            <td><code>OTG</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>











