<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.descriptor

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### Usb2Payload  {#Usb2Payload data-text="Usb2Payload"}
*Defined in [fuchsia.hardware.usb.descriptor/hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=42)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Usb2Payload.device_removable">
            <td><code>device_removable</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;4&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Usb2Payload.port_pwr_ctrl_mask">
            <td><code>port_pwr_ctrl_mask</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;4&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Usb3Payload  {#Usb3Payload data-text="Usb3Payload"}
*Defined in [fuchsia.hardware.usb.descriptor/hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=49)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Usb3Payload.b_hub_hdr_dec_lat">
            <td><code>b_hub_hdr_dec_lat</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Usb3Payload.w_hub_delay">
            <td><code>w_hub_delay</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Usb3Payload.device_removable">
            <td><code>device_removable</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbDeviceDescriptor  {#UsbDeviceDescriptor data-text="UsbDeviceDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=35)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbDeviceDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.bcd_usb">
            <td><code>bcd_usb</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.b_device_class">
            <td><code>b_device_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.b_device_sub_class">
            <td><code>b_device_sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.b_device_protocol">
            <td><code>b_device_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.b_max_packet_size0">
            <td><code>b_max_packet_size0</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.id_vendor">
            <td><code>id_vendor</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.id_product">
            <td><code>id_product</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.bcd_device">
            <td><code>bcd_device</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.i_manufacturer">
            <td><code>i_manufacturer</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.i_product">
            <td><code>i_product</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.i_serial_number">
            <td><code>i_serial_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbDeviceDescriptor.b_num_configurations">
            <td><code>b_num_configurations</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbEndpointDescriptor  {#UsbEndpointDescriptor data-text="UsbEndpointDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=62)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbEndpointDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbEndpointDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbEndpointDescriptor.b_endpoint_address">
            <td><code>b_endpoint_address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbEndpointDescriptor.bm_attributes">
            <td><code>bm_attributes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbEndpointDescriptor.w_max_packet_size">
            <td><code>w_max_packet_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbEndpointDescriptor.b_interval">
            <td><code>b_interval</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbHubDescriptor  {#UsbHubDescriptor data-text="UsbHubDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=63)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbHubDescriptor.b_desc_length">
            <td><code>b_desc_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbHubDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbHubDescriptor.b_nbr_ports">
            <td><code>b_nbr_ports</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbHubDescriptor.w_hub_characteristics">
            <td><code>w_hub_characteristics</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbHubDescriptor.b_power_on2_pwr_good">
            <td><code>b_power_on2_pwr_good</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbHubDescriptor.b_hub_contr_current">
            <td><code>b_hub_contr_current</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbHubDescriptor.payload">
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbHubDescriptorPayload'>UsbHubDescriptorPayload</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbInterfaceDescriptor  {#UsbInterfaceDescriptor data-text="UsbInterfaceDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=72)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbInterfaceDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_interface_number">
            <td><code>b_interface_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_alternate_setting">
            <td><code>b_alternate_setting</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_num_endpoints">
            <td><code>b_num_endpoints</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_interface_class">
            <td><code>b_interface_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_interface_sub_class">
            <td><code>b_interface_sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.b_interface_protocol">
            <td><code>b_interface_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbInterfaceDescriptor.i_interface">
            <td><code>i_interface</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbPortStatus  {#UsbPortStatus data-text="UsbPortStatus"}
*Defined in [fuchsia.hardware.usb.descriptor/hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=75)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbPortStatus.w_port_status">
            <td><code>w_port_status</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbPortStatus.w_port_change">
            <td><code>w_port_change</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbSetup  {#UsbSetup data-text="UsbSetup"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=26)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbSetup.bm_request_type">
            <td><code>bm_request_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSetup.b_request">
            <td><code>b_request</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSetup.w_value">
            <td><code>w_value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSetup.w_index">
            <td><code>w_index</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSetup.w_length">
            <td><code>w_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbSsEpCompDescriptor  {#UsbSsEpCompDescriptor data-text="UsbSsEpCompDescriptor"}
*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=53)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbSsEpCompDescriptor.b_length">
            <td><code>b_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSsEpCompDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSsEpCompDescriptor.b_max_burst">
            <td><code>b_max_burst</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSsEpCompDescriptor.bm_attributes">
            <td><code>bm_attributes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSsEpCompDescriptor.w_bytes_per_interval">
            <td><code>w_bytes_per_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### AdbFastbootProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AdbFastbootProtocol data-text="AdbFastbootProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=316)*
<p>USB ADB/Fastboot protocol codes (for VendorSubclass.ADB_FASTBOOT 0x42).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AdbFastbootProtocol.ADB">
<td><h3 id="AdbFastbootProtocol.ADB" class="add-link hide-from-toc">ADB</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AdbFastbootProtocol.FASTBOOT">
<td><h3 id="AdbFastbootProtocol.FASTBOOT" class="add-link hide-from-toc">FASTBOOT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AdbFastbootProtocol.UNDEFINED">
<td><h3 id="AdbFastbootProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioAcDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioAcDescriptorSubtype data-text="AudioAcDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=16)*
<p>USB Audio Class AC interface descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioAcDescriptorSubtype.HEADER">
<td><h3 id="AudioAcDescriptorSubtype.HEADER" class="add-link hide-from-toc">HEADER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.INPUT_TERMINAL">
<td><h3 id="AudioAcDescriptorSubtype.INPUT_TERMINAL" class="add-link hide-from-toc">INPUT_TERMINAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.OUTPUT_TERMINAL">
<td><h3 id="AudioAcDescriptorSubtype.OUTPUT_TERMINAL" class="add-link hide-from-toc">OUTPUT_TERMINAL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.MIXER_UNIT">
<td><h3 id="AudioAcDescriptorSubtype.MIXER_UNIT" class="add-link hide-from-toc">MIXER_UNIT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.SELECTOR_UNIT">
<td><h3 id="AudioAcDescriptorSubtype.SELECTOR_UNIT" class="add-link hide-from-toc">SELECTOR_UNIT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.FEATURE_UNIT">
<td><h3 id="AudioAcDescriptorSubtype.FEATURE_UNIT" class="add-link hide-from-toc">FEATURE_UNIT</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.PROCESSING_UNIT">
<td><h3 id="AudioAcDescriptorSubtype.PROCESSING_UNIT" class="add-link hide-from-toc">PROCESSING_UNIT</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.EXTENSION_UNIT">
<td><h3 id="AudioAcDescriptorSubtype.EXTENSION_UNIT" class="add-link hide-from-toc">EXTENSION_UNIT</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="AudioAcDescriptorSubtype.UNDEFINED">
<td><h3 id="AudioAcDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioAsDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioAsDescriptorSubtype data-text="AudioAsDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=194)*
<p>USB Audio Streaming class-specific AS interface descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioAsDescriptorSubtype.GENERAL">
<td><h3 id="AudioAsDescriptorSubtype.GENERAL" class="add-link hide-from-toc">GENERAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioAsDescriptorSubtype.FORMAT_TYPE">
<td><h3 id="AudioAsDescriptorSubtype.FORMAT_TYPE" class="add-link hide-from-toc">FORMAT_TYPE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioAsDescriptorSubtype.FORMAT_SPECIFIC">
<td><h3 id="AudioAsDescriptorSubtype.FORMAT_SPECIFIC" class="add-link hide-from-toc">FORMAT_SPECIFIC</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioAsDescriptorSubtype.UNDEFINED">
<td><h3 id="AudioAsDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioEndpointControlSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioEndpointControlSelector data-text="AudioEndpointControlSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=124)*
<p>USB Audio Class endpoint control selectors.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioEndpointControlSelector.SAMPLING_FREQ">
<td><h3 id="AudioEndpointControlSelector.SAMPLING_FREQ" class="add-link hide-from-toc">SAMPLING_FREQ</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioEndpointControlSelector.PITCH">
<td><h3 id="AudioEndpointControlSelector.PITCH" class="add-link hide-from-toc">PITCH</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioEndpointControlSelector.UNDEFINED">
<td><h3 id="AudioEndpointControlSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioEpDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioEpDescriptorSubtype data-text="AudioEpDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=42)*
<p>USB Audio Class endpoint descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioEpDescriptorSubtype.GENERAL">
<td><h3 id="AudioEpDescriptorSubtype.GENERAL" class="add-link hide-from-toc">GENERAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioEpDescriptorSubtype.UNDEFINED">
<td><h3 id="AudioEpDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioFeatureUnitControlSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioFeatureUnitControlSelector data-text="AudioFeatureUnitControlSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=73)*
<p>USB Audio Class feature unit control selectors.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioFeatureUnitControlSelector.MUTE">
<td><h3 id="AudioFeatureUnitControlSelector.MUTE" class="add-link hide-from-toc">MUTE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.VOLUME">
<td><h3 id="AudioFeatureUnitControlSelector.VOLUME" class="add-link hide-from-toc">VOLUME</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.BASS">
<td><h3 id="AudioFeatureUnitControlSelector.BASS" class="add-link hide-from-toc">BASS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.MID">
<td><h3 id="AudioFeatureUnitControlSelector.MID" class="add-link hide-from-toc">MID</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.TREBLE">
<td><h3 id="AudioFeatureUnitControlSelector.TREBLE" class="add-link hide-from-toc">TREBLE</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.GRAPHIC_EQUALIZER">
<td><h3 id="AudioFeatureUnitControlSelector.GRAPHIC_EQUALIZER" class="add-link hide-from-toc">GRAPHIC_EQUALIZER</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.AUTOMATIC_GAIN">
<td><h3 id="AudioFeatureUnitControlSelector.AUTOMATIC_GAIN" class="add-link hide-from-toc">AUTOMATIC_GAIN</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.DELAY">
<td><h3 id="AudioFeatureUnitControlSelector.DELAY" class="add-link hide-from-toc">DELAY</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.BASS_BOOST">
<td><h3 id="AudioFeatureUnitControlSelector.BASS_BOOST" class="add-link hide-from-toc">BASS_BOOST</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.LOUDNESS">
<td><h3 id="AudioFeatureUnitControlSelector.LOUDNESS" class="add-link hide-from-toc">LOUDNESS</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="AudioFeatureUnitControlSelector.UNDEFINED">
<td><h3 id="AudioFeatureUnitControlSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioFormatTag [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioFormatTag data-text="AudioFormatTag"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=203)*
<p>USB Audio Streaming <code>wFormatTag</code> values (USB Audio Data Formats Section A.1).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioFormatTag.TYPE_I_UNDEFINED">
<td><h3 id="AudioFormatTag.TYPE_I_UNDEFINED" class="add-link hide-from-toc">TYPE_I_UNDEFINED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.PCM">
<td><h3 id="AudioFormatTag.PCM" class="add-link hide-from-toc">PCM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.PCM8">
<td><h3 id="AudioFormatTag.PCM8" class="add-link hide-from-toc">PCM8</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEEE_FLOAT">
<td><h3 id="AudioFormatTag.IEEE_FLOAT" class="add-link hide-from-toc">IEEE_FLOAT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.ALAW">
<td><h3 id="AudioFormatTag.ALAW" class="add-link hide-from-toc">ALAW</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.MULAW">
<td><h3 id="AudioFormatTag.MULAW" class="add-link hide-from-toc">MULAW</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.TYPE_II_UNDEFINED">
<td><h3 id="AudioFormatTag.TYPE_II_UNDEFINED" class="add-link hide-from-toc">TYPE_II_UNDEFINED</h3></td>
            <td><code>4096</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.MPEG">
<td><h3 id="AudioFormatTag.MPEG" class="add-link hide-from-toc">MPEG</h3></td>
            <td><code>4097</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.AC3">
<td><h3 id="AudioFormatTag.AC3" class="add-link hide-from-toc">AC3</h3></td>
            <td><code>4098</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.TYPE_III_UNDEFINED">
<td><h3 id="AudioFormatTag.TYPE_III_UNDEFINED" class="add-link hide-from-toc">TYPE_III_UNDEFINED</h3></td>
            <td><code>8192</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEC1937_AC3">
<td><h3 id="AudioFormatTag.IEC1937_AC3" class="add-link hide-from-toc">IEC1937_AC3</h3></td>
            <td><code>8193</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEC1937_MPEG1_L1">
<td><h3 id="AudioFormatTag.IEC1937_MPEG1_L1" class="add-link hide-from-toc">IEC1937_MPEG1_L1</h3></td>
            <td><code>8194</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEC1937_MPEG1_L23">
<td><h3 id="AudioFormatTag.IEC1937_MPEG1_L23" class="add-link hide-from-toc">IEC1937_MPEG1_L23</h3></td>
            <td><code>8195</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEC1937_MPEG2_EXT">
<td><h3 id="AudioFormatTag.IEC1937_MPEG2_EXT" class="add-link hide-from-toc">IEC1937_MPEG2_EXT</h3></td>
            <td><code>8196</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEC1937_MPEG2_L1_LS">
<td><h3 id="AudioFormatTag.IEC1937_MPEG2_L1_LS" class="add-link hide-from-toc">IEC1937_MPEG2_L1_LS</h3></td>
            <td><code>8197</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.IEC1937_MPEG2_L23_LS">
<td><h3 id="AudioFormatTag.IEC1937_MPEG2_L23_LS" class="add-link hide-from-toc">IEC1937_MPEG2_L23_LS</h3></td>
            <td><code>8198</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatTag.UNDEFINED">
<td><h3 id="AudioFormatTag.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>61166</code></td>
            <td></td>
        </tr>
</table>

### AudioFormatType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioFormatType data-text="AudioFormatType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=225)*
<p>USB Audio Streaming format type codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioFormatType.FORMAT_TYPE_UNDEFINED">
<td><h3 id="AudioFormatType.FORMAT_TYPE_UNDEFINED" class="add-link hide-from-toc">FORMAT_TYPE_UNDEFINED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatType.TYPE_I">
<td><h3 id="AudioFormatType.TYPE_I" class="add-link hide-from-toc">TYPE_I</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatType.TYPE_II">
<td><h3 id="AudioFormatType.TYPE_II" class="add-link hide-from-toc">TYPE_II</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatType.TYPE_III">
<td><h3 id="AudioFormatType.TYPE_III" class="add-link hide-from-toc">TYPE_III</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioFormatType.UNDEFINED">
<td><h3 id="AudioFormatType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioProcessType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioProcessType data-text="AudioProcessType"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=30)*
<p>USB Audio Class processing unit process types.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioProcessType.UP_DOWN_MIX">
<td><h3 id="AudioProcessType.UP_DOWN_MIX" class="add-link hide-from-toc">UP_DOWN_MIX</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioProcessType.DOLBY_PROLOGIC">
<td><h3 id="AudioProcessType.DOLBY_PROLOGIC" class="add-link hide-from-toc">DOLBY_PROLOGIC</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioProcessType.STEREO_EXTENDER_3D">
<td><h3 id="AudioProcessType.STEREO_EXTENDER_3D" class="add-link hide-from-toc">STEREO_EXTENDER_3D</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioProcessType.REVERBERATION">
<td><h3 id="AudioProcessType.REVERBERATION" class="add-link hide-from-toc">REVERBERATION</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AudioProcessType.CHORUS">
<td><h3 id="AudioProcessType.CHORUS" class="add-link hide-from-toc">CHORUS</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AudioProcessType.DYN_RANGE_COMP">
<td><h3 id="AudioProcessType.DYN_RANGE_COMP" class="add-link hide-from-toc">DYN_RANGE_COMP</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="AudioProcessType.UNDEFINED">
<td><h3 id="AudioProcessType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>61166</code></td>
            <td></td>
        </tr>
</table>

### AudioRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioRequest data-text="AudioRequest"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=49)*
<p>USB Audio Class setup request codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioRequest.SET_CUR">
<td><h3 id="AudioRequest.SET_CUR" class="add-link hide-from-toc">SET_CUR</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.SET_MIN">
<td><h3 id="AudioRequest.SET_MIN" class="add-link hide-from-toc">SET_MIN</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.SET_MAX">
<td><h3 id="AudioRequest.SET_MAX" class="add-link hide-from-toc">SET_MAX</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.SET_RES">
<td><h3 id="AudioRequest.SET_RES" class="add-link hide-from-toc">SET_RES</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.SET_MEM">
<td><h3 id="AudioRequest.SET_MEM" class="add-link hide-from-toc">SET_MEM</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.GET_CUR">
<td><h3 id="AudioRequest.GET_CUR" class="add-link hide-from-toc">GET_CUR</h3></td>
            <td><code>129</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.GET_MIN">
<td><h3 id="AudioRequest.GET_MIN" class="add-link hide-from-toc">GET_MIN</h3></td>
            <td><code>130</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.GET_MAX">
<td><h3 id="AudioRequest.GET_MAX" class="add-link hide-from-toc">GET_MAX</h3></td>
            <td><code>131</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.GET_RES">
<td><h3 id="AudioRequest.GET_RES" class="add-link hide-from-toc">GET_RES</h3></td>
            <td><code>132</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.GET_MEM">
<td><h3 id="AudioRequest.GET_MEM" class="add-link hide-from-toc">GET_MEM</h3></td>
            <td><code>133</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.GET_STAT">
<td><h3 id="AudioRequest.GET_STAT" class="add-link hide-from-toc">GET_STAT</h3></td>
            <td><code>255</code></td>
            <td></td>
        </tr>
        <tr id="AudioRequest.UNDEFINED">
<td><h3 id="AudioRequest.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioSubclass data-text="AudioSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=7)*
<p>USB Audio subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioSubclass.CONTROL">
<td><h3 id="AudioSubclass.CONTROL" class="add-link hide-from-toc">CONTROL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioSubclass.STREAMING">
<td><h3 id="AudioSubclass.STREAMING" class="add-link hide-from-toc">STREAMING</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioSubclass.MIDI_STREAMING">
<td><h3 id="AudioSubclass.MIDI_STREAMING" class="add-link hide-from-toc">MIDI_STREAMING</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioSubclass.UNDEFINED">
<td><h3 id="AudioSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioTerminalControlSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioTerminalControlSelector data-text="AudioTerminalControlSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=66)*
<p>USB Audio Class terminal control selectors.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioTerminalControlSelector.COPY_PROTECT_CONTROL">
<td><h3 id="AudioTerminalControlSelector.COPY_PROTECT_CONTROL" class="add-link hide-from-toc">COPY_PROTECT_CONTROL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalControlSelector.UNDEFINED">
<td><h3 id="AudioTerminalControlSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### AudioTerminalType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioTerminalType data-text="AudioTerminalType"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=132)*
<p>USB Audio Class terminal types.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioTerminalType.USB_UNDEFINED">
<td><h3 id="AudioTerminalType.USB_UNDEFINED" class="add-link hide-from-toc">USB_UNDEFINED</h3></td>
            <td><code>256</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.USB_STREAMING">
<td><h3 id="AudioTerminalType.USB_STREAMING" class="add-link hide-from-toc">USB_STREAMING</h3></td>
            <td><code>257</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.USB_VENDOR">
<td><h3 id="AudioTerminalType.USB_VENDOR" class="add-link hide-from-toc">USB_VENDOR</h3></td>
            <td><code>511</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.INPUT_UNDEFINED">
<td><h3 id="AudioTerminalType.INPUT_UNDEFINED" class="add-link hide-from-toc">INPUT_UNDEFINED</h3></td>
            <td><code>512</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.MICROPHONE">
<td><h3 id="AudioTerminalType.MICROPHONE" class="add-link hide-from-toc">MICROPHONE</h3></td>
            <td><code>513</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DESKTOP_MICROPHONE">
<td><h3 id="AudioTerminalType.DESKTOP_MICROPHONE" class="add-link hide-from-toc">DESKTOP_MICROPHONE</h3></td>
            <td><code>514</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.PERSONAL_MICROPHONE">
<td><h3 id="AudioTerminalType.PERSONAL_MICROPHONE" class="add-link hide-from-toc">PERSONAL_MICROPHONE</h3></td>
            <td><code>515</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.OMNI_DIRECTIONAL_MICROPHONE">
<td><h3 id="AudioTerminalType.OMNI_DIRECTIONAL_MICROPHONE" class="add-link hide-from-toc">OMNI_DIRECTIONAL_MICROPHONE</h3></td>
            <td><code>516</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.MICROPHONE_ARRAY">
<td><h3 id="AudioTerminalType.MICROPHONE_ARRAY" class="add-link hide-from-toc">MICROPHONE_ARRAY</h3></td>
            <td><code>517</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.PROCESSING_MICROPHONE_ARRAY">
<td><h3 id="AudioTerminalType.PROCESSING_MICROPHONE_ARRAY" class="add-link hide-from-toc">PROCESSING_MICROPHONE_ARRAY</h3></td>
            <td><code>518</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.OUTPUT_UNDEFINED">
<td><h3 id="AudioTerminalType.OUTPUT_UNDEFINED" class="add-link hide-from-toc">OUTPUT_UNDEFINED</h3></td>
            <td><code>768</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.SPEAKER">
<td><h3 id="AudioTerminalType.SPEAKER" class="add-link hide-from-toc">SPEAKER</h3></td>
            <td><code>769</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.HEADPHONES">
<td><h3 id="AudioTerminalType.HEADPHONES" class="add-link hide-from-toc">HEADPHONES</h3></td>
            <td><code>770</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.HEAD_MOUNTED_DISPLAY_AUDIO">
<td><h3 id="AudioTerminalType.HEAD_MOUNTED_DISPLAY_AUDIO" class="add-link hide-from-toc">HEAD_MOUNTED_DISPLAY_AUDIO</h3></td>
            <td><code>771</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DESKTOP_SPEAKER">
<td><h3 id="AudioTerminalType.DESKTOP_SPEAKER" class="add-link hide-from-toc">DESKTOP_SPEAKER</h3></td>
            <td><code>772</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.ROOM_SPEAKER">
<td><h3 id="AudioTerminalType.ROOM_SPEAKER" class="add-link hide-from-toc">ROOM_SPEAKER</h3></td>
            <td><code>773</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.COMMUNICATION_SPEAKER">
<td><h3 id="AudioTerminalType.COMMUNICATION_SPEAKER" class="add-link hide-from-toc">COMMUNICATION_SPEAKER</h3></td>
            <td><code>774</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.LOW_FREQ_EFFECTS_SPEAKER">
<td><h3 id="AudioTerminalType.LOW_FREQ_EFFECTS_SPEAKER" class="add-link hide-from-toc">LOW_FREQ_EFFECTS_SPEAKER</h3></td>
            <td><code>775</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.BIDIRECTIONAL_UNDEFINED">
<td><h3 id="AudioTerminalType.BIDIRECTIONAL_UNDEFINED" class="add-link hide-from-toc">BIDIRECTIONAL_UNDEFINED</h3></td>
            <td><code>1024</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.HANDSET">
<td><h3 id="AudioTerminalType.HANDSET" class="add-link hide-from-toc">HANDSET</h3></td>
            <td><code>1025</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.HEADSET">
<td><h3 id="AudioTerminalType.HEADSET" class="add-link hide-from-toc">HEADSET</h3></td>
            <td><code>1026</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.SPEAKERPHONE">
<td><h3 id="AudioTerminalType.SPEAKERPHONE" class="add-link hide-from-toc">SPEAKERPHONE</h3></td>
            <td><code>1027</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.ECHO_SUPPRESSING_SPEAKERPHONE">
<td><h3 id="AudioTerminalType.ECHO_SUPPRESSING_SPEAKERPHONE" class="add-link hide-from-toc">ECHO_SUPPRESSING_SPEAKERPHONE</h3></td>
            <td><code>1028</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.ECHO_CANCELING_SPEAKERPHONE">
<td><h3 id="AudioTerminalType.ECHO_CANCELING_SPEAKERPHONE" class="add-link hide-from-toc">ECHO_CANCELING_SPEAKERPHONE</h3></td>
            <td><code>1029</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.TELEPHONY_UNDEFINED">
<td><h3 id="AudioTerminalType.TELEPHONY_UNDEFINED" class="add-link hide-from-toc">TELEPHONY_UNDEFINED</h3></td>
            <td><code>1280</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.PHONE_LINE">
<td><h3 id="AudioTerminalType.PHONE_LINE" class="add-link hide-from-toc">PHONE_LINE</h3></td>
            <td><code>1281</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.TELEPHONE">
<td><h3 id="AudioTerminalType.TELEPHONE" class="add-link hide-from-toc">TELEPHONE</h3></td>
            <td><code>1282</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DOWN_LINE_PHONE">
<td><h3 id="AudioTerminalType.DOWN_LINE_PHONE" class="add-link hide-from-toc">DOWN_LINE_PHONE</h3></td>
            <td><code>1283</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.EXTERNAL_UNDEFINED">
<td><h3 id="AudioTerminalType.EXTERNAL_UNDEFINED" class="add-link hide-from-toc">EXTERNAL_UNDEFINED</h3></td>
            <td><code>1536</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.ANALOG_CONNECTOR">
<td><h3 id="AudioTerminalType.ANALOG_CONNECTOR" class="add-link hide-from-toc">ANALOG_CONNECTOR</h3></td>
            <td><code>1537</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DIGITAL_AUDIO_INTERFACE">
<td><h3 id="AudioTerminalType.DIGITAL_AUDIO_INTERFACE" class="add-link hide-from-toc">DIGITAL_AUDIO_INTERFACE</h3></td>
            <td><code>1538</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.LINE_CONNECTOR">
<td><h3 id="AudioTerminalType.LINE_CONNECTOR" class="add-link hide-from-toc">LINE_CONNECTOR</h3></td>
            <td><code>1539</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.LEGACY_AUDIO_CONNECTOR">
<td><h3 id="AudioTerminalType.LEGACY_AUDIO_CONNECTOR" class="add-link hide-from-toc">LEGACY_AUDIO_CONNECTOR</h3></td>
            <td><code>1540</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.SPDIF_INTERFACE">
<td><h3 id="AudioTerminalType.SPDIF_INTERFACE" class="add-link hide-from-toc">SPDIF_INTERFACE</h3></td>
            <td><code>1541</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DA_STREAM_1394">
<td><h3 id="AudioTerminalType.DA_STREAM_1394" class="add-link hide-from-toc">DA_STREAM_1394</h3></td>
            <td><code>1542</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DV_STREAM_SOUNDTRACK_1394">
<td><h3 id="AudioTerminalType.DV_STREAM_SOUNDTRACK_1394" class="add-link hide-from-toc">DV_STREAM_SOUNDTRACK_1394</h3></td>
            <td><code>1543</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.EMBEDDED_UNDEFINED">
<td><h3 id="AudioTerminalType.EMBEDDED_UNDEFINED" class="add-link hide-from-toc">EMBEDDED_UNDEFINED</h3></td>
            <td><code>1792</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.LEVEL_CALIBRATION_NOISE_SOURCE">
<td><h3 id="AudioTerminalType.LEVEL_CALIBRATION_NOISE_SOURCE" class="add-link hide-from-toc">LEVEL_CALIBRATION_NOISE_SOURCE</h3></td>
            <td><code>1793</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.EQUALIZATION_NOISE">
<td><h3 id="AudioTerminalType.EQUALIZATION_NOISE" class="add-link hide-from-toc">EQUALIZATION_NOISE</h3></td>
            <td><code>1794</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.CD_PLAYER">
<td><h3 id="AudioTerminalType.CD_PLAYER" class="add-link hide-from-toc">CD_PLAYER</h3></td>
            <td><code>1795</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DAT">
<td><h3 id="AudioTerminalType.DAT" class="add-link hide-from-toc">DAT</h3></td>
            <td><code>1796</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DCC">
<td><h3 id="AudioTerminalType.DCC" class="add-link hide-from-toc">DCC</h3></td>
            <td><code>1797</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.MINI_DISK">
<td><h3 id="AudioTerminalType.MINI_DISK" class="add-link hide-from-toc">MINI_DISK</h3></td>
            <td><code>1798</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.ANALOG_TAPE">
<td><h3 id="AudioTerminalType.ANALOG_TAPE" class="add-link hide-from-toc">ANALOG_TAPE</h3></td>
            <td><code>1799</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.PHONOGRAPH">
<td><h3 id="AudioTerminalType.PHONOGRAPH" class="add-link hide-from-toc">PHONOGRAPH</h3></td>
            <td><code>1800</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.VCR_AUDIO">
<td><h3 id="AudioTerminalType.VCR_AUDIO" class="add-link hide-from-toc">VCR_AUDIO</h3></td>
            <td><code>1801</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.VIDEO_DISK_AUDIO">
<td><h3 id="AudioTerminalType.VIDEO_DISK_AUDIO" class="add-link hide-from-toc">VIDEO_DISK_AUDIO</h3></td>
            <td><code>1802</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DVD_AUDIO">
<td><h3 id="AudioTerminalType.DVD_AUDIO" class="add-link hide-from-toc">DVD_AUDIO</h3></td>
            <td><code>1803</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.TV_TUNER_AUDIO">
<td><h3 id="AudioTerminalType.TV_TUNER_AUDIO" class="add-link hide-from-toc">TV_TUNER_AUDIO</h3></td>
            <td><code>1804</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.SATELLITE_RECEIVER_AUDIO">
<td><h3 id="AudioTerminalType.SATELLITE_RECEIVER_AUDIO" class="add-link hide-from-toc">SATELLITE_RECEIVER_AUDIO</h3></td>
            <td><code>1805</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.CABLE_TUNER_AUDIO">
<td><h3 id="AudioTerminalType.CABLE_TUNER_AUDIO" class="add-link hide-from-toc">CABLE_TUNER_AUDIO</h3></td>
            <td><code>1806</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.DSS_AUDIO">
<td><h3 id="AudioTerminalType.DSS_AUDIO" class="add-link hide-from-toc">DSS_AUDIO</h3></td>
            <td><code>1807</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.RADIO_RECEIVER">
<td><h3 id="AudioTerminalType.RADIO_RECEIVER" class="add-link hide-from-toc">RADIO_RECEIVER</h3></td>
            <td><code>1808</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.RADIO_TRANSMITTER">
<td><h3 id="AudioTerminalType.RADIO_TRANSMITTER" class="add-link hide-from-toc">RADIO_TRANSMITTER</h3></td>
            <td><code>1809</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.MULTI_TRACK_RECORDER">
<td><h3 id="AudioTerminalType.MULTI_TRACK_RECORDER" class="add-link hide-from-toc">MULTI_TRACK_RECORDER</h3></td>
            <td><code>1810</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.SYNTHESIZER">
<td><h3 id="AudioTerminalType.SYNTHESIZER" class="add-link hide-from-toc">SYNTHESIZER</h3></td>
            <td><code>1811</code></td>
            <td></td>
        </tr>
        <tr id="AudioTerminalType.UNDEFINED">
<td><h3 id="AudioTerminalType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>61166</code></td>
            <td></td>
        </tr>
</table>

### CdcDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CdcDescriptorSubtype data-text="CdcDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/cdc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=60)*
<p>CDC class-specific descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CdcDescriptorSubtype.HEADER">
<td><h3 id="CdcDescriptorSubtype.HEADER" class="add-link hide-from-toc">HEADER</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.CALL_MGMT">
<td><h3 id="CdcDescriptorSubtype.CALL_MGMT" class="add-link hide-from-toc">CALL_MGMT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.ABSTRACT_CTRL_MGMT">
<td><h3 id="CdcDescriptorSubtype.ABSTRACT_CTRL_MGMT" class="add-link hide-from-toc">ABSTRACT_CTRL_MGMT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.DIRECT_LINE_MGMT">
<td><h3 id="CdcDescriptorSubtype.DIRECT_LINE_MGMT" class="add-link hide-from-toc">DIRECT_LINE_MGMT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.TELEPHONE_RINGER">
<td><h3 id="CdcDescriptorSubtype.TELEPHONE_RINGER" class="add-link hide-from-toc">TELEPHONE_RINGER</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.TELEPHONE_CALL_REPORTING">
<td><h3 id="CdcDescriptorSubtype.TELEPHONE_CALL_REPORTING" class="add-link hide-from-toc">TELEPHONE_CALL_REPORTING</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.UNION">
<td><h3 id="CdcDescriptorSubtype.UNION" class="add-link hide-from-toc">UNION</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.COUNTRY_SELECTION">
<td><h3 id="CdcDescriptorSubtype.COUNTRY_SELECTION" class="add-link hide-from-toc">COUNTRY_SELECTION</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.TELEPHONE_OP_MODES">
<td><h3 id="CdcDescriptorSubtype.TELEPHONE_OP_MODES" class="add-link hide-from-toc">TELEPHONE_OP_MODES</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.USB_TERMINAL">
<td><h3 id="CdcDescriptorSubtype.USB_TERMINAL" class="add-link hide-from-toc">USB_TERMINAL</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.NETWORK_CHANNEL">
<td><h3 id="CdcDescriptorSubtype.NETWORK_CHANNEL" class="add-link hide-from-toc">NETWORK_CHANNEL</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.PROTOCOL_UNIT">
<td><h3 id="CdcDescriptorSubtype.PROTOCOL_UNIT" class="add-link hide-from-toc">PROTOCOL_UNIT</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.EXTENSION_UNIT">
<td><h3 id="CdcDescriptorSubtype.EXTENSION_UNIT" class="add-link hide-from-toc">EXTENSION_UNIT</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.MULTI_CHANNEL_MGMT">
<td><h3 id="CdcDescriptorSubtype.MULTI_CHANNEL_MGMT" class="add-link hide-from-toc">MULTI_CHANNEL_MGMT</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.CAPI_CTRL_MGMT">
<td><h3 id="CdcDescriptorSubtype.CAPI_CTRL_MGMT" class="add-link hide-from-toc">CAPI_CTRL_MGMT</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.ETHERNET">
<td><h3 id="CdcDescriptorSubtype.ETHERNET" class="add-link hide-from-toc">ETHERNET</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.ATM_NETWORKING">
<td><h3 id="CdcDescriptorSubtype.ATM_NETWORKING" class="add-link hide-from-toc">ATM_NETWORKING</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.WIRELESS_HANDSET_CTRL">
<td><h3 id="CdcDescriptorSubtype.WIRELESS_HANDSET_CTRL" class="add-link hide-from-toc">WIRELESS_HANDSET_CTRL</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.MOBILE_DIRECT_LINE">
<td><h3 id="CdcDescriptorSubtype.MOBILE_DIRECT_LINE" class="add-link hide-from-toc">MOBILE_DIRECT_LINE</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.MDLM_DETAIL">
<td><h3 id="CdcDescriptorSubtype.MDLM_DETAIL" class="add-link hide-from-toc">MDLM_DETAIL</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.DEVICE_MGMT">
<td><h3 id="CdcDescriptorSubtype.DEVICE_MGMT" class="add-link hide-from-toc">DEVICE_MGMT</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.OBEX">
<td><h3 id="CdcDescriptorSubtype.OBEX" class="add-link hide-from-toc">OBEX</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.COMMAND_SET">
<td><h3 id="CdcDescriptorSubtype.COMMAND_SET" class="add-link hide-from-toc">COMMAND_SET</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.COMMAND_SET_DETAIL">
<td><h3 id="CdcDescriptorSubtype.COMMAND_SET_DETAIL" class="add-link hide-from-toc">COMMAND_SET_DETAIL</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.TELEPHONE_CTRL">
<td><h3 id="CdcDescriptorSubtype.TELEPHONE_CTRL" class="add-link hide-from-toc">TELEPHONE_CTRL</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.OBEX_SERVICE_ID">
<td><h3 id="CdcDescriptorSubtype.OBEX_SERVICE_ID" class="add-link hide-from-toc">OBEX_SERVICE_ID</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.NCM">
<td><h3 id="CdcDescriptorSubtype.NCM" class="add-link hide-from-toc">NCM</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="CdcDescriptorSubtype.UNDEFINED">
<td><h3 id="CdcDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### CdcNotification [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CdcNotification data-text="CdcNotification"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/cdc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=24)*
<p>USB Communications Device Class notification codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CdcNotification.NETWORK_CONNECTION">
<td><h3 id="CdcNotification.NETWORK_CONNECTION" class="add-link hide-from-toc">NETWORK_CONNECTION</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CdcNotification.RESPONSE_AVAILABLE">
<td><h3 id="CdcNotification.RESPONSE_AVAILABLE" class="add-link hide-from-toc">RESPONSE_AVAILABLE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CdcNotification.SERIAL_STATE">
<td><h3 id="CdcNotification.SERIAL_STATE" class="add-link hide-from-toc">SERIAL_STATE</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="CdcNotification.CONNECTION_SPEED_CHANGE">
<td><h3 id="CdcNotification.CONNECTION_SPEED_CHANGE" class="add-link hide-from-toc">CONNECTION_SPEED_CHANGE</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="CdcNotification.UNDEFINED">
<td><h3 id="CdcNotification.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### CdcRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CdcRequest data-text="CdcRequest"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/cdc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=7)*
<p>USB Communications Device Class setup request codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CdcRequest.SEND_ENCAPSULATED_COMMAND">
<td><h3 id="CdcRequest.SEND_ENCAPSULATED_COMMAND" class="add-link hide-from-toc">SEND_ENCAPSULATED_COMMAND</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.GET_ENCAPSULATED_RESPONSE">
<td><h3 id="CdcRequest.GET_ENCAPSULATED_RESPONSE" class="add-link hide-from-toc">GET_ENCAPSULATED_RESPONSE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.SET_LINE_CODING">
<td><h3 id="CdcRequest.SET_LINE_CODING" class="add-link hide-from-toc">SET_LINE_CODING</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.GET_LINE_CODING">
<td><h3 id="CdcRequest.GET_LINE_CODING" class="add-link hide-from-toc">GET_LINE_CODING</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.SET_CONTROL_LINE_STATE">
<td><h3 id="CdcRequest.SET_CONTROL_LINE_STATE" class="add-link hide-from-toc">SET_CONTROL_LINE_STATE</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.SEND_BREAK">
<td><h3 id="CdcRequest.SEND_BREAK" class="add-link hide-from-toc">SEND_BREAK</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.SET_ETHERNET_MULTICAST_FILTERS">
<td><h3 id="CdcRequest.SET_ETHERNET_MULTICAST_FILTERS" class="add-link hide-from-toc">SET_ETHERNET_MULTICAST_FILTERS</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.SET_ETHERNET_PM_PATTERN_FILTER">
<td><h3 id="CdcRequest.SET_ETHERNET_PM_PATTERN_FILTER" class="add-link hide-from-toc">SET_ETHERNET_PM_PATTERN_FILTER</h3></td>
            <td><code>65</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.GET_ETHERNET_PM_PATTERN_FILTER">
<td><h3 id="CdcRequest.GET_ETHERNET_PM_PATTERN_FILTER" class="add-link hide-from-toc">GET_ETHERNET_PM_PATTERN_FILTER</h3></td>
            <td><code>66</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.SET_ETHERNET_PACKET_FILTER">
<td><h3 id="CdcRequest.SET_ETHERNET_PACKET_FILTER" class="add-link hide-from-toc">SET_ETHERNET_PACKET_FILTER</h3></td>
            <td><code>67</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.GET_ETHERNET_STATISTIC">
<td><h3 id="CdcRequest.GET_ETHERNET_STATISTIC" class="add-link hide-from-toc">GET_ETHERNET_STATISTIC</h3></td>
            <td><code>68</code></td>
            <td></td>
        </tr>
        <tr id="CdcRequest.UNDEFINED">
<td><h3 id="CdcRequest.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### CdcSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CdcSubclass data-text="CdcSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/cdc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=41)*
<p>CDC subclasses for the Communications Interface Class.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CdcSubclass.DIRECT_LINE">
<td><h3 id="CdcSubclass.DIRECT_LINE" class="add-link hide-from-toc">DIRECT_LINE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.ABSTRACT">
<td><h3 id="CdcSubclass.ABSTRACT" class="add-link hide-from-toc">ABSTRACT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.TELEPHONE">
<td><h3 id="CdcSubclass.TELEPHONE" class="add-link hide-from-toc">TELEPHONE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.MULTI_CHANNEL">
<td><h3 id="CdcSubclass.MULTI_CHANNEL" class="add-link hide-from-toc">MULTI_CHANNEL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.CAPI">
<td><h3 id="CdcSubclass.CAPI" class="add-link hide-from-toc">CAPI</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.ETHERNET">
<td><h3 id="CdcSubclass.ETHERNET" class="add-link hide-from-toc">ETHERNET</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.ATM">
<td><h3 id="CdcSubclass.ATM" class="add-link hide-from-toc">ATM</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.WIRELESS_HANDSET">
<td><h3 id="CdcSubclass.WIRELESS_HANDSET" class="add-link hide-from-toc">WIRELESS_HANDSET</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.DEVICE_MGMT">
<td><h3 id="CdcSubclass.DEVICE_MGMT" class="add-link hide-from-toc">DEVICE_MGMT</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.MOBILE_DIRECT">
<td><h3 id="CdcSubclass.MOBILE_DIRECT" class="add-link hide-from-toc">MOBILE_DIRECT</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.OBEX">
<td><h3 id="CdcSubclass.OBEX" class="add-link hide-from-toc">OBEX</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.ETHERNET_EMU">
<td><h3 id="CdcSubclass.ETHERNET_EMU" class="add-link hide-from-toc">ETHERNET_EMU</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.NETWORK_CTRL">
<td><h3 id="CdcSubclass.NETWORK_CTRL" class="add-link hide-from-toc">NETWORK_CTRL</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="CdcSubclass.UNDEFINED">
<td><h3 id="CdcSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### DescriptorType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DescriptorType data-text="DescriptorType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=231)*
<p>Standard USB descriptor types as defined in USB 2.0 specification Table 9-5.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DescriptorType.DEVICE">
<td><h3 id="DescriptorType.DEVICE" class="add-link hide-from-toc">DEVICE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.CONFIGURATION">
<td><h3 id="DescriptorType.CONFIGURATION" class="add-link hide-from-toc">CONFIGURATION</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.STRING">
<td><h3 id="DescriptorType.STRING" class="add-link hide-from-toc">STRING</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.INTERFACE">
<td><h3 id="DescriptorType.INTERFACE" class="add-link hide-from-toc">INTERFACE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.ENDPOINT">
<td><h3 id="DescriptorType.ENDPOINT" class="add-link hide-from-toc">ENDPOINT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.DEVICE_QUALIFIER">
<td><h3 id="DescriptorType.DEVICE_QUALIFIER" class="add-link hide-from-toc">DEVICE_QUALIFIER</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.OTHER_SPEED_CONFIGURATION">
<td><h3 id="DescriptorType.OTHER_SPEED_CONFIGURATION" class="add-link hide-from-toc">OTHER_SPEED_CONFIGURATION</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.INTERFACE_POWER">
<td><h3 id="DescriptorType.INTERFACE_POWER" class="add-link hide-from-toc">INTERFACE_POWER</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.OTG">
<td><h3 id="DescriptorType.OTG" class="add-link hide-from-toc">OTG</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.DEBUG">
<td><h3 id="DescriptorType.DEBUG" class="add-link hide-from-toc">DEBUG</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.INTERFACE_ASSOCIATION">
<td><h3 id="DescriptorType.INTERFACE_ASSOCIATION" class="add-link hide-from-toc">INTERFACE_ASSOCIATION</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.BOS">
<td><h3 id="DescriptorType.BOS" class="add-link hide-from-toc">BOS</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.DEVICE_CAPABILITY">
<td><h3 id="DescriptorType.DEVICE_CAPABILITY" class="add-link hide-from-toc">DEVICE_CAPABILITY</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.HID">
<td><h3 id="DescriptorType.HID" class="add-link hide-from-toc">HID</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.HID_REPORT">
<td><h3 id="DescriptorType.HID_REPORT" class="add-link hide-from-toc">HID_REPORT</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.HID_PHYSICAL">
<td><h3 id="DescriptorType.HID_PHYSICAL" class="add-link hide-from-toc">HID_PHYSICAL</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.CS_INTERFACE">
<td><h3 id="DescriptorType.CS_INTERFACE" class="add-link hide-from-toc">CS_INTERFACE</h3></td>
            <td><code>36</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.CS_ENDPOINT">
<td><h3 id="DescriptorType.CS_ENDPOINT" class="add-link hide-from-toc">CS_ENDPOINT</h3></td>
            <td><code>37</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.HUB">
<td><h3 id="DescriptorType.HUB" class="add-link hide-from-toc">HUB</h3></td>
            <td><code>41</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.HUB_SUPER_SPEED">
<td><h3 id="DescriptorType.HUB_SUPER_SPEED" class="add-link hide-from-toc">HUB_SUPER_SPEED</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.SS_EP_COMPANION">
<td><h3 id="DescriptorType.SS_EP_COMPANION" class="add-link hide-from-toc">SS_EP_COMPANION</h3></td>
            <td><code>48</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.SS_ISOCH_EP_COMPANION">
<td><h3 id="DescriptorType.SS_ISOCH_EP_COMPANION" class="add-link hide-from-toc">SS_ISOCH_EP_COMPANION</h3></td>
            <td><code>49</code></td>
            <td></td>
        </tr>
        <tr id="DescriptorType.UNDEFINED">
<td><h3 id="DescriptorType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### EndpointDirection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EndpointDirection data-text="EndpointDirection"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=102)*
<p>Endpoint transfer direction (IN from device to host, or OUT from host to device)
encoded in bit 7 of the endpoint address (<code>bEndpointAddress</code>), as defined in
USB 2.0 specification section 9.6.6.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EndpointDirection.OUT">
<td><h3 id="EndpointDirection.OUT" class="add-link hide-from-toc">OUT</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="EndpointDirection.IN">
<td><h3 id="EndpointDirection.IN" class="add-link hide-from-toc">IN</h3></td>
            <td><code>128</code></td>
            <td></td>
        </tr>
</table>

### EndpointType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EndpointType data-text="EndpointType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=111)*
<p>Endpoint transfer type as defined in USB 2.0 specification section 9.6.6.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EndpointType.CONTROL">
<td><h3 id="EndpointType.CONTROL" class="add-link hide-from-toc">CONTROL</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="EndpointType.ISOCHRONOUS">
<td><h3 id="EndpointType.ISOCHRONOUS" class="add-link hide-from-toc">ISOCHRONOUS</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="EndpointType.BULK">
<td><h3 id="EndpointType.BULK" class="add-link hide-from-toc">BULK</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="EndpointType.INTERRUPT">
<td><h3 id="EndpointType.INTERRUPT" class="add-link hide-from-toc">INTERRUPT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### FeatureSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FeatureSelector data-text="FeatureSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=259)*
<p>USB feature selectors.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FeatureSelector.ENDPOINT_HALT">
<td><h3 id="FeatureSelector.ENDPOINT_HALT" class="add-link hide-from-toc">ENDPOINT_HALT</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="FeatureSelector.DEVICE_REMOTE_WAKEUP">
<td><h3 id="FeatureSelector.DEVICE_REMOTE_WAKEUP" class="add-link hide-from-toc">DEVICE_REMOTE_WAKEUP</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="FeatureSelector.DEVICE_TEST_MODE">
<td><h3 id="FeatureSelector.DEVICE_TEST_MODE" class="add-link hide-from-toc">DEVICE_TEST_MODE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="FeatureSelector.UNDEFINED">
<td><h3 id="FeatureSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### HidProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HidProtocol data-text="HidProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/hid.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hid.fidl;l=26)*
<p>USB HID protocol codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HidProtocol.KBD">
<td><h3 id="HidProtocol.KBD" class="add-link hide-from-toc">KBD</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HidProtocol.MOUSE">
<td><h3 id="HidProtocol.MOUSE" class="add-link hide-from-toc">MOUSE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="HidProtocol.UNDEFINED">
<td><h3 id="HidProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### HidRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HidRequest data-text="HidRequest"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/hid.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hid.fidl;l=7)*
<p>USB Human Interface Device Class setup request codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HidRequest.GET_REPORT">
<td><h3 id="HidRequest.GET_REPORT" class="add-link hide-from-toc">GET_REPORT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HidRequest.GET_IDLE">
<td><h3 id="HidRequest.GET_IDLE" class="add-link hide-from-toc">GET_IDLE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="HidRequest.GET_PROTOCOL">
<td><h3 id="HidRequest.GET_PROTOCOL" class="add-link hide-from-toc">GET_PROTOCOL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="HidRequest.SET_REPORT">
<td><h3 id="HidRequest.SET_REPORT" class="add-link hide-from-toc">SET_REPORT</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="HidRequest.SET_IDLE">
<td><h3 id="HidRequest.SET_IDLE" class="add-link hide-from-toc">SET_IDLE</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="HidRequest.SET_PROTOCOL">
<td><h3 id="HidRequest.SET_PROTOCOL" class="add-link hide-from-toc">SET_PROTOCOL</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="HidRequest.UNDEFINED">
<td><h3 id="HidRequest.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### HidSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HidSubclass data-text="HidSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/hid.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hid.fidl;l=19)*
<p>USB HID subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HidSubclass.BOOT">
<td><h3 id="HidSubclass.BOOT" class="add-link hide-from-toc">BOOT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HidSubclass.UNDEFINED">
<td><h3 id="HidSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MidiEndpointControlSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MidiEndpointControlSelector data-text="MidiEndpointControlSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=260)*
<p>USB MIDI endpoint control selectors.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MidiEndpointControlSelector.ASSOCIATION_CONTROL">
<td><h3 id="MidiEndpointControlSelector.ASSOCIATION_CONTROL" class="add-link hide-from-toc">ASSOCIATION_CONTROL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MidiEndpointControlSelector.UNDEFINED">
<td><h3 id="MidiEndpointControlSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MidiEpDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MidiEpDescriptorSubtype data-text="MidiEpDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=245)*
<p>USB MIDI Streaming class-specific MS endpoint descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MidiEpDescriptorSubtype.GENERAL">
<td><h3 id="MidiEpDescriptorSubtype.GENERAL" class="add-link hide-from-toc">GENERAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MidiEpDescriptorSubtype.UNDEFINED">
<td><h3 id="MidiEpDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MidiJackType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MidiJackType data-text="MidiJackType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=252)*
<p>USB MIDI IN and OUT jack types.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MidiJackType.EMBEDDED">
<td><h3 id="MidiJackType.EMBEDDED" class="add-link hide-from-toc">EMBEDDED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MidiJackType.INTERNAL">
<td><h3 id="MidiJackType.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="MidiJackType.UNDEFINED">
<td><h3 id="MidiJackType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MidiMsDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MidiMsDescriptorSubtype data-text="MidiMsDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=235)*
<p>USB MIDI Streaming class-specific MS interface descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MidiMsDescriptorSubtype.HEADER">
<td><h3 id="MidiMsDescriptorSubtype.HEADER" class="add-link hide-from-toc">HEADER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MidiMsDescriptorSubtype.IN_JACK">
<td><h3 id="MidiMsDescriptorSubtype.IN_JACK" class="add-link hide-from-toc">IN_JACK</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="MidiMsDescriptorSubtype.OUT_JACK">
<td><h3 id="MidiMsDescriptorSubtype.OUT_JACK" class="add-link hide-from-toc">OUT_JACK</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="MidiMsDescriptorSubtype.ELEMENT">
<td><h3 id="MidiMsDescriptorSubtype.ELEMENT" class="add-link hide-from-toc">ELEMENT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="MidiMsDescriptorSubtype.UNDEFINED">
<td><h3 id="MidiMsDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MiscProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MiscProtocol data-text="MiscProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=286)*
<p>USB Misc protocol codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MiscProtocol.RNDIS_ETHERNET">
<td><h3 id="MiscProtocol.RNDIS_ETHERNET" class="add-link hide-from-toc">RNDIS_ETHERNET</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MiscProtocol.UNDEFINED">
<td><h3 id="MiscProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MiscSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MiscSubclass data-text="MiscSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=279)*
<p>USB Misc subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MiscSubclass.RNDIS">
<td><h3 id="MiscSubclass.RNDIS" class="add-link hide-from-toc">RNDIS</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="MiscSubclass.UNDEFINED">
<td><h3 id="MiscSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MscProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MscProtocol data-text="MscProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/msc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/msc.fidl;l=22)*
<p>USB MSC protocol codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MscProtocol.BULK_ONLY">
<td><h3 id="MscProtocol.BULK_ONLY" class="add-link hide-from-toc">BULK_ONLY</h3></td>
            <td><code>80</code></td>
            <td></td>
        </tr>
        <tr id="MscProtocol.UNDEFINED">
<td><h3 id="MscProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MscRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MscRequest data-text="MscRequest"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/msc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/msc.fidl;l=7)*
<p>USB Mass Storage Class setup request codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MscRequest.GET_MAX_LUN">
<td><h3 id="MscRequest.GET_MAX_LUN" class="add-link hide-from-toc">GET_MAX_LUN</h3></td>
            <td><code>254</code></td>
            <td></td>
        </tr>
        <tr id="MscRequest.RESET">
<td><h3 id="MscRequest.RESET" class="add-link hide-from-toc">RESET</h3></td>
            <td><code>255</code></td>
            <td></td>
        </tr>
        <tr id="MscRequest.UNDEFINED">
<td><h3 id="MscRequest.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### MscSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MscSubclass data-text="MscSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/msc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/msc.fidl;l=15)*
<p>USB MSC subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MscSubclass.SCSI">
<td><h3 id="MscSubclass.SCSI" class="add-link hide-from-toc">SCSI</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="MscSubclass.UNDEFINED">
<td><h3 id="MscSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### RequestRecipient [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RequestRecipient data-text="RequestRecipient"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=157)*
<p>Setup request recipient (bits [4:0] of <code>bmRequestType</code>), as defined in USB 2.0 specification Table 9-2.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RequestRecipient.DEVICE">
<td><h3 id="RequestRecipient.DEVICE" class="add-link hide-from-toc">DEVICE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="RequestRecipient.INTERFACE">
<td><h3 id="RequestRecipient.INTERFACE" class="add-link hide-from-toc">INTERFACE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="RequestRecipient.ENDPOINT">
<td><h3 id="RequestRecipient.ENDPOINT" class="add-link hide-from-toc">ENDPOINT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="RequestRecipient.OTHER">
<td><h3 id="RequestRecipient.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="RequestRecipient.UNDEFINED">
<td><h3 id="RequestRecipient.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### RequestType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RequestType data-text="RequestType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=145)*
<p>Setup request type (bits [6:5] of <code>bmRequestType</code>), as defined in USB 2.0 specification Table 9-2.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RequestType.STANDARD">
<td><h3 id="RequestType.STANDARD" class="add-link hide-from-toc">STANDARD</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="RequestType.CLASS">
<td><h3 id="RequestType.CLASS" class="add-link hide-from-toc">CLASS</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="RequestType.VENDOR">
<td><h3 id="RequestType.VENDOR" class="add-link hide-from-toc">VENDOR</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="RequestType.UNDEFINED">
<td><h3 id="RequestType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### StandardRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StandardRequest data-text="StandardRequest"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=179)*
<p>Standard setup request codes as defined in USB 2.0 specification Table 9-4.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StandardRequest.GET_STATUS">
<td><h3 id="StandardRequest.GET_STATUS" class="add-link hide-from-toc">GET_STATUS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.CLEAR_FEATURE">
<td><h3 id="StandardRequest.CLEAR_FEATURE" class="add-link hide-from-toc">CLEAR_FEATURE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.SET_FEATURE">
<td><h3 id="StandardRequest.SET_FEATURE" class="add-link hide-from-toc">SET_FEATURE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.SET_ADDRESS">
<td><h3 id="StandardRequest.SET_ADDRESS" class="add-link hide-from-toc">SET_ADDRESS</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.GET_DESCRIPTOR">
<td><h3 id="StandardRequest.GET_DESCRIPTOR" class="add-link hide-from-toc">GET_DESCRIPTOR</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.SET_DESCRIPTOR">
<td><h3 id="StandardRequest.SET_DESCRIPTOR" class="add-link hide-from-toc">SET_DESCRIPTOR</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.GET_CONFIGURATION">
<td><h3 id="StandardRequest.GET_CONFIGURATION" class="add-link hide-from-toc">GET_CONFIGURATION</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.SET_CONFIGURATION">
<td><h3 id="StandardRequest.SET_CONFIGURATION" class="add-link hide-from-toc">SET_CONFIGURATION</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.GET_INTERFACE">
<td><h3 id="StandardRequest.GET_INTERFACE" class="add-link hide-from-toc">GET_INTERFACE</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.SET_INTERFACE">
<td><h3 id="StandardRequest.SET_INTERFACE" class="add-link hide-from-toc">SET_INTERFACE</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.SYNCH_FRAME">
<td><h3 id="StandardRequest.SYNCH_FRAME" class="add-link hide-from-toc">SYNCH_FRAME</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="StandardRequest.UNDEFINED">
<td><h3 id="StandardRequest.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### SynchronizationType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SynchronizationType data-text="SynchronizationType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=122)*
<p>Endpoint synchronization type (bits [3:2] of <code>bmAttributes</code>), as defined in USB 2.0 specification section 9.6.6.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SynchronizationType.NO_SYNCHRONIZATION">
<td><h3 id="SynchronizationType.NO_SYNCHRONIZATION" class="add-link hide-from-toc">NO_SYNCHRONIZATION</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SynchronizationType.ASYNCHRONOUS">
<td><h3 id="SynchronizationType.ASYNCHRONOUS" class="add-link hide-from-toc">ASYNCHRONOUS</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SynchronizationType.ADAPTIVE">
<td><h3 id="SynchronizationType.ADAPTIVE" class="add-link hide-from-toc">ADAPTIVE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SynchronizationType.SYNCHRONOUS">
<td><h3 id="SynchronizationType.SYNCHRONOUS" class="add-link hide-from-toc">SYNCHRONOUS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### TestModeSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TestModeSelector data-text="TestModeSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=268)*
<p>Standard USB 2.0 test mode selectors as defined in USB 2.0 specification Table 9-7.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TestModeSelector.TEST_J">
<td><h3 id="TestModeSelector.TEST_J" class="add-link hide-from-toc">TEST_J</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="TestModeSelector.TEST_K">
<td><h3 id="TestModeSelector.TEST_K" class="add-link hide-from-toc">TEST_K</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="TestModeSelector.TEST_SE0_NAK">
<td><h3 id="TestModeSelector.TEST_SE0_NAK" class="add-link hide-from-toc">TEST_SE0_NAK</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="TestModeSelector.TEST_PACKET">
<td><h3 id="TestModeSelector.TEST_PACKET" class="add-link hide-from-toc">TEST_PACKET</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="TestModeSelector.TEST_FORCE_ENABLE">
<td><h3 id="TestModeSelector.TEST_FORCE_ENABLE" class="add-link hide-from-toc">TEST_FORCE_ENABLE</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="TestModeSelector.UNDEFINED">
<td><h3 id="TestModeSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### TestVendorProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TestVendorProtocol data-text="TestVendorProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=331)*
<p>USB Test/Vendor protocol codes (for VendorSubclass.VENDOR 0xff).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TestVendorProtocol.TEST_FTDI">
<td><h3 id="TestVendorProtocol.TEST_FTDI" class="add-link hide-from-toc">TEST_FTDI</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="TestVendorProtocol.TEST_HID_ONE_ENDPOINT">
<td><h3 id="TestVendorProtocol.TEST_HID_ONE_ENDPOINT" class="add-link hide-from-toc">TEST_HID_ONE_ENDPOINT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="TestVendorProtocol.TEST_HID_TWO_ENDPOINT">
<td><h3 id="TestVendorProtocol.TEST_HID_TWO_ENDPOINT" class="add-link hide-from-toc">TEST_HID_TWO_ENDPOINT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="TestVendorProtocol.UNDEFINED">
<td><h3 id="TestVendorProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### UsageType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UsageType data-text="UsageType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=133)*
<p>Endpoint usage type (bits [5:4] of <code>bmAttributes</code>), as defined in USB 2.0 specification section 9.6.6.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UsageType.DATA">
<td><h3 id="UsageType.DATA" class="add-link hide-from-toc">DATA</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="UsageType.FEEDBACK">
<td><h3 id="UsageType.FEEDBACK" class="add-link hide-from-toc">FEEDBACK</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="UsageType.IMPLICIT_FEEDBACK">
<td><h3 id="UsageType.IMPLICIT_FEEDBACK" class="add-link hide-from-toc">IMPLICIT_FEEDBACK</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="UsageType.UNDEFINED">
<td><h3 id="UsageType.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### UsbClass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UsbClass data-text="UsbClass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=199)*
<p>Standard USB class codes as defined in USB 2.0 specification Table 9-8 and Table 9-12 (and the USB-IF Defined Class Codes registry).
Architectural Note: Driver maintainers should explicitly handle <code>.is_unknown()</code> fallback
paths in match/switch statements for extensible class codes and vendor protocols, preserving
wire compatibility with novel USB hardware and future specification additions.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UsbClass.PER_INTERFACE">
<td><h3 id="UsbClass.PER_INTERFACE" class="add-link hide-from-toc">PER_INTERFACE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.AUDIO">
<td><h3 id="UsbClass.AUDIO" class="add-link hide-from-toc">AUDIO</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.COMM">
<td><h3 id="UsbClass.COMM" class="add-link hide-from-toc">COMM</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.HID">
<td><h3 id="UsbClass.HID" class="add-link hide-from-toc">HID</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.PHYSICAL">
<td><h3 id="UsbClass.PHYSICAL" class="add-link hide-from-toc">PHYSICAL</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.IMAGING">
<td><h3 id="UsbClass.IMAGING" class="add-link hide-from-toc">IMAGING</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.PRINTER">
<td><h3 id="UsbClass.PRINTER" class="add-link hide-from-toc">PRINTER</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.MSC">
<td><h3 id="UsbClass.MSC" class="add-link hide-from-toc">MSC</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.HUB">
<td><h3 id="UsbClass.HUB" class="add-link hide-from-toc">HUB</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.CDC">
<td><h3 id="UsbClass.CDC" class="add-link hide-from-toc">CDC</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.CCID">
<td><h3 id="UsbClass.CCID" class="add-link hide-from-toc">CCID</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.SECURITY">
<td><h3 id="UsbClass.SECURITY" class="add-link hide-from-toc">SECURITY</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.VIDEO">
<td><h3 id="UsbClass.VIDEO" class="add-link hide-from-toc">VIDEO</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.HEALTHCARE">
<td><h3 id="UsbClass.HEALTHCARE" class="add-link hide-from-toc">HEALTHCARE</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.AUDIO_VIDEO">
<td><h3 id="UsbClass.AUDIO_VIDEO" class="add-link hide-from-toc">AUDIO_VIDEO</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.BILLBOARD">
<td><h3 id="UsbClass.BILLBOARD" class="add-link hide-from-toc">BILLBOARD</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.TYPE_C_BRIDGE">
<td><h3 id="UsbClass.TYPE_C_BRIDGE" class="add-link hide-from-toc">TYPE_C_BRIDGE</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.DIAGNOSTIC">
<td><h3 id="UsbClass.DIAGNOSTIC" class="add-link hide-from-toc">DIAGNOSTIC</h3></td>
            <td><code>220</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.WIRELESS">
<td><h3 id="UsbClass.WIRELESS" class="add-link hide-from-toc">WIRELESS</h3></td>
            <td><code>224</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.MISC">
<td><h3 id="UsbClass.MISC" class="add-link hide-from-toc">MISC</h3></td>
            <td><code>239</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.APPLICATION_SPECIFIC">
<td><h3 id="UsbClass.APPLICATION_SPECIFIC" class="add-link hide-from-toc">APPLICATION_SPECIFIC</h3></td>
            <td><code>254</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.VENDOR">
<td><h3 id="UsbClass.VENDOR" class="add-link hide-from-toc">VENDOR</h3></td>
            <td><code>255</code></td>
            <td></td>
        </tr>
        <tr id="UsbClass.UNDEFINED">
<td><h3 id="UsbClass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td><p>By designating 0xee as @unknown UNDEFINED, it is impossible for a legitimate physical
USB device class descriptor to collide with our sentinel. This allows FIDL to safely
parse valid vendor-specific devices (0xff) while gracefully handling any unexpected or
newly invented class codes as is_unknown() == true.</p>
</td>
        </tr>
</table>

### UsbMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UsbMode data-text="UsbMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=18)*
<p>USB operational modes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UsbMode.NONE">
<td><h3 id="UsbMode.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="UsbMode.HOST">
<td><h3 id="UsbMode.HOST" class="add-link hide-from-toc">HOST</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="UsbMode.PERIPHERAL">
<td><h3 id="UsbMode.PERIPHERAL" class="add-link hide-from-toc">PERIPHERAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="UsbMode.OTG">
<td><h3 id="UsbMode.OTG" class="add-link hide-from-toc">OTG</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### UsbSpeed [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UsbSpeed data-text="UsbSpeed"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=8)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UsbSpeed.UNDEFINED">
<td><h3 id="UsbSpeed.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="UsbSpeed.FULL">
<td><h3 id="UsbSpeed.FULL" class="add-link hide-from-toc">FULL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="UsbSpeed.LOW">
<td><h3 id="UsbSpeed.LOW" class="add-link hide-from-toc">LOW</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="UsbSpeed.HIGH">
<td><h3 id="UsbSpeed.HIGH" class="add-link hide-from-toc">HIGH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="UsbSpeed.SUPER">
<td><h3 id="UsbSpeed.SUPER" class="add-link hide-from-toc">SUPER</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="UsbSpeed.ENHANCED_SUPER">
<td><h3 id="UsbSpeed.ENHANCED_SUPER" class="add-link hide-from-toc">ENHANCED_SUPER</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>

### VendorSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VendorSubclass data-text="VendorSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=307)*
<p>USB Vendor subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VendorSubclass.ADB_FASTBOOT">
<td><h3 id="VendorSubclass.ADB_FASTBOOT" class="add-link hide-from-toc">ADB_FASTBOOT</h3></td>
            <td><code>66</code></td>
            <td></td>
        </tr>
        <tr id="VendorSubclass.VSOCK_BRIDGE">
<td><h3 id="VendorSubclass.VSOCK_BRIDGE" class="add-link hide-from-toc">VSOCK_BRIDGE</h3></td>
            <td><code>67</code></td>
            <td></td>
        </tr>
        <tr id="VendorSubclass.VENDOR">
<td><h3 id="VendorSubclass.VENDOR" class="add-link hide-from-toc">VENDOR</h3></td>
            <td><code>255</code></td>
            <td></td>
        </tr>
        <tr id="VendorSubclass.UNDEFINED">
<td><h3 id="VendorSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VideoEpDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VideoEpDescriptorSubtype data-text="VideoEpDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/video.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=54)*
<p>USB Video Class endpoint descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VideoEpDescriptorSubtype.GENERAL">
<td><h3 id="VideoEpDescriptorSubtype.GENERAL" class="add-link hide-from-toc">GENERAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VideoEpDescriptorSubtype.ENDPOINT">
<td><h3 id="VideoEpDescriptorSubtype.ENDPOINT" class="add-link hide-from-toc">ENDPOINT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="VideoEpDescriptorSubtype.INTERRUPT">
<td><h3 id="VideoEpDescriptorSubtype.INTERRUPT" class="add-link hide-from-toc">INTERRUPT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="VideoEpDescriptorSubtype.UNDEFINED">
<td><h3 id="VideoEpDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VideoRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VideoRequest data-text="VideoRequest"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/video.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=63)*
<p>USB Video Class setup request codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VideoRequest.SET_CUR">
<td><h3 id="VideoRequest.SET_CUR" class="add-link hide-from-toc">SET_CUR</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.SET_CUR_ALL">
<td><h3 id="VideoRequest.SET_CUR_ALL" class="add-link hide-from-toc">SET_CUR_ALL</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_CUR">
<td><h3 id="VideoRequest.GET_CUR" class="add-link hide-from-toc">GET_CUR</h3></td>
            <td><code>129</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_MIN">
<td><h3 id="VideoRequest.GET_MIN" class="add-link hide-from-toc">GET_MIN</h3></td>
            <td><code>130</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_MAX">
<td><h3 id="VideoRequest.GET_MAX" class="add-link hide-from-toc">GET_MAX</h3></td>
            <td><code>131</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_RES">
<td><h3 id="VideoRequest.GET_RES" class="add-link hide-from-toc">GET_RES</h3></td>
            <td><code>132</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_LEN">
<td><h3 id="VideoRequest.GET_LEN" class="add-link hide-from-toc">GET_LEN</h3></td>
            <td><code>133</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_INFO">
<td><h3 id="VideoRequest.GET_INFO" class="add-link hide-from-toc">GET_INFO</h3></td>
            <td><code>134</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_DEF">
<td><h3 id="VideoRequest.GET_DEF" class="add-link hide-from-toc">GET_DEF</h3></td>
            <td><code>135</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_CUR_ALL">
<td><h3 id="VideoRequest.GET_CUR_ALL" class="add-link hide-from-toc">GET_CUR_ALL</h3></td>
            <td><code>145</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_MIN_ALL">
<td><h3 id="VideoRequest.GET_MIN_ALL" class="add-link hide-from-toc">GET_MIN_ALL</h3></td>
            <td><code>146</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_MAX_ALL">
<td><h3 id="VideoRequest.GET_MAX_ALL" class="add-link hide-from-toc">GET_MAX_ALL</h3></td>
            <td><code>147</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_RES_ALL">
<td><h3 id="VideoRequest.GET_RES_ALL" class="add-link hide-from-toc">GET_RES_ALL</h3></td>
            <td><code>148</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.GET_DEF_ALL">
<td><h3 id="VideoRequest.GET_DEF_ALL" class="add-link hide-from-toc">GET_DEF_ALL</h3></td>
            <td><code>151</code></td>
            <td></td>
        </tr>
        <tr id="VideoRequest.UNDEFINED">
<td><h3 id="VideoRequest.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VideoSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VideoSubclass data-text="VideoSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/video.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=7)*
<p>USB Video subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VideoSubclass.CONTROL">
<td><h3 id="VideoSubclass.CONTROL" class="add-link hide-from-toc">CONTROL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VideoSubclass.STREAMING">
<td><h3 id="VideoSubclass.STREAMING" class="add-link hide-from-toc">STREAMING</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="VideoSubclass.INTERFACE_COLLECTION">
<td><h3 id="VideoSubclass.INTERFACE_COLLECTION" class="add-link hide-from-toc">INTERFACE_COLLECTION</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="VideoSubclass.UNDEFINED">
<td><h3 id="VideoSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VideoVcDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VideoVcDescriptorSubtype data-text="VideoVcDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/video.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=16)*
<p>USB Video Class VC interface descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VideoVcDescriptorSubtype.HEADER">
<td><h3 id="VideoVcDescriptorSubtype.HEADER" class="add-link hide-from-toc">HEADER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.INPUT_TERMINAL">
<td><h3 id="VideoVcDescriptorSubtype.INPUT_TERMINAL" class="add-link hide-from-toc">INPUT_TERMINAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.OUTPUT_TERMINAL">
<td><h3 id="VideoVcDescriptorSubtype.OUTPUT_TERMINAL" class="add-link hide-from-toc">OUTPUT_TERMINAL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.SELECTOR_UNIT">
<td><h3 id="VideoVcDescriptorSubtype.SELECTOR_UNIT" class="add-link hide-from-toc">SELECTOR_UNIT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.PROCESSING_UNIT">
<td><h3 id="VideoVcDescriptorSubtype.PROCESSING_UNIT" class="add-link hide-from-toc">PROCESSING_UNIT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.EXTENSION_UNIT">
<td><h3 id="VideoVcDescriptorSubtype.EXTENSION_UNIT" class="add-link hide-from-toc">EXTENSION_UNIT</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.ENCODING_UNIT">
<td><h3 id="VideoVcDescriptorSubtype.ENCODING_UNIT" class="add-link hide-from-toc">ENCODING_UNIT</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="VideoVcDescriptorSubtype.UNDEFINED">
<td><h3 id="VideoVcDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VideoVsControlSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VideoVsControlSelector data-text="VideoVsControlSelector"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/video.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=83)*
<p>USB Video Class streaming interface control selectors.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VideoVsControlSelector.PROBE_CONTROL">
<td><h3 id="VideoVsControlSelector.PROBE_CONTROL" class="add-link hide-from-toc">PROBE_CONTROL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.COMMIT_CONTROL">
<td><h3 id="VideoVsControlSelector.COMMIT_CONTROL" class="add-link hide-from-toc">COMMIT_CONTROL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.STILL_PROBE_CONTROL">
<td><h3 id="VideoVsControlSelector.STILL_PROBE_CONTROL" class="add-link hide-from-toc">STILL_PROBE_CONTROL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.STILL_COMMIT_CONTROL">
<td><h3 id="VideoVsControlSelector.STILL_COMMIT_CONTROL" class="add-link hide-from-toc">STILL_COMMIT_CONTROL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.STILL_IMAGE_TRIGGER_CONTROL">
<td><h3 id="VideoVsControlSelector.STILL_IMAGE_TRIGGER_CONTROL" class="add-link hide-from-toc">STILL_IMAGE_TRIGGER_CONTROL</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.STREAM_ERROR_CODE_CONTROL">
<td><h3 id="VideoVsControlSelector.STREAM_ERROR_CODE_CONTROL" class="add-link hide-from-toc">STREAM_ERROR_CODE_CONTROL</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.GENERATE_KEY_FRAME_CONTROL">
<td><h3 id="VideoVsControlSelector.GENERATE_KEY_FRAME_CONTROL" class="add-link hide-from-toc">GENERATE_KEY_FRAME_CONTROL</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.UPDATE_FRAME_SEGMENT_CONTROL">
<td><h3 id="VideoVsControlSelector.UPDATE_FRAME_SEGMENT_CONTROL" class="add-link hide-from-toc">UPDATE_FRAME_SEGMENT_CONTROL</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.SYNCH_DELAY_CONTROL">
<td><h3 id="VideoVsControlSelector.SYNCH_DELAY_CONTROL" class="add-link hide-from-toc">SYNCH_DELAY_CONTROL</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsControlSelector.UNDEFINED">
<td><h3 id="VideoVsControlSelector.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VideoVsDescriptorSubtype [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VideoVsDescriptorSubtype data-text="VideoVsDescriptorSubtype"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/video.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=29)*
<p>USB Video Class VS interface descriptor subtypes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VideoVsDescriptorSubtype.INPUT_HEADER">
<td><h3 id="VideoVsDescriptorSubtype.INPUT_HEADER" class="add-link hide-from-toc">INPUT_HEADER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.OUTPUT_HEADER">
<td><h3 id="VideoVsDescriptorSubtype.OUTPUT_HEADER" class="add-link hide-from-toc">OUTPUT_HEADER</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.STILL_IMAGE_FRAME">
<td><h3 id="VideoVsDescriptorSubtype.STILL_IMAGE_FRAME" class="add-link hide-from-toc">STILL_IMAGE_FRAME</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_UNCOMPRESSED">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_UNCOMPRESSED" class="add-link hide-from-toc">FORMAT_UNCOMPRESSED</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FRAME_UNCOMPRESSED">
<td><h3 id="VideoVsDescriptorSubtype.FRAME_UNCOMPRESSED" class="add-link hide-from-toc">FRAME_UNCOMPRESSED</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_MJPEG">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_MJPEG" class="add-link hide-from-toc">FORMAT_MJPEG</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FRAME_MJPEG">
<td><h3 id="VideoVsDescriptorSubtype.FRAME_MJPEG" class="add-link hide-from-toc">FRAME_MJPEG</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_MPEG2TS">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_MPEG2TS" class="add-link hide-from-toc">FORMAT_MPEG2TS</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_DV">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_DV" class="add-link hide-from-toc">FORMAT_DV</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.COLORFORMAT">
<td><h3 id="VideoVsDescriptorSubtype.COLORFORMAT" class="add-link hide-from-toc">COLORFORMAT</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_FRAME_BASED">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_FRAME_BASED" class="add-link hide-from-toc">FORMAT_FRAME_BASED</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FRAME_FRAME_BASED">
<td><h3 id="VideoVsDescriptorSubtype.FRAME_FRAME_BASED" class="add-link hide-from-toc">FRAME_FRAME_BASED</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_STREAM_BASED">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_STREAM_BASED" class="add-link hide-from-toc">FORMAT_STREAM_BASED</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_H264">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_H264" class="add-link hide-from-toc">FORMAT_H264</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FRAME_H264">
<td><h3 id="VideoVsDescriptorSubtype.FRAME_H264" class="add-link hide-from-toc">FRAME_H264</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_H264_SIMULCAST">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_H264_SIMULCAST" class="add-link hide-from-toc">FORMAT_H264_SIMULCAST</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_VP8">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_VP8" class="add-link hide-from-toc">FORMAT_VP8</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FRAME_VP8">
<td><h3 id="VideoVsDescriptorSubtype.FRAME_VP8" class="add-link hide-from-toc">FRAME_VP8</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.FORMAT_VP8_SIMULCAST">
<td><h3 id="VideoVsDescriptorSubtype.FORMAT_VP8_SIMULCAST" class="add-link hide-from-toc">FORMAT_VP8_SIMULCAST</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="VideoVsDescriptorSubtype.UNDEFINED">
<td><h3 id="VideoVsDescriptorSubtype.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### VsockProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VsockProtocol data-text="VsockProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=324)*
<p>USB Vsock protocol codes (for VendorSubclass.VSOCK_BRIDGE 0x43).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VsockProtocol.VSOCK_BRIDGE">
<td><h3 id="VsockProtocol.VSOCK_BRIDGE" class="add-link hide-from-toc">VSOCK_BRIDGE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="VsockProtocol.UNDEFINED">
<td><h3 id="VsockProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### WirelessProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WirelessProtocol data-text="WirelessProtocol"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=300)*
<p>USB Wireless protocol codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WirelessProtocol.MISC_RNDIS">
<td><h3 id="WirelessProtocol.MISC_RNDIS" class="add-link hide-from-toc">MISC_RNDIS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WirelessProtocol.UNDEFINED">
<td><h3 id="WirelessProtocol.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>

### WirelessSubclass [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WirelessSubclass data-text="WirelessSubclass"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=293)*
<p>USB Wireless subclass codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WirelessSubclass.MISC">
<td><h3 id="WirelessSubclass.MISC" class="add-link hide-from-toc">MISC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WirelessSubclass.UNDEFINED">
<td><h3 id="WirelessSubclass.UNDEFINED" class="add-link hide-from-toc">UNDEFINED</h3></td>
            <td><code>238</code></td>
            <td></td>
        </tr>
</table>



## **UNIONS**

### UsbHubDescriptorPayload [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbHubDescriptorPayload data-text="UsbHubDescriptorPayload"}
*Defined in [fuchsia.hardware.usb.descriptor/hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=56)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbHubDescriptorPayload.hs">
<td><h3 id="UsbHubDescriptorPayload.hs" class="add-link hide-from-toc">1</h3></td>
            <td><code>hs</code></td>
            <td>
                <code><a class='link' href='#Usb2Payload'>Usb2Payload</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbHubDescriptorPayload.ss">
<td><h3 id="UsbHubDescriptorPayload.ss" class="add-link hide-from-toc">2</h3></td>
            <td><code>ss</code></td>
            <td>
                <code><a class='link' href='#Usb3Payload'>Usb3Payload</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="AUDIO_3D_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=105">AUDIO_3D_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_ATTACK_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=119">AUDIO_ATTACK_TIME</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_CHORUS_DEPTH_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=114">AUDIO_CHORUS_DEPTH_CONTROL</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_CHORUS_LEVEL_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=112">AUDIO_CHORUS_LEVEL_CONTROL</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_CHORUS_RATE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=113">AUDIO_CHORUS_RATE_CONTROL</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_CH_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=111">AUDIO_CH_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_COMPRESSION_RATE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=116">AUDIO_COMPRESSION_RATE_CONTROL</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_DP_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=103">AUDIO_DP_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_DP_MODE_SELECT_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=104">AUDIO_DP_MODE_SELECT_CONTROL</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_DR_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=115">AUDIO_DR_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_AUTOMATIC_GAIN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=95">AUDIO_FU_BMA_AUTOMATIC_GAIN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_BASS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=91">AUDIO_FU_BMA_BASS</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_BASS_BOOST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=97">AUDIO_FU_BMA_BASS_BOOST</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_DELAY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=96">AUDIO_FU_BMA_DELAY</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_GRAPHIC_EQUALIZER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=94">AUDIO_FU_BMA_GRAPHIC_EQUALIZER</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_LOUDNESS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=98">AUDIO_FU_BMA_LOUDNESS</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_MID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=92">AUDIO_FU_BMA_MID</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_MUTE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=89">AUDIO_FU_BMA_MUTE</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>USB Audio Class feature unit control support bitmasks (<code>bmaControls</code>).</p>
</td>
        </tr>
        <tr id="AUDIO_FU_BMA_TREBLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=93">AUDIO_FU_BMA_TREBLE</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_FU_BMA_VOLUME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=90">AUDIO_FU_BMA_VOLUME</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_MAXAMPL_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=117">AUDIO_MAXAMPL_CONTROL</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_RELEASE_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=120">AUDIO_RELEASE_TIME</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_REVERB_FEEDBACK_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=110">AUDIO_REVERB_FEEDBACK_CONTROL</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_REVERB_LEVEL_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=108">AUDIO_REVERB_LEVEL_CONTROL</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_REVERB_TIME_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=109">AUDIO_REVERB_TIME_CONTROL</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_RV_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=107">AUDIO_RV_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_SPACIOUSNESS_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=106">AUDIO_SPACIOUSNESS_CONTROL</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_THRESHOLD_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=118">AUDIO_THRESHOLD_CONTROL</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_UD_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=101">AUDIO_UD_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>USB Audio Class processing and extension unit control selectors.</p>
</td>
        </tr>
        <tr id="AUDIO_UD_MODE_SELECT_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=102">AUDIO_UD_MODE_SELECT_CONTROL</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="AUDIO_XU_ENABLE_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/audio.fidl;l=121">AUDIO_XU_ENABLE_CONTROL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="CDC_PACKET_TYPE_ALL_MULTICAST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=35">CDC_PACKET_TYPE_ALL_MULTICAST</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="CDC_PACKET_TYPE_BROADCAST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=37">CDC_PACKET_TYPE_BROADCAST</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="CDC_PACKET_TYPE_DIRECTED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=36">CDC_PACKET_TYPE_DIRECTED</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="CDC_PACKET_TYPE_MULTICAST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=38">CDC_PACKET_TYPE_MULTICAST</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="CDC_PACKET_TYPE_PROMISCUOUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/cdc.fidl;l=34">CDC_PACKET_TYPE_PROMISCUOUS</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>USB CDC Ethernet packet filter mode bits.</p>
</td>
        </tr>
        <tr id="CONFIGURATION_REMOTE_WAKEUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=340">CONFIGURATION_REMOTE_WAKEUP</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Configuration attributes (<code>bm_attributes</code>).</p>
</td>
        </tr>
        <tr id="CONFIGURATION_RESERVED_7">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=342">CONFIGURATION_RESERVED_7</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="CONFIGURATION_SELF_POWERED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=341">CONFIGURATION_SELF_POWERED</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="DEVICE_STATUS_REMOTE_WAKEUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=346">DEVICE_STATUS_REMOTE_WAKEUP</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="DEVICE_STATUS_SELF_POWERED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=345">DEVICE_STATUS_SELF_POWERED</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Device status bits returned by <code>GET_STATUS</code> for a device.</p>
</td>
        </tr>
        <tr id="ENDPOINT_DIRECTION_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=85">ENDPOINT_DIRECTION_MASK</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bit 7 of <code>bEndpointAddress</code> (or <code>bmRequestType</code>) used to extract the <code>EndpointDirection</code>.</p>
</td>
        </tr>
        <tr id="ENDPOINT_MAX_PACKET_SIZE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=91">ENDPOINT_MAX_PACKET_SIZE_MASK</a></td>
                <td>
                    <code>2047</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Mask for bits [10:0] of <code>wMaxPacketSize</code> used to extract the maximum packet size.</p>
</td>
        </tr>
        <tr id="ENDPOINT_NUMBER_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=88">ENDPOINT_NUMBER_MASK</a></td>
                <td>
                    <code>15</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [3:0] of <code>bEndpointAddress</code> used to extract the endpoint number.</p>
</td>
        </tr>
        <tr id="ENDPOINT_STATUS_HALTED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=349">ENDPOINT_STATUS_HALTED</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Endpoint status bits returned by <code>GET_STATUS</code> for an endpoint.</p>
</td>
        </tr>
        <tr id="ENDPOINT_TYPE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=108">ENDPOINT_TYPE_MASK</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [1:0] of <code>bmAttributes</code> used to extract the <code>EndpointType</code>.</p>
</td>
        </tr>
        <tr id="REQUEST_RECIPIENT_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=154">REQUEST_RECIPIENT_MASK</a></td>
                <td>
                    <code>31</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [4:0] of <code>bmRequestType</code> used to extract the <code>RequestRecipient</code>.</p>
</td>
        </tr>
        <tr id="REQUEST_TYPE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=142">REQUEST_TYPE_MASK</a></td>
                <td>
                    <code>96</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [6:5] of <code>bmRequestType</code> used to extract the <code>RequestType</code>.</p>
</td>
        </tr>
        <tr id="SS_EP_COMP_ISOCH_COMP_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=97">SS_EP_COMP_ISOCH_COMP_MASK</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bit 7 of <code>bmAttributes</code> in SuperSpeed Endpoint Companion descriptor (<code>SSP_ISO_COMP</code>).</p>
</td>
        </tr>
        <tr id="SS_EP_COMP_ISOCH_MULT_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=94">SS_EP_COMP_ISOCH_MULT_MASK</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [1:0] of <code>bmAttributes</code> in SuperSpeed Endpoint Companion descriptor (<code>Mult</code>).</p>
</td>
        </tr>
        <tr id="STANDARD_DEVICE_REQUEST_IN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=168">STANDARD_DEVICE_REQUEST_IN</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="STANDARD_DEVICE_REQUEST_OUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=167">STANDARD_DEVICE_REQUEST_OUT</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Combined <code>bmRequestType</code> for Standard Device requests (OUT/IN).</p>
</td>
        </tr>
        <tr id="STANDARD_ENDPOINT_REQUEST_IN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=176">STANDARD_ENDPOINT_REQUEST_IN</a></td>
                <td>
                    <code>130</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="STANDARD_ENDPOINT_REQUEST_OUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=175">STANDARD_ENDPOINT_REQUEST_OUT</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Combined <code>bmRequestType</code> for Standard Endpoint requests (OUT/IN).</p>
</td>
        </tr>
        <tr id="STANDARD_INTERFACE_REQUEST_IN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=172">STANDARD_INTERFACE_REQUEST_IN</a></td>
                <td>
                    <code>129</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="STANDARD_INTERFACE_REQUEST_OUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=171">STANDARD_INTERFACE_REQUEST_OUT</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Combined <code>bmRequestType</code> for Standard Interface requests (OUT/IN).</p>
</td>
        </tr>
        <tr id="SYNCHRONIZATION_TYPE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=119">SYNCHRONIZATION_TYPE_MASK</a></td>
                <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [3:2] of <code>bmAttributes</code> used to extract the <code>SynchronizationType</code>.</p>
</td>
        </tr>
        <tr id="USAGE_TYPE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/usb.fidl;l=130">USAGE_TYPE_MASK</a></td>
                <td>
                    <code>48</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Mask for bits [5:4] of <code>bmAttributes</code> used to extract the <code>UsageType</code>.</p>
</td>
        </tr>
        <tr id="USB_C_BH_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=98">USB_C_BH_PORT_RESET</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_CONFIG_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=100">USB_C_PORT_CONFIG_ERROR</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=93">USB_C_PORT_CONNECTION</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=94">USB_C_PORT_ENABLE</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_HIGH_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=103">USB_C_PORT_HIGH_SPEED</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_INDICATOR_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=105">USB_C_PORT_INDICATOR_CONTROL</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_LINK_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=99">USB_C_PORT_LINK_STATE</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_LOW_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=102">USB_C_PORT_LOW_SPEED</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=96">USB_C_PORT_OVER_CURRENT</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=101">USB_C_PORT_POWER</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=97">USB_C_PORT_RESET</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=95">USB_C_PORT_SUSPEND</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_C_PORT_TEST_MODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=104">USB_C_PORT_TEST_MODE</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_BH_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=36">USB_FEATURE_BH_PORT_RESET</a></td>
                <td>
                    <code>28</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_BH_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=37">USB_FEATURE_C_BH_PORT_RESET</a></td>
                <td>
                    <code>29</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_HUB_LOCAL_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=14">USB_FEATURE_C_HUB_LOCAL_POWER</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_HUB_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=15">USB_FEATURE_C_HUB_OVER_CURRENT</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_CONFIG_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=34">USB_FEATURE_C_PORT_CONFIG_ERROR</a></td>
                <td>
                    <code>26</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=24">USB_FEATURE_C_PORT_CONNECTION</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=25">USB_FEATURE_C_PORT_ENABLE</a></td>
                <td>
                    <code>17</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_LINK_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=33">USB_FEATURE_C_PORT_LINK_STATE</a></td>
                <td>
                    <code>25</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=27">USB_FEATURE_C_PORT_OVER_CURRENT</a></td>
                <td>
                    <code>19</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=28">USB_FEATURE_C_PORT_RESET</a></td>
                <td>
                    <code>20</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_C_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=26">USB_FEATURE_C_PORT_SUSPEND</a></td>
                <td>
                    <code>18</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_FORCE_LINKPM_ACCEPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=38">USB_FEATURE_FORCE_LINKPM_ACCEPT</a></td>
                <td>
                    <code>30</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=16">USB_FEATURE_PORT_CONNECTION</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=17">USB_FEATURE_PORT_ENABLE</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_INDICATOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=30">USB_FEATURE_PORT_INDICATOR</a></td>
                <td>
                    <code>22</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_LINK_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=21">USB_FEATURE_PORT_LINK_STATE</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_LOW_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=23">USB_FEATURE_PORT_LOW_SPEED</a></td>
                <td>
                    <code>9</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=19">USB_FEATURE_PORT_OVER_CURRENT</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=22">USB_FEATURE_PORT_POWER</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_REMOTE_WAKE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=35">USB_FEATURE_PORT_REMOTE_WAKE_MASK</a></td>
                <td>
                    <code>27</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=20">USB_FEATURE_PORT_RESET</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=18">USB_FEATURE_PORT_SUSPEND</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_TEST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=29">USB_FEATURE_PORT_TEST</a></td>
                <td>
                    <code>21</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_U1_TIMEOUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=31">USB_FEATURE_PORT_U1_TIMEOUT</a></td>
                <td>
                    <code>23</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_FEATURE_PORT_U2_TIMEOUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=32">USB_FEATURE_PORT_U2_TIMEOUT</a></td>
                <td>
                    <code>24</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_HUB_SET_DEPTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=11">USB_HUB_SET_DEPTH</a></td>
                <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=81">USB_PORT_CONNECTION</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=82">USB_PORT_ENABLE</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_HIGH_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=88">USB_PORT_HIGH_SPEED</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_INDICATOR_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=90">USB_PORT_INDICATOR_CONTROL</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_LOW_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=87">USB_PORT_LOW_SPEED</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=84">USB_PORT_OVER_CURRENT</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=86">USB_PORT_POWER</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=85">USB_PORT_RESET</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=83">USB_PORT_SUSPEND</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_PORT_TEST_MODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=89">USB_PORT_TEST_MODE</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="USB_RECIP_HUB">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=7">USB_RECIP_HUB</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="USB_RECIP_PORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/hub.fidl;l=8">USB_RECIP_PORT</a></td>
                <td>
                    <code>35</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_BM_HINT_COMP_QUALITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=104">VIDEO_BM_HINT_COMP_QUALITY</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_BM_HINT_COMP_WINDOW_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=105">VIDEO_BM_HINT_COMP_WINDOW_SIZE</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_BM_HINT_FRAME_INTERVAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=101">VIDEO_BM_HINT_FRAME_INTERVAL</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>USB Video Class stream negotiation <code>bmHint</code> bits.</p>
</td>
        </tr>
        <tr id="VIDEO_BM_HINT_KEY_FRAME_RATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=102">VIDEO_BM_HINT_KEY_FRAME_RATE</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_BM_HINT_P_FRAME_RATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=103">VIDEO_BM_HINT_P_FRAME_RATE</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_GUID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=98">VIDEO_GUID_LENGTH</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>USB Video Class format GUID length.</p>
</td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_EOF">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=109">VIDEO_VS_PAYLOAD_HEADER_EOF</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_EOH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=115">VIDEO_VS_PAYLOAD_HEADER_EOH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_ERR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=114">VIDEO_VS_PAYLOAD_HEADER_ERR</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_FID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=108">VIDEO_VS_PAYLOAD_HEADER_FID</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>USB Video Class payload header <code>bmHeaderInfo</code> bits.</p>
</td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_PTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=110">VIDEO_VS_PAYLOAD_HEADER_PTS</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_RES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=112">VIDEO_VS_PAYLOAD_HEADER_RES</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_SCR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=111">VIDEO_VS_PAYLOAD_HEADER_SCR</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VIDEO_VS_PAYLOAD_HEADER_STI">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.descriptor/video.fidl;l=113">VIDEO_VS_PAYLOAD_HEADER_STI</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>
