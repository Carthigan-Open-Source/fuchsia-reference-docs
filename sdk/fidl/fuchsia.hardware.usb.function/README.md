<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.function



## **PROTOCOLS**

## UsbFunction {#UsbFunction}
*Defined in [fuchsia.hardware.usb.function/usb-function.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.function/usb-function.fidl;l=12)*



### AllocEp {#UsbFunction.AllocEp}

<p>Allocates a unique endpoint descriptor number.</p>


#### Request {#UsbFunction.AllocEp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>direction</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbFunction.AllocEp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### AllocInterface {#UsbFunction.AllocInterface}

<p>Allocates a unique interface descriptor number.</p>


#### Request {#UsbFunction.AllocInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbFunction.AllocInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>intf_num</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### AllocStringDesc {#UsbFunction.AllocStringDesc}

<p>Adds a string descriptor to the device configuration.</p>


#### Request {#UsbFunction.AllocStringDesc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>string</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#UsbFunction.AllocStringDesc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### CancelAll {#UsbFunction.CancelAll}

<p>Cancels all transactions currently queued on the specified endpoint.</p>


#### Request {#UsbFunction.CancelAll_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbFunction.CancelAll_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigEp {#UsbFunction.ConfigEp}

<p>Configures an endpoint based on provided descriptors.</p>


#### Request {#UsbFunction.ConfigEp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbEndpointDescriptor'>UsbEndpointDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>ss_comp_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSsEpCompDescriptor'>UsbSsEpCompDescriptor</a></code>
            </td>
        </tr></table>


#### Response {#UsbFunction.ConfigEp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DisableEp {#UsbFunction.DisableEp}

<p>Disables the specified endpoint.</p>


#### Request {#UsbFunction.DisableEp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbFunction.DisableEp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EpClearStall {#UsbFunction.EpClearStall}

<p>Clears a stall condition for the specified endpoint.</p>


#### Request {#UsbFunction.EpClearStall_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbFunction.EpClearStall_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EpSetStall {#UsbFunction.EpSetStall}

<p>Stalls the specified endpoint.</p>


#### Request {#UsbFunction.EpSetStall_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbFunction.EpSetStall_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetRequestSize {#UsbFunction.GetRequestSize}

<p>Returns the size needed for a |usb_request_t|, including private storage needed by the
HCI driver.</p>


#### Request {#UsbFunction.GetRequestSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbFunction.GetRequestSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### RequestQueue {#UsbFunction.RequestQueue}

<p>Queues a USB request with the lower level driver.</p>


#### Request {#UsbFunction.RequestQueue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>usb_request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#UsbRequest'>UsbRequest</a></code>
            </td>
        </tr><tr>
            <td><code>complete_cb</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#UsbRequestCompleteCallback'>UsbRequestCompleteCallback</a></code>
            </td>
        </tr></table>


#### Response {#UsbFunction.RequestQueue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetInterface {#UsbFunction.SetInterface}

<p>Registers callbacks to the USB function driver.</p>


#### Request {#UsbFunction.SetInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='#UsbFunctionInterface'>UsbFunctionInterface</a></code>
            </td>
        </tr></table>


#### Response {#UsbFunction.SetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## UsbFunctionInterface {#UsbFunctionInterface}
*Defined in [fuchsia.hardware.usb.function/usb-function.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.function/usb-function.fidl;l=96)*

<p>Interface implemented by the USB function driver.</p>


### Control {#UsbFunctionInterface.Control}

<p>Callback for handling ep0 control requests.</p>


#### Request {#UsbFunctionInterface.Control_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>setup</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSetup'>UsbSetup</a></code>
            </td>
        </tr><tr>
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#UsbFunctionInterface.Control_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>read</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### GetDescriptors {#UsbFunctionInterface.GetDescriptors}

<p>Returns the descriptor list for the function.
TODO(voydanoff) - descriptors will likely vary (different max packet sizes, etc)
depending on whether we are in low/full, high or super speed mode.
We will need to add a usb_speed_t argument to this callback.</p>


#### Request {#UsbFunctionInterface.GetDescriptors_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbFunctionInterface.GetDescriptors_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptors</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### GetDescriptorsSize {#UsbFunctionInterface.GetDescriptorsSize}

<p>Returns the size of the descriptor list for the function.</p>


#### Request {#UsbFunctionInterface.GetDescriptorsSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbFunctionInterface.GetDescriptorsSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetConfigured {#UsbFunctionInterface.SetConfigured}

<p>Called to inform the function driver when the USB device configured state changes.
Called with configured == true in response to a SET_CONFIGURATION control request
that selects a configuration that contains this function. In this case, the function driver
should call usb_function_config_ep() to configure its endpoints.
Called with configured == false when configuration is disabled or USB is disconnected.
The function driver should then call usb_function_disable_ep() to disable its endpoints.</p>


#### Request {#UsbFunctionInterface.SetConfigured_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configured</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>


#### Response {#UsbFunctionInterface.SetConfigured_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetInterface {#UsbFunctionInterface.SetInterface}

<p>Called to set an alternate setting for an interface due to a SET_INTERFACE control request.
The function driver should call usb_function_config_ep() and/or usb_function_config_ep()
to configure or disable the interface's endpoints as appropriate.</p>


#### Request {#UsbFunctionInterface.SetInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>alt_setting</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbFunctionInterface.SetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













