<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.dci



## **PROTOCOLS**

## UsbDci {#UsbDci}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.dci/usb-dci.fidl;l=12)*



### CancelAll {#UsbDci.CancelAll}

<p>Cancels all transactions currently queued on the specified endpoint.</p>


#### Request {#UsbDci.CancelAll_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbDci.CancelAll_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigEp {#UsbDci.ConfigEp}

<p>Configures an endpoint based on provided descriptors.</p>


#### Request {#UsbDci.ConfigEp_Request}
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


#### Response {#UsbDci.ConfigEp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DisableEp {#UsbDci.DisableEp}

<p>Disables the specified endpoint.</p>


#### Request {#UsbDci.DisableEp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbDci.DisableEp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EpClearStall {#UsbDci.EpClearStall}

<p>Clears a stall condition for the specified endpoint.</p>


#### Request {#UsbDci.EpClearStall_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbDci.EpClearStall_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EpSetStall {#UsbDci.EpSetStall}

<p>Stalls the specified endpoint.</p>


#### Request {#UsbDci.EpSetStall_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#UsbDci.EpSetStall_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetRequestSize {#UsbDci.GetRequestSize}

<p>Returns the size needed for a |usb_request_t|, including private storage needed by the
HCI driver.</p>


#### Request {#UsbDci.GetRequestSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#UsbDci.GetRequestSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### RequestQueue {#UsbDci.RequestQueue}

<p>Queues a USB request with the DCI driver.</p>


#### Request {#UsbDci.RequestQueue_Request}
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


#### Response {#UsbDci.RequestQueue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetInterface {#UsbDci.SetInterface}

<p>Registers callback interface with the DCI driver.</p>


#### Request {#UsbDci.SetInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface'>UsbDciInterface</a></code>
            </td>
        </tr></table>


#### Response {#UsbDci.SetInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## UsbDciInterface {#UsbDciInterface}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.dci/usb-dci.fidl;l=67)*

<p>Interface for use by the DCI controller to call into the USB peripheral driver.</p>


### Control {#UsbDciInterface.Control}

<p>Callback for handling ep0 control requests.</p>


#### Request {#UsbDciInterface.Control_Request}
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


#### Response {#UsbDciInterface.Control_Response}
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

### SetConnected {#UsbDciInterface.SetConnected}

<p>Notifies change in USB connected state.</p>


#### Request {#UsbDciInterface.SetConnected_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#UsbDciInterface.SetConnected_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetSpeed {#UsbDciInterface.SetSpeed}

<p>Notifies current USB speed..</p>


#### Request {#UsbDciInterface.SetSpeed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>


#### Response {#UsbDciInterface.SetSpeed_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













