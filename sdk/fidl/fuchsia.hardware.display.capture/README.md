<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.display.capture



## **PROTOCOLS**

## DisplayCaptureImpl {#DisplayCaptureImpl}
*Defined in [fuchsia.hardware.display.capture/display-capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.capture/display-capture.fidl;l=18)*



### ImportImageForCapture {#DisplayCaptureImpl.ImportImageForCapture}

<p>Import BufferCollection backed VMO pointed to by index.
Importing the VMO usually involves pinning the VMO and updating display
controller hardware registers with the physical address of the VMO to be
used for capture. Returns out_capture_handle which maps to the allocated
resource</p>


#### Request {#DisplayCaptureImpl.ImportImageForCapture_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#ZxUnownedHandle'>ZxUnownedHandle</a></code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DisplayCaptureImpl.ImportImageForCapture_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>capture_handle</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### IsCaptureCompleted {#DisplayCaptureImpl.IsCaptureCompleted}

<p>Returns true if capture is completed. False otherwise.</p>


#### Request {#DisplayCaptureImpl.IsCaptureCompleted_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DisplayCaptureImpl.IsCaptureCompleted_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReleaseCapture {#DisplayCaptureImpl.ReleaseCapture}

<p>Releases resources allocated by capture_handle.
Releasing resources from an active capture is not allowed and will cause
unexpected behavior.</p>


#### Request {#DisplayCaptureImpl.ReleaseCapture_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>capture_handle</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#DisplayCaptureImpl.ReleaseCapture_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetDisplayCaptureInterface {#DisplayCaptureImpl.SetDisplayCaptureInterface}

<p>The function will only be called once, and it will be called before any other
functions are called.</p>


#### Request {#DisplayCaptureImpl.SetDisplayCaptureInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#DisplayCaptureInterface'>DisplayCaptureInterface</a></code>
            </td>
        </tr></table>


#### Response {#DisplayCaptureImpl.SetDisplayCaptureInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartCapture {#DisplayCaptureImpl.StartCapture}

<p>Starts capture into the resource mapped by capture_handle (non-blocking)
Only one active capture is allowed at a time.
A valid image must be displayed during capture. Otherwise unexpected hardware
behavior might occur.
Drivers should not leave display hardware in this unexpected state.
Drivers are expected to stop and/or abort capture if no valid
image is being displayed.</p>


#### Request {#DisplayCaptureImpl.StartCapture_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>capture_handle</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#DisplayCaptureImpl.StartCapture_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DisplayCaptureInterface {#DisplayCaptureInterface}
*Defined in [fuchsia.hardware.display.capture/display-capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.capture/display-capture.fidl;l=12)*



### OnCaptureComplete {#DisplayCaptureInterface.OnCaptureComplete}



#### Request {#DisplayCaptureInterface.OnCaptureComplete_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DisplayCaptureInterface.OnCaptureComplete_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ZxUnownedHandle">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.capture/display-capture.fidl;l=8">ZxUnownedHandle</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr></table>

