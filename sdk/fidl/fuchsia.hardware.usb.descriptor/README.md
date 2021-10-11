<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.descriptor





## **STRUCTS**

### UsbDeviceDescriptor  {#UsbDeviceDescriptor data-text="UsbDeviceDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.fidl;l=25)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbDeviceDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bcd_usb">
            <td><code>bcd_usb</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.b_device_class">
            <td><code>b_device_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.b_device_sub_class">
            <td><code>b_device_sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.b_device_protocol">
            <td><code>b_device_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.b_max_packet_size0">
            <td><code>b_max_packet_size0</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.id_vendor">
            <td><code>id_vendor</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.id_product">
            <td><code>id_product</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bcd_device">
            <td><code>bcd_device</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.i_manufacturer">
            <td><code>i_manufacturer</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.i_product">
            <td><code>i_product</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.i_serial_number">
            <td><code>i_serial_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.b_num_configurations">
            <td><code>b_num_configurations</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsbEndpointDescriptor  {#UsbEndpointDescriptor data-text="UsbEndpointDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.fidl;l=52)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbEndpointDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.b_endpoint_address">
            <td><code>b_endpoint_address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.bm_attributes">
            <td><code>bm_attributes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.w_max_packet_size">
            <td><code>w_max_packet_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.b_interval">
            <td><code>b_interval</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsbInterfaceDescriptor  {#UsbInterfaceDescriptor data-text="UsbInterfaceDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.fidl;l=62)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbInterfaceDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_interface_number">
            <td><code>b_interface_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_alternate_setting">
            <td><code>b_alternate_setting</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_num_endpoints">
            <td><code>b_num_endpoints</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_interface_class">
            <td><code>b_interface_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_interface_sub_class">
            <td><code>b_interface_sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.b_interface_protocol">
            <td><code>b_interface_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.i_interface">
            <td><code>i_interface</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsbSetup  {#UsbSetup data-text="UsbSetup"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.fidl;l=16)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbSetup.bm_request_type">
            <td><code>bm_request_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSetup.b_request">
            <td><code>b_request</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSetup.w_value">
            <td><code>w_value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSetup.w_index">
            <td><code>w_index</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSetup.w_length">
            <td><code>w_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsbSsEpCompDescriptor  {#UsbSsEpCompDescriptor data-text="UsbSsEpCompDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.fidl;l=43)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbSsEpCompDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.b_max_burst">
            <td><code>b_max_burst</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.bm_attributes">
            <td><code>bm_attributes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.w_bytes_per_interval">
            <td><code>w_bytes_per_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### UsbSpeed [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UsbSpeed}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsbSpeed.UNDEFINED">
            <td><code>UNDEFINED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="UsbSpeed.FULL">
            <td><code>FULL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="UsbSpeed.LOW">
            <td><code>LOW</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="UsbSpeed.HIGH">
            <td><code>HIGH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="UsbSpeed.SUPER">
            <td><code>SUPER</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>











