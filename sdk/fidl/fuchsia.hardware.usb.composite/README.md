[TOC]

# fuchsia.hardware.usb.composite


## **PROTOCOLS**

## UsbComposite {#UsbComposite}
*Defined in [fuchsia.hardware.usb.composite/usb-composite.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.usb.composite/usb-composite.banjo;l=11)*


### ClaimInterface {#fuchsia.hardware.usb.composite/UsbComposite.ClaimInterface}

<p>Marks the interface as claimed and appends the interface descriptor to the
interface's existing descriptors.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbInterfaceDescriptor'>UsbInterfaceDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>length</code></td>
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

### GetAdditionalDescriptorLength {#fuchsia.hardware.usb.composite/UsbComposite.GetAdditionalDescriptorLength}

<p>Returns the length of the additional descriptor list.</p>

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

### GetAdditionalDescriptorList {#fuchsia.hardware.usb.composite/UsbComposite.GetAdditionalDescriptorList}

<p>Returns the USB descriptors following the interface's existing descriptors.</p>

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
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













