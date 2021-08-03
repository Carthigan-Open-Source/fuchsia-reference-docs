<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.device



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.device/usb-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.device/usb-device.fidl;l=18)*



### GetConfiguration {#Device.GetConfiguration}

<p>Returns the device's current configuration.</p>


#### Request {#Device.GetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### GetConfigurationDescriptor {#Device.GetConfigurationDescriptor}

<p>Returns the device's USB configuration descriptor for the given configuration.</p>


#### Request {#Device.GetConfigurationDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Device.GetConfigurationDescriptor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code>vector&lt;uint8&gt;[65536]</code>
            </td>
        </tr></table>

### GetConfigurationDescriptorSize {#Device.GetConfigurationDescriptorSize}

<p>Returns the total size of the USB configuration descriptor for the given configuration.</p>


#### Request {#Device.GetConfigurationDescriptorSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Device.GetConfigurationDescriptorSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### GetDeviceDescriptor {#Device.GetDeviceDescriptor}

<p>Returns the device's USB device descriptor.</p>


#### Request {#Device.GetDeviceDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetDeviceDescriptor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc</code></td>
            <td>
                <code>uint8[18]</code>
            </td>
        </tr></table>

### GetDeviceId {#Device.GetDeviceId}

<p>Returns an implementation specific device ID for a USB device.
For informational purposes only.</p>


#### Request {#Device.GetDeviceId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetDeviceId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetDeviceSpeed {#Device.GetDeviceSpeed}

<p>Returns the speed of the USB device as a usb_speed_t value.</p>


#### Request {#Device.GetDeviceSpeed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetDeviceSpeed_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>speed</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetHubDeviceId {#Device.GetHubDeviceId}

<p>Returns the implementation specific device ID for the hub that a USB device is connected to.
For informational purposes only.</p>


#### Request {#Device.GetHubDeviceId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetHubDeviceId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hub_device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetStringDescriptor {#Device.GetStringDescriptor}

<p>Fetches a string descriptor from the USB device.</p>
<p>desc_id          :   The ID of the string descriptor to fetch, or 0 to fetch
the language table instead.</p>
<p>lang_id          :   The language ID of the string descriptor to fetch.
If no matching language ID is present in the device's language
ID table, the first entry of the language ID table will
be substituted.
actual_lang_id   :   The actual language ID of the string fetched, or 0 for
the language ID table.</p>
<p>The worst case size for the payload of a language ID table should be 252
bytes, meaning that a 256 byte buffer should always be enough to hold any
language ID table.</p>
<p>The worst case size for a UTF-8 encoded string descriptor payload should be
378 bytes (126 UTF-16 code units with a worst case expansion factor of 3)</p>


#### Request {#Device.GetStringDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>lang_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Device.GetStringDescriptor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code>string[384]</code>
            </td>
        </tr><tr>
            <td><code>actual_lang_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### SetConfiguration {#Device.SetConfiguration}

<p>Sets the device's current configuration.</p>


#### Request {#Device.SetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Device.SetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetInterface {#Device.SetInterface}

<p>Selects an alternate setting for an interface on a USB device.</p>


#### Request {#Device.SetInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface_number</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>alt_setting</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Device.SetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="DEVICE_DESC_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.device/usb-device.fidl;l=9">DEVICE_DESC_SIZE</a></td>
            <td>
                    <code>18</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>sizeof(usb_device_descriptor_t)</p>

</td>
        </tr>
    <tr id="MAX_CONFIG_DESC_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.device/usb-device.fidl;l=12">MAX_CONFIG_DESC_SIZE</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>UINT16_MAX</p>

</td>
        </tr>
    <tr id="MAX_STRING_DESC_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.device/usb-device.fidl;l=15">MAX_STRING_DESC_SIZE</a></td>
            <td>
                    <code>384</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>See GetStringDescriptor description below</p>

</td>
        </tr>
    
</table>



