<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.peripheral



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=52)*



### ClearFunctions {#Device.ClearFunctions}

<p>Tells the device to remove the child devices for the configuration's interfaces
and reset the list of functions to empty.
The caller should wait for the <code>FunctionsCleared</code> event.</p>


#### Request {#Device.ClearFunctions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.ClearFunctions_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetConfiguration {#Device.SetConfiguration}

<p>Sets the device's descriptors, adds the functions and creates the child devices for the
configuration's interfaces.
At least one function descriptor must be provided.</p>


#### Request {#Device.SetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_desc</code></td>
            <td>
                <code><a class='link' href='#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;vector&lt;<a class='link' href='#FunctionDescriptor'>FunctionDescriptor</a>&gt;&gt;[5]</code>
            </td>
        </tr></table>


#### Response {#Device.SetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_SetConfiguration_Result'>Device_SetConfiguration_Result</a></code>
            </td>
        </tr></table>

### SetStateChangeListener {#Device.SetStateChangeListener}

<p>Adds a state change listener that is invoked when a state change completes.</p>


#### Request {#Device.SetStateChangeListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Events'>Events</a>&gt;</code>
            </td>
        </tr></table>



## Events {#Events}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=45)*

<p>Events protocol that is used as a callback to inform the client
of the completion of various server-side events.
This callback interface can be registered using the SetStateChangeListener
method on the Device protocol.</p>


### FunctionRegistered {#Events.FunctionRegistered}

<p>Invoked when a function registers</p>


#### Request {#Events.FunctionRegistered_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Events.FunctionRegistered_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### FunctionsCleared {#Events.FunctionsCleared}

<p>Invoked when all functions have been cleared.</p>


#### Request {#Events.FunctionsCleared_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### DeviceDescriptor  {#DeviceDescriptor data-text="DeviceDescriptor"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=25)*

<p>The fields in DeviceDescriptor match those in usb_descriptor_t in the USB specification,
except for the string fields.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceDescriptor.bcd_usb">
            <td><code>bcd_usb</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.b_device_class">
            <td><code>b_device_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.b_device_sub_class">
            <td><code>b_device_sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.b_device_protocol">
            <td><code>b_device_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.b_max_packet_size0">
            <td><code>b_max_packet_size0</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.id_vendor">
            <td><code>id_vendor</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.id_product">
            <td><code>id_product</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.bcd_device">
            <td><code>bcd_device</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.manufacturer">
            <td><code>manufacturer</code></td>
            <td>
                <code>string[127]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.product">
            <td><code>product</code></td>
            <td>
                <code>string[127]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.serial">
            <td><code>serial</code></td>
            <td>
                <code>string[127]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceDescriptor.b_num_configurations">
            <td><code>b_num_configurations</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_SetConfiguration_Response  {#Device_SetConfiguration_Response data-text="Device_SetConfiguration_Response"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=59)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FunctionDescriptor  {#FunctionDescriptor data-text="FunctionDescriptor"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FunctionDescriptor.interface_class">
            <td><code>interface_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FunctionDescriptor.interface_subclass">
            <td><code>interface_subclass</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FunctionDescriptor.interface_protocol">
            <td><code>interface_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_SetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_SetConfiguration_Result data-text="Device_SetConfiguration_Result"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_SetConfiguration_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetConfiguration_Response'>Device_SetConfiguration_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_SetConfiguration_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_CONFIG_DESCRIPTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=9">MAX_CONFIG_DESCRIPTORS</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_FUNCTION_DESCRIPTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=8">MAX_FUNCTION_DESCRIPTORS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_STRING_DESCRIPTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=10">MAX_STRING_DESCRIPTORS</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=12">MAX_STRING_LENGTH</a></td>
            <td>
                    <code>127</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConfigurationDescriptor">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=21">ConfigurationDescriptor</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_FUNCTION_DESCRIPTORS'>MAX_FUNCTION_DESCRIPTORS</a></code>]</td>
            <td>
</td>
        </tr></table>

