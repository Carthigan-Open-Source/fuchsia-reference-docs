<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.peripheral

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=51)*


### ClearFunctions {#Device.ClearFunctions}

<p>Tells the device to remove the child devices for the configuration's interfaces
and reset the list of functions to empty. The device identity (vendor ID,
manufacturer and serial strings) is kept until the next <code>SetConfiguration</code>;
the product ID and product string, which describe the functions, are reset.
Returns once all functions have been cleared, after the <code>FunctionsCleared</code>
event is sent to the state change listener.</p>



#### Request {#Device.ClearFunctions_Request}

&lt;EMPTY&gt;


#### Response {#Device.ClearFunctions_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ClearFunctions_Result'>Device_ClearFunctions_Result</a></code>
            </td>
        </tr>
</table>

### GetConfiguration {#Device.GetConfiguration}

<p>Retrieves the current device descriptor and active configuration descriptors.</p>
<p>Returns the active USB device descriptor and all associated configuration
descriptors registered with the peripheral device manager. When no
configuration is active (before the first configuration is set, or after
<code>ClearFunctions</code>), returns the current device identity (the vendor ID,
manufacturer and serial strings, and other base fields from the boot
configuration or the last <code>SetConfiguration</code>) with <code>id_product</code> set to 0,
an empty product string, <code>b_num_configurations</code> set to 0, and an empty
<code>config_descriptors</code>.</p>



#### Request {#Device.GetConfiguration_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetConfiguration_Result'>Device_GetConfiguration_Result</a></code>
            </td>
        </tr>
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
        </tr>
        <tr>
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ConfigurationDescriptor'>ConfigurationDescriptor</a>&gt;:5</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetConfiguration_Result'>Device_SetConfiguration_Result</a></code>
            </td>
        </tr>
</table>

### SetStateChangeListener {#Device.SetStateChangeListener}

<p>Adds a state change listener that is invoked when a state change completes.</p>



#### Request {#Device.SetStateChangeListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#Events'>Events</a></code>
            </td>
        </tr>
</table>


## Events {#Events}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=44)*
<p>Events protocol that is used as a callback to inform the client
of the completion of various server-side events.
This callback interface can be registered using the SetStateChangeListener
method on the Device protocol.</p>


### FunctionRegistered {#Events.FunctionRegistered}

<p>Invoked when a function registers</p>



#### Request {#Events.FunctionRegistered_Request}

&lt;EMPTY&gt;


#### Response {#Events.FunctionRegistered_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Events_FunctionRegistered_Result'>Events_FunctionRegistered_Result</a></code>
            </td>
        </tr>
</table>

### FunctionsCleared {#Events.FunctionsCleared}

<p>Invoked when all functions have been cleared.</p>



#### Request {#Events.FunctionsCleared_Request}

&lt;EMPTY&gt;



## **STRUCTS**

### DeviceDescriptor  {#DeviceDescriptor data-text="DeviceDescriptor"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=25)*
<p>The fields in DeviceDescriptor match those in usb_descriptor_t in the USB specification,
except for the string fields.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceDescriptor.bcd_usb">
            <td><code>bcd_usb</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.b_device_class">
            <td><code>b_device_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.b_device_sub_class">
            <td><code>b_device_sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.b_device_protocol">
            <td><code>b_device_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.b_max_packet_size0">
            <td><code>b_max_packet_size0</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.id_vendor">
            <td><code>id_vendor</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.id_product">
            <td><code>id_product</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.bcd_device">
            <td><code>bcd_device</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.manufacturer">
            <td><code>manufacturer</code></td>
            <td>
                <code>string:127</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.product">
            <td><code>product</code></td>
            <td>
                <code>string:127</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.serial">
            <td><code>serial</code></td>
            <td>
                <code>string:127</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceDescriptor.b_num_configurations">
            <td><code>b_num_configurations</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ClearFunctions_Response  {#Device_ClearFunctions_Response data-text="Device_ClearFunctions_Response"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=81)*

&lt;EMPTY&gt;

### Device_GetConfiguration_Response  {#Device_GetConfiguration_Response data-text="Device_GetConfiguration_Response"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=62)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetConfiguration_Response.device_desc">
            <td><code>device_desc</code></td>
            <td>
                <code><a class='link' href='#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetConfiguration_Response.config_descriptors">
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ConfigurationDescriptor'>ConfigurationDescriptor</a>&gt;:5</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_SetConfiguration_Response  {#Device_SetConfiguration_Response data-text="Device_SetConfiguration_Response"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=73)*

&lt;EMPTY&gt;

### Events_FunctionRegistered_Response  {#Events_FunctionRegistered_Response data-text="Events_FunctionRegistered_Response"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=46)*

&lt;EMPTY&gt;

### FunctionDescriptor  {#FunctionDescriptor data-text="FunctionDescriptor"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=15)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="FunctionDescriptor.interface_class">
            <td><code>interface_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="FunctionDescriptor.interface_subclass">
            <td><code>interface_subclass</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="FunctionDescriptor.interface_protocol">
            <td><code>interface_protocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Device_ClearFunctions_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ClearFunctions_Result data-text="Device_ClearFunctions_Result"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ClearFunctions_Result.response">
<td><h3 id="Device_ClearFunctions_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ClearFunctions_Response'>Device_ClearFunctions_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ClearFunctions_Result.framework_err">
<td><h3 id="Device_ClearFunctions_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetConfiguration_Result data-text="Device_GetConfiguration_Result"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetConfiguration_Result.response">
<td><h3 id="Device_GetConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetConfiguration_Response'>Device_GetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetConfiguration_Result.err">
<td><h3 id="Device_GetConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetConfiguration_Result.framework_err">
<td><h3 id="Device_GetConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetConfiguration_Result data-text="Device_SetConfiguration_Result"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=73)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetConfiguration_Result.response">
<td><h3 id="Device_SetConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetConfiguration_Response'>Device_SetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetConfiguration_Result.err">
<td><h3 id="Device_SetConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetConfiguration_Result.framework_err">
<td><h3 id="Device_SetConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Events_FunctionRegistered_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Events_FunctionRegistered_Result data-text="Events_FunctionRegistered_Result"}
*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Events_FunctionRegistered_Result.response">
<td><h3 id="Events_FunctionRegistered_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Events_FunctionRegistered_Response'>Events_FunctionRegistered_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Events_FunctionRegistered_Result.framework_err">
<td><h3 id="Events_FunctionRegistered_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_CONFIG_DESCRIPTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=10">MAX_CONFIG_DESCRIPTORS</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_FUNCTION_DESCRIPTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=9">MAX_FUNCTION_DESCRIPTORS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_STRING_DESCRIPTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=11">MAX_STRING_DESCRIPTORS</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=13">MAX_STRING_LENGTH</a></td>
                <td>
                    <code>127</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConfigurationDescriptor">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=21">ConfigurationDescriptor</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_FUNCTION_DESCRIPTORS'>MAX_FUNCTION_DESCRIPTORS</a></code>]</td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.usb.peripheral/usb-peripheral.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=90)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.peripheral/usb-peripheral.fidl;l=91">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.peripheral/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
