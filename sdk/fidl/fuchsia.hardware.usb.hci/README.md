[TOC]

# fuchsia.hardware.usb.hci


## **PROTOCOLS**

## UsbHci {#UsbHci}
*Defined in [fuchsia.hardware.usb.hci/usb-hci.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.hci/usb-hci.banjo;l=14)*


### CancelAll {#fuchsia.hardware.usb.hci/UsbHci.CancelAll}

<p>Cancels all transactions currently queued on the specified endpoint.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureHub {#fuchsia.hardware.usb.hci/UsbHci.ConfigureHub}

<p>Used by the USB hub driver to configure a newly enumerated USB hub.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableEndpoint {#fuchsia.hardware.usb.hci/UsbHci.EnableEndpoint}

<p>Enables or disables an endpoint using parameters derived from |ep_desc|.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetCurrentFrame {#fuchsia.hardware.usb.hci/UsbHci.GetCurrentFrame}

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

### GetMaxDeviceCount {#fuchsia.hardware.usb.hci/UsbHci.GetMaxDeviceCount}

<p>Returns the maximum number of USB devices that might be connected to the controller.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetMaxTransferSize {#fuchsia.hardware.usb.hci/UsbHci.GetMaxTransferSize}

<p>Returns the maximum size of a packet that can be queued on the specified endpoint.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetRequestSize {#fuchsia.hardware.usb.hci/UsbHci.GetRequestSize}

<p>Returns the size needed for a |usb_request_t|, including private storage needed by the
HCI driver.</p>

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

### HubDeviceAdded {#fuchsia.hardware.usb.hci/UsbHci.HubDeviceAdded}

<p>Used by the USB hub driver to notify the HCI driver when a new device is attached.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### HubDeviceRemoved {#fuchsia.hardware.usb.hci/UsbHci.HubDeviceRemoved}

<p>Used by the USB hub driver to notify the HCI driver when a device has been removed.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### HubDeviceReset {#fuchsia.hardware.usb.hci/UsbHci.HubDeviceReset}

<p>Used by the USB hub driver to notify the HCI driver when a device has been reset.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RequestQueue {#fuchsia.hardware.usb.hci/UsbHci.RequestQueue}

<p>Queues a USB request with the HCI driver.</p>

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

### ResetDevice {#fuchsia.hardware.usb.hci/UsbHci.ResetDevice}

<p>Resets the specified device.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ResetEndpoint {#fuchsia.hardware.usb.hci/UsbHci.ResetEndpoint}

<p>Resets an endpoint on the specified device.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBusInterface {#fuchsia.hardware.usb.hci/UsbHci.SetBusInterface}

<p>Registers callbacks to the USB bus driver with the HCI driver.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_intf</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.bus/'>fuchsia.hardware.usb.bus</a>/<a class='link' href='../fuchsia.hardware.usb.bus/#UsbBusInterface'>UsbBusInterface</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













