[TOC]

# fuchsia.device.firmware.test


## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=9)*


### LoadFirmware {#fuchsia.device.firmware.test/TestDevice.LoadFirmware}

<p>Call load_firmware and make sure it worked.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmware_Result'>TestDevice_LoadFirmware_Result</a></code>
            </td>
        </tr></table>

### LoadFirmwareAsync {#fuchsia.device.firmware.test/TestDevice.LoadFirmwareAsync}

<p>Call load_firmware_async and make sure it worked.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmwareAsync_Result'>TestDevice_LoadFirmwareAsync_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_LoadFirmwareAsync_Response {#TestDevice_LoadFirmwareAsync_Response}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_LoadFirmware_Response {#TestDevice_LoadFirmware_Response}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### TestDevice_LoadFirmwareAsync_Result {#TestDevice_LoadFirmwareAsync_Result}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_LoadFirmwareAsync_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmwareAsync_Response'>TestDevice_LoadFirmwareAsync_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_LoadFirmwareAsync_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_LoadFirmware_Result {#TestDevice_LoadFirmware_Result}
*Defined in [fuchsia.device.firmware.test/firmware.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-firmware-test/firmware.test.fidl;l=11)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_LoadFirmware_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_LoadFirmware_Response'>TestDevice_LoadFirmware_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_LoadFirmware_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







