<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb



## **PROTOCOLS**

## Usb {#Usb}
*Defined in [fuchsia.hardware.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb/usb.fidl;l=12)*



### CancelAll {#Usb.CancelAll}

<p>Cancels all transactions currently queued on the specified endpoint.</p>


#### Request {#Usb.CancelAll_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Usb.CancelAll_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ControlIn {#Usb.ControlIn}



#### Request {#Usb.ControlIn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request_type</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>


#### Response {#Usb.ControlIn_Response}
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

### ControlOut {#Usb.ControlOut}



#### Request {#Usb.ControlOut_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request_type</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Usb.ControlOut_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableEndpoint {#Usb.EnableEndpoint}

<p>Enables a USB endpoint, configuring it as specified by the provided descriptors.</p>


#### Request {#Usb.EnableEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbEndpointDescriptor'>UsbEndpointDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>ss_com_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSsEpCompDescriptor'>UsbSsEpCompDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Usb.EnableEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetConfiguration {#Usb.GetConfiguration}

<p>Returns the currently selected configuration for the device.</p>


#### Request {#Usb.GetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### GetConfigurationDescriptor {#Usb.GetConfigurationDescriptor}

<p>Returns the configuration descriptor for the specified configuration.</p>


#### Request {#Usb.GetConfigurationDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Usb.GetConfigurationDescriptor_Response}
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
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### GetConfigurationDescriptorLength {#Usb.GetConfigurationDescriptorLength}

<p>Returns the length of the configuration descriptor for the specified configuration.</p>


#### Request {#Usb.GetConfigurationDescriptorLength_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Usb.GetConfigurationDescriptorLength_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetCurrentFrame {#Usb.GetCurrentFrame}

<p>Returns the current frame (in milliseconds), used for isochronous transfers.</p>


#### Request {#Usb.GetCurrentFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetCurrentFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetDescriptors {#Usb.GetDescriptors}

<p>returns the USB descriptors for the USB device or interface.</p>


#### Request {#Usb.GetDescriptors_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetDescriptors_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descs</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### GetDescriptorsLength {#Usb.GetDescriptorsLength}

<p>Returns the length of the USB descriptors for the USB device or interface.</p>


#### Request {#Usb.GetDescriptorsLength_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetDescriptorsLength_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetDeviceDescriptor {#Usb.GetDeviceDescriptor}

<p>Returns the device's device descriptor.</p>


#### Request {#Usb.GetDeviceDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetDeviceDescriptor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbDeviceDescriptor'>UsbDeviceDescriptor</a></code>
            </td>
        </tr></table>

### GetDeviceId {#Usb.GetDeviceId}

<p>Returns the device ID for the device.
This ID is generated by and used internally by the USB HCI controller driver.</p>


#### Request {#Usb.GetDeviceId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetDeviceId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetMaxTransferSize {#Usb.GetMaxTransferSize}

<p>Returns the maximum amount of data that can be transferred on an endpoint in a single
transaction.</p>


#### Request {#Usb.GetMaxTransferSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Usb.GetMaxTransferSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetRequestSize {#Usb.GetRequestSize}

<p>Returns the size needed for a |usb_request_t|, including private storage needed by
all layers of the USB stack.</p>


#### Request {#Usb.GetRequestSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetRequestSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetSpeed {#Usb.GetSpeed}

<p>Returns the speed of the device.</p>


#### Request {#Usb.GetSpeed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.GetSpeed_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>

### GetStringDescriptor {#Usb.GetStringDescriptor}

<p>Fetch the descriptor using the provided descriptor ID and language ID.  If
the language ID requested is not available, the first entry of the language
ID table will be used instead and be provided in the updated version of the
parameter.</p>
<p>The string will be encoded using UTF-8, and will be truncated to fit the
space provided by the buflen parameter.  buflen will be updated to indicate
the amount of space needed to hold the actual UTF-8 encoded string lenth, and
may be larger than the original value passed.  Embedded nulls may be present
in the string, and the result may not be null terminated if the string
occupies the entire provided buffer.</p>


#### Request {#Usb.GetStringDescriptor_Request}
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


#### Response {#Usb.GetStringDescriptor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>lang_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>string</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### RequestQueue {#Usb.RequestQueue}

<p>Queues a USB request.</p>


#### Request {#Usb.RequestQueue_Request}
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


#### Response {#Usb.RequestQueue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ResetDevice {#Usb.ResetDevice}

<p>Resets the device and restores the prior configuration.
Returns ZX_ERR_BAD_STATE if the device is already being reset.</p>


#### Request {#Usb.ResetDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Usb.ResetDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ResetEndpoint {#Usb.ResetEndpoint}

<p>Resets an endpoint that is in a halted or error state.
Endpoints will be halted if the device returns a STALL in response to a USB transaction.
When that occurs, the transaction will fail with ERR_IO_REFUSED.
usb_reset_endpoint() the endpoint to normal running state.</p>


#### Request {#Usb.ResetEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Usb.ResetEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetConfiguration {#Usb.SetConfiguration}

<p>Selects the configuration for the device.</p>


#### Request {#Usb.SetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Usb.SetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetInterface {#Usb.SetInterface}

<p>Selects an alternate setting for a USB interface.</p>


#### Request {#Usb.SetInterface_Request}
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


#### Response {#Usb.SetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













