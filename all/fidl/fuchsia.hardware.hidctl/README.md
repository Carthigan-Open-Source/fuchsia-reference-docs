<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.hidctl



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.hidctl/hidctl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hidctl/hidctl.fidl;l=28)*

<p>Interface for creating a fake HID device.</p>
<p>The device is controlled through a socket that can Read/Write HID reports. When the socket
is closed the device will remove itself from the system.</p>


### MakeHidDevice {#Device.MakeHidDevice}

<p>Create a fake HID device with a given report descriptor. Returns a
socket that can Read/Write HID reports.</p>


#### Request {#Device.MakeHidDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#HidCtlConfig'>HidCtlConfig</a></code>
            </td>
        </tr><tr>
            <td><code>rpt_desc</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>


#### Response {#Device.MakeHidDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>report_socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### HidCtlConfig  {#HidCtlConfig data-text="HidCtlConfig"}
*Defined in [fuchsia.hardware.hidctl/hidctl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hidctl/hidctl.fidl;l=11)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HidCtlConfig.dev_num">
            <td><code>dev_num</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The device number. This is used in print statements to identify the device. Can be set to
any value.</p>

</td>
            <td>No default</td>
        </tr><tr id="HidCtlConfig.boot_device">
            <td><code>boot_device</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is set to true, the hid driver will force the device to use either the boot mouse or
boot keyboard report descriptor.</p>

</td>
            <td>No default</td>
        </tr><tr id="HidCtlConfig.dev_class">
            <td><code>dev_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>This sets the device class of the HID device. A list of device classes can be found in
hidbus.banjo in the HidDeviceClass enum.</p>

</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_RPT_DESC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hidctl/hidctl.fidl;l=8">MAX_RPT_DESC_LEN</a></td>
            <td>
                    <code>8196</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



