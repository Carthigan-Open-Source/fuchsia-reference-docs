[TOC]

# fuchsia.hardware.usb.modeswitch


## **PROTOCOLS**

## UsbModeSwitch {#UsbModeSwitch}
*Defined in [fuchsia.hardware.usb.modeswitch/usb-mode-switch.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.modeswitch/usb-mode-switch.banjo;l=18)*


### SetMode {#fuchsia.hardware.usb.modeswitch/UsbModeSwitch.SetMode}

<p>Sets the current USB mode.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#UsbMode'>UsbMode</a></code>
            </td>
        </tr></table>


#### Response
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

### UsbMode {#UsbMode}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.modeswitch/usb-mode-switch.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.modeswitch/usb-mode-switch.banjo;l=10)*

<p>Values for <code>SetMode</code>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsbMode.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="UsbMode.HOST">
            <td><code>HOST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="UsbMode.PERIPHERAL">
            <td><code>PERIPHERAL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="UsbMode.OTG">
            <td><code>OTG</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>











