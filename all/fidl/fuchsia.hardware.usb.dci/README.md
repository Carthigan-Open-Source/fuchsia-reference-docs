[TOC]

# fuchsia.hardware.usb.dci


## **PROTOCOLS**

## UsbDci {#UsbDci}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.dci/usb-dci.banjo;l=12)*


### CancelAll {#fuchsia.hardware.usb.dci/UsbDci.CancelAll}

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

### ConfigEp {#fuchsia.hardware.usb.dci/UsbDci.ConfigEp}

<p>Configures an endpoint based on provided descriptors.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DisableEp {#fuchsia.hardware.usb.dci/UsbDci.DisableEp}

<p>Disables the specified endpoint.</p>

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

### EpClearStall {#fuchsia.hardware.usb.dci/UsbDci.EpClearStall}

<p>Clears a stall condition for the specified endpoint.</p>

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

### EpSetStall {#fuchsia.hardware.usb.dci/UsbDci.EpSetStall}

<p>Stalls the specified endpoint.</p>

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

### GetRequestSize {#fuchsia.hardware.usb.dci/UsbDci.GetRequestSize}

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

### RequestQueue {#fuchsia.hardware.usb.dci/UsbDci.RequestQueue}

<p>Queues a USB request with the DCI driver.</p>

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

### SetInterface {#fuchsia.hardware.usb.dci/UsbDci.SetInterface}

<p>Registers callback interface with the DCI driver.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface'>UsbDciInterface</a></code>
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

## UsbDciInterface {#UsbDciInterface}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.dci/usb-dci.banjo;l=36)*

<p>Interface for use by the DCI controller to call into the USB peripheral driver.</p>

### Control {#fuchsia.hardware.usb.dci/UsbDciInterface.Control}

<p>Callback for handling ep0 control requests.</p>

#### Request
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

### SetConnected {#fuchsia.hardware.usb.dci/UsbDciInterface.SetConnected}

<p>Notifies change in USB connected state.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetSpeed {#fuchsia.hardware.usb.dci/UsbDciInterface.SetSpeed}

<p>Notifies current USB speed..</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













