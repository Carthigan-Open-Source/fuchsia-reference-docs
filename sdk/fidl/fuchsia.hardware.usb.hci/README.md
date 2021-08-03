<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.hci



## **PROTOCOLS**

## UsbHci {#UsbHci}
*Defined in [fuchsia.hardware.usb.hci/usb-hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hci/usb-hci.fidl;l=15)*

<p>The UsbHci protocol is implemented by a USB Host Controller driver.</p>


### CancelAll {#UsbHci.CancelAll}

<p>Cancels all transactions currently queued on the specified endpoint.</p>


#### Request {#UsbHci.CancelAll_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbHci.CancelAll_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureHub {#UsbHci.ConfigureHub}

<p>Called by the USB hub driver to configure a newly enumerated USB hub.</p>


#### Request {#UsbHci.ConfigureHub_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.hubdescriptor/'>fuchsia.hardware.usb.hubdescriptor</a>/<a class='link' href='../fuchsia.hardware.usb.hubdescriptor/#UsbHubDescriptor'>UsbHubDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>multi_tt</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#UsbHci.ConfigureHub_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableEndpoint {#UsbHci.EnableEndpoint}

<p>Enables or disables an endpoint using parameters derived from |ep_desc|.</p>


#### Request {#UsbHci.EnableEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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


#### Response {#UsbHci.EnableEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetCurrentFrame {#UsbHci.GetCurrentFrame}

<p>Returns the current frame (in milliseconds), used for isochronous transfers.</p>


#### Request {#UsbHci.GetCurrentFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbHci.GetCurrentFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetMaxDeviceCount {#UsbHci.GetMaxDeviceCount}

<p>Returns the maximum number of USB devices that might be connected to the controller.</p>


#### Request {#UsbHci.GetMaxDeviceCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbHci.GetMaxDeviceCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetMaxTransferSize {#UsbHci.GetMaxTransferSize}

<p>Returns the maximum size of a packet that can be queued on the specified endpoint.</p>


#### Request {#UsbHci.GetMaxTransferSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbHci.GetMaxTransferSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetRequestSize {#UsbHci.GetRequestSize}

<p>Returns the size needed for a |usb_request_t|, including private storage needed by the
HCI driver.</p>


#### Request {#UsbHci.GetRequestSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbHci.GetRequestSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### HubDeviceAdded {#UsbHci.HubDeviceAdded}

<p>Called by the USB hub driver when a new device is attached.</p>


#### Request {#UsbHci.HubDeviceAdded_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>


#### Response {#UsbHci.HubDeviceAdded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### HubDeviceRemoved {#UsbHci.HubDeviceRemoved}

<p>Called by the USB hub driver when a device has been removed.</p>


#### Request {#UsbHci.HubDeviceRemoved_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbHci.HubDeviceRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### HubDeviceReset {#UsbHci.HubDeviceReset}

<p>Called by the USB hub driver when a device has been reset.</p>


#### Request {#UsbHci.HubDeviceReset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbHci.HubDeviceReset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RequestQueue {#UsbHci.RequestQueue}

<p>Queues a USB request with the HCI driver.
The client must allocate sufficient space in the request object
by using the GetRequestSize() method.
Once the request is queued, the HCI driver owns it until the callback is invoked.</p>


#### Request {#UsbHci.RequestQueue_Request}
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


#### Response {#UsbHci.RequestQueue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ResetDevice {#UsbHci.ResetDevice}

<p>Resets the specified device.</p>


#### Request {#UsbHci.ResetDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hub_address</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbHci.ResetDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ResetEndpoint {#UsbHci.ResetEndpoint}

<p>Resets an endpoint on the specified device.</p>


#### Request {#UsbHci.ResetEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbHci.ResetEndpoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBusInterface {#UsbHci.SetBusInterface}

<p>Registers callbacks to the USB bus driver with the HCI driver.</p>


#### Request {#UsbHci.SetBusInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_intf</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.bus/'>fuchsia.hardware.usb.bus</a>/<a class='link' href='../fuchsia.hardware.usb.bus/#UsbBusInterface'>UsbBusInterface</a></code>
            </td>
        </tr></table>


#### Response {#UsbHci.SetBusInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













