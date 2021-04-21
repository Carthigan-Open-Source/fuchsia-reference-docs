[TOC]

# fuchsia.hardware.usb


## **PROTOCOLS**

## Usb {#Usb}
*Defined in [fuchsia.hardware.usb/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb/usb.banjo;l=12)*


### CancelAll {#fuchsia.hardware.usb/Usb.CancelAll}

<p>Cancels all transactions currently queued on the specified endpoint.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ControlIn {#fuchsia.hardware.usb/Usb.ControlIn}


#### Request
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


#### Response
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

### ControlOut {#fuchsia.hardware.usb/Usb.ControlOut}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableEndpoint {#fuchsia.hardware.usb/Usb.EnableEndpoint}

<p>Enables a USB endpoint, configuring it as specified by the provided descriptors.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetConfiguration {#fuchsia.hardware.usb/Usb.GetConfiguration}

<p>Returns the currently selected configuration for the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### GetConfigurationDescriptor {#fuchsia.hardware.usb/Usb.GetConfigurationDescriptor}

<p>Returns the configuration descriptor for the specified configuration.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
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

### GetConfigurationDescriptorLength {#fuchsia.hardware.usb/Usb.GetConfigurationDescriptorLength}

<p>Returns the length of the configuration descriptor for the specified configuration.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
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

### GetCurrentFrame {#fuchsia.hardware.usb/Usb.GetCurrentFrame}

<p>Returns the current frame (in milliseconds), used for isochronous transfers.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetDescriptors {#fuchsia.hardware.usb/Usb.GetDescriptors}

<p>returns the USB descriptors for the USB device or interface.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descs</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### GetDescriptorsLength {#fuchsia.hardware.usb/Usb.GetDescriptorsLength}

<p>Returns the length of the USB descriptors for the USB device or interface.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetDeviceDescriptor {#fuchsia.hardware.usb/Usb.GetDeviceDescriptor}

<p>Returns the device's device descriptor.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbDeviceDescriptor'>UsbDeviceDescriptor</a></code>
            </td>
        </tr></table>

### GetDeviceId {#fuchsia.hardware.usb/Usb.GetDeviceId}

<p>Returns the device ID for the device.
This ID is generated by and used internally by the USB HCI controller driver.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetMaxTransferSize {#fuchsia.hardware.usb/Usb.GetMaxTransferSize}

<p>Returns the maximum amount of data that can be transferred on an endpoint in a single
transaction.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetRequestSize {#fuchsia.hardware.usb/Usb.GetRequestSize}

<p>Returns the size needed for a |usb_request_t|, including private storage needed by
all layers of the USB stack.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetSpeed {#fuchsia.hardware.usb/Usb.GetSpeed}

<p>Returns the speed of the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>

### GetStringDescriptor {#fuchsia.hardware.usb/Usb.GetStringDescriptor}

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

#### Request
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


#### Response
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

### RequestQueue {#fuchsia.hardware.usb/Usb.RequestQueue}

<p>Queues a USB request.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ResetDevice {#fuchsia.hardware.usb/Usb.ResetDevice}

<p>Resets the device and restores the prior configuration.
Returns ZX_ERR_BAD_STATE if the device is already being reset.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ResetEndpoint {#fuchsia.hardware.usb/Usb.ResetEndpoint}

<p>Resets an endpoint that is in a halted or error state.
Endpoints will be halted if the device returns a STALL in response to a USB transaction.
When that occurs, the transaction will fail with ERR_IO_REFUSED.
usb_reset_endpoint() the endpoint to normal running state.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetConfiguration {#fuchsia.hardware.usb/Usb.SetConfiguration}

<p>Selects the configuration for the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetInterface {#fuchsia.hardware.usb/Usb.SetInterface}

<p>Selects an alternate setting for a USB interface.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













