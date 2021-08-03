<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.bus



## **PROTOCOLS**

## UsbBus {#UsbBus}
*Defined in [fuchsia.hardware.usb.bus/usb-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.bus/usb-bus.fidl;l=17)*



### ConfigureHub {#UsbBus.ConfigureHub}

<p>Configures a new hub based on its USB hub descriptor.</p>


#### Request {#UsbBus.ConfigureHub_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hub_device</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='#UsbSpeed'>UsbSpeed</a></code>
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


#### Response {#UsbBus.ConfigureHub_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DeviceAdded {#UsbBus.DeviceAdded}

<p>Informs the USB bus that a new device has been added.</p>


#### Request {#UsbBus.DeviceAdded_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hub_device</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>


#### Response {#UsbBus.DeviceAdded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DeviceRemoved {#UsbBus.DeviceRemoved}

<p>Informs the USB bus that a device has been removed.</p>


#### Request {#UsbBus.DeviceRemoved_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hub_device</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbBus.DeviceRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RequestQueue {#UsbBus.RequestQueue}

<p>Queues a USB request with the host stack.</p>


#### Request {#UsbBus.RequestQueue_Request}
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


#### Response {#UsbBus.RequestQueue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetHubInterface {#UsbBus.SetHubInterface}

<p>Used by USB hub driver to register its USB hub protocol with the USB bus driver.</p>


#### Request {#UsbBus.SetHubInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>usb_device</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>hub</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.hub/'>fuchsia.hardware.usb.hub</a>/<a class='link' href='../fuchsia.hardware.usb.hub/#UsbHubInterface'>UsbHubInterface</a></code>
            </td>
        </tr></table>


#### Response {#UsbBus.SetHubInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## UsbBusInterface {#UsbBusInterface}
*Defined in [fuchsia.hardware.usb.bus/usb-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.bus/usb-bus.fidl;l=65)*

<p>Interface for use by the HCI controller to use to notify when devices are added and removed.</p>


### AddDevice {#UsbBusInterface.AddDevice}

<p>Notifies the USB bus driver that a new device has been added.</p>


#### Request {#UsbBusInterface.AddDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>hub_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr></table>


#### Response {#UsbBusInterface.AddDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ReinitializeDevice {#UsbBusInterface.ReinitializeDevice}

<p>Used by the HCI controller to reinitialize a device after it has been reset.</p>


#### Request {#UsbBusInterface.ReinitializeDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbBusInterface.ReinitializeDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RemoveDevice {#UsbBusInterface.RemoveDevice}

<p>Notifies the USB bus driver that a device has been removed.</p>


#### Request {#UsbBusInterface.RemoveDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#UsbBusInterface.RemoveDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ResetPort {#UsbBusInterface.ResetPort}

<p>Used by the HCI controller to reset a port on a USB hub.</p>


#### Request {#UsbBusInterface.ResetPort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hub_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>enumerating</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#UsbBusInterface.ResetPort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsbSpeed">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.bus/usb-bus.fidl;l=11">UsbSpeed</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr></table>

