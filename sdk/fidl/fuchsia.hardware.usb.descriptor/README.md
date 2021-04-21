[TOC]

# fuchsia.hardware.usb.descriptor




## **STRUCTS**

### UsbDeviceDescriptor {#UsbDeviceDescriptor}
*Defined in [fuchsia.hardware.usb.descriptor/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.banjo;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbDeviceDescriptor.bLength">
            <td><code>bLength</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bDescriptorType">
            <td><code>bDescriptorType</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bcdUsb">
            <td><code>bcdUsb</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bDeviceClass">
            <td><code>bDeviceClass</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bDeviceSubClass">
            <td><code>bDeviceSubClass</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bDeviceProtocol">
            <td><code>bDeviceProtocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bMaxPacketSize0">
            <td><code>bMaxPacketSize0</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.idVendor">
            <td><code>idVendor</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.idProduct">
            <td><code>idProduct</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bcdDevice">
            <td><code>bcdDevice</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.iManufacturer">
            <td><code>iManufacturer</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.iProduct">
            <td><code>iProduct</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.iSerialNumber">
            <td><code>iSerialNumber</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbDeviceDescriptor.bNumConfigurations">
            <td><code>bNumConfigurations</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbEndpointDescriptor {#UsbEndpointDescriptor}
*Defined in [fuchsia.hardware.usb.descriptor/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.banjo;l=53)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbEndpointDescriptor.bLength">
            <td><code>bLength</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.bDescriptorType">
            <td><code>bDescriptorType</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.bEndpointAddress">
            <td><code>bEndpointAddress</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.bmAttributes">
            <td><code>bmAttributes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.wMaxPacketSize">
            <td><code>wMaxPacketSize</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbEndpointDescriptor.bInterval">
            <td><code>bInterval</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbInterfaceDescriptor {#UsbInterfaceDescriptor}
*Defined in [fuchsia.hardware.usb.descriptor/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.banjo;l=63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbInterfaceDescriptor.bLength">
            <td><code>bLength</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bDescriptorType">
            <td><code>bDescriptorType</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bInterfaceNumber">
            <td><code>bInterfaceNumber</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bAlternateSetting">
            <td><code>bAlternateSetting</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bNumEndpoints">
            <td><code>bNumEndpoints</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bInterfaceClass">
            <td><code>bInterfaceClass</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bInterfaceSubClass">
            <td><code>bInterfaceSubClass</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.bInterfaceProtocol">
            <td><code>bInterfaceProtocol</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbInterfaceDescriptor.iInterface">
            <td><code>iInterface</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbSetup {#UsbSetup}
*Defined in [fuchsia.hardware.usb.descriptor/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.banjo;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbSetup.bmRequestType">
            <td><code>bmRequestType</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSetup.bRequest">
            <td><code>bRequest</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSetup.wValue">
            <td><code>wValue</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSetup.wIndex">
            <td><code>wIndex</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSetup.wLength">
            <td><code>wLength</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbSsEpCompDescriptor {#UsbSsEpCompDescriptor}
*Defined in [fuchsia.hardware.usb.descriptor/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.banjo;l=44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbSsEpCompDescriptor.bLength">
            <td><code>bLength</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.bDescriptorType">
            <td><code>bDescriptorType</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.bMaxBurst">
            <td><code>bMaxBurst</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.bmAttributes">
            <td><code>bmAttributes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="UsbSsEpCompDescriptor.wBytesPerInterval">
            <td><code>wBytesPerInterval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### UsbSpeed {#UsbSpeed}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.descriptor/usb.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.descriptor/usb.banjo;l=8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UsbSpeed.undefined">
            <td><code>undefined</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="UsbSpeed.full">
            <td><code>full</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="UsbSpeed.low">
            <td><code>low</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="UsbSpeed.high">
            <td><code>high</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="UsbSpeed.super">
            <td><code>super</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>











