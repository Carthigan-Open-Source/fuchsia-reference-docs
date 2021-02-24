[TOC]

# fuchsia.hardware.usb.peripheral.block


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.peripheral.block/usb-peripheral-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.usb.peripheral.block/usb-peripheral-block.fidl;l=13)*

<p>Represents a simulated USB block device whose cache can be controlled.
This allows for integration testing of USB mass storage devices
both with and without caches.</p>

### DisableWritebackCache {#fuchsia.hardware.usb.peripheral.block/Device.DisableWritebackCache}

<p>Disables writeback caching. This requires the device to be disconnected at the time
of the call. Calling it when the device is connected will result in undefined behavior.
Disabling this cache will cause any writes to be written immediately to non-volatile storage
before returning to the caller.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableWritebackCache {#fuchsia.hardware.usb.peripheral.block/Device.EnableWritebackCache}

<p>Enables writeback caching. This requires the device
to be disconnected at the time of the call. Calling it when the device is connected
will result in undefined behavior.
All writes will be buffered until a BLOCK_OP_FLUSH is received.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetWritebackCacheReported {#fuchsia.hardware.usb.peripheral.block/Device.SetWritebackCacheReported}

<p>Sets writeback cache reporting behavior. This requires the device
to be disconnected at the time of the call. Calling it when the device is connected
will result in undefined behavior.
If report is set to true, the device will report its cache capability correctly to the
host. If set to false, the writeback caching capabilities will NOT be reported.
This can be used to test host drivers to ensure that they respond properly
when the device does not report its caching capabilities.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>report</code></td>
            <td>
                <code>bool</code>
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



## **STRUCTS**













