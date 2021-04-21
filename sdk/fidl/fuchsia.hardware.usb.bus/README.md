[TOC]

# fuchsia.hardware.usb.bus


## **PROTOCOLS**

## UsbBus {#UsbBus}
*Defined in [fuchsia.hardware.usb.bus/usb-bus.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.bus/usb-bus.banjo;l=16)*


### ConfigureHub {#fuchsia.hardware.usb.bus/UsbBus.ConfigureHub}

<p>Configures a new hub based on its USB hub descriptor.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DeviceAdded {#fuchsia.hardware.usb.bus/UsbBus.DeviceAdded}

<p>Informs the USB bus that a new device has been added.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DeviceRemoved {#fuchsia.hardware.usb.bus/UsbBus.DeviceRemoved}

<p>Informs the USB bus that a device has been removed.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetHubInterface {#fuchsia.hardware.usb.bus/UsbBus.SetHubInterface}

<p>Used by USB hub driver to register its USB hub protocol with the USB bus driver.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## UsbBusInterface {#UsbBusInterface}
*Defined in [fuchsia.hardware.usb.bus/usb-bus.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.bus/usb-bus.banjo;l=31)*

<p>Interface for use by the HCI controller to use to notify when devices are added and removed.</p>

### AddDevice {#fuchsia.hardware.usb.bus/UsbBusInterface.AddDevice}

<p>Notifies the USB bus driver that a new device has been added.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ReinitializeDevice {#fuchsia.hardware.usb.bus/UsbBusInterface.ReinitializeDevice}

<p>Used by the HCI controller to reinitialize a device after it has been reset.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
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

### RemoveDevice {#fuchsia.hardware.usb.bus/UsbBusInterface.RemoveDevice}

<p>Notifies the USB bus driver that a device has been removed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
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

### ResetPort {#fuchsia.hardware.usb.bus/UsbBusInterface.ResetPort}

<p>Used by the HCI controller to reset a port on a USB hub.</p>

#### Request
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













## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsbSpeed">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.bus/usb-bus.banjo;l=11">UsbSpeed</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr></table>

