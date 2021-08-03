<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.firmware.test



## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=8)*



### LoadFirmware {#TestDevice.LoadFirmware}

<p>Call load_firmware and make sure it worked.</p>


#### Request {#TestDevice.LoadFirmware_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#TestDevice.LoadFirmware_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmware_Result'>TestDevice_LoadFirmware_Result</a></code>
            </td>
        </tr></table>

### LoadFirmwareAsync {#TestDevice.LoadFirmwareAsync}

<p>Call load_firmware_async and make sure it worked.</p>


#### Request {#TestDevice.LoadFirmwareAsync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#TestDevice.LoadFirmwareAsync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmwareAsync_Result'>TestDevice_LoadFirmwareAsync_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_LoadFirmwareAsync_Response  {#TestDevice_LoadFirmwareAsync_Response data-text="TestDevice_LoadFirmwareAsync_Response"}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=16)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_LoadFirmware_Response  {#TestDevice_LoadFirmware_Response data-text="TestDevice_LoadFirmware_Response"}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### TestDevice_LoadFirmwareAsync_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_LoadFirmwareAsync_Result data-text="TestDevice_LoadFirmwareAsync_Result"}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_LoadFirmwareAsync_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmwareAsync_Response'>TestDevice_LoadFirmwareAsync_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_LoadFirmwareAsync_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_LoadFirmware_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_LoadFirmware_Result data-text="TestDevice_LoadFirmware_Result"}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_LoadFirmware_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmware_Response'>TestDevice_LoadFirmware_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_LoadFirmware_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







