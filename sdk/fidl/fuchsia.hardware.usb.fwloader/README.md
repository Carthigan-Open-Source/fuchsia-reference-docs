<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.fwloader



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.fwloader/usb-fwloader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.fwloader/usb-fwloader.fidl;l=19)*



### LoadFirmware {#Device.LoadFirmware}

<p>Loads the firmware onto the USB test device, and renumerates as the new device.</p>


#### Request {#Device.LoadFirmware_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>firmware</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#Device.LoadFirmware_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### LoadPrebuiltFirmware {#Device.LoadPrebuiltFirmware}

<p>Loads the prebuilt firmware onto the USB test device, and renumerates as the new device.</p>


#### Request {#Device.LoadPrebuiltFirmware_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prebuilt_type</code></td>
            <td>
                <code><a class='link' href='#PrebuiltType'>PrebuiltType</a></code>
            </td>
        </tr></table>


#### Response {#Device.LoadPrebuiltFirmware_Response}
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

### PrebuiltType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PrebuiltType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.fwloader/usb-fwloader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.fwloader/usb-fwloader.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PrebuiltType.TESTER">
            <td><code>TESTER</code></td>
            <td><code>1</code></td>
            <td><p>Test firmware that can be loaded onto the USB test device for running USB tests.</p>

</td>
        </tr><tr id="PrebuiltType.FLASH">
            <td><code>FLASH</code></td>
            <td><code>2</code></td>
            <td><p>Flash programmer used for loading a new bootloader onto the USB test device I2C EEPROM.</p>

</td>
        </tr><tr id="PrebuiltType.BOOT">
            <td><code>BOOT</code></td>
            <td><code>3</code></td>
            <td><p>Bootloader for the USB test device.</p>

</td>
        </tr></table>











