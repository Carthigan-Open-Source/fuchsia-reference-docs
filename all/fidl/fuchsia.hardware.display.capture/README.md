[TOC]

# fuchsia.hardware.display.capture


## **PROTOCOLS**

## DisplayCaptureImpl {#DisplayCaptureImpl}
*Defined in [fuchsia.hardware.display.capture/display-capture.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.display.capture/display-capture.banjo;l=17)*


### ImportImageForCapture {#fuchsia.hardware.display.capture/DisplayCaptureImpl.ImportImageForCapture}

<p>Import BufferCollection backed VMO pointed to by index.
Importing the VMO usually involves pinning the VMO and updating display
controller hardware registers with the physical address of the VMO to be
used for capture. Returns out_capture_handle which maps to the allocated
resource</p>

#### Request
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


#### Response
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

### IsCaptureCompleted {#fuchsia.hardware.display.capture/DisplayCaptureImpl.IsCaptureCompleted}

<p>Returns true if capture is completed. False otherwise.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReleaseCapture {#fuchsia.hardware.display.capture/DisplayCaptureImpl.ReleaseCapture}

<p>Releases resources allocated by capture_handle.
Releasing resources from an active capture is not allowed and will cause
unexpected behavior.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>capture_handle</code></td>
            <td>
                <code>uint64</code>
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

### SetDisplayCaptureInterface {#fuchsia.hardware.display.capture/DisplayCaptureImpl.SetDisplayCaptureInterface}

<p>The function will only be called once, and it will be called before any other
functions are called.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#DisplayCaptureInterface'>DisplayCaptureInterface</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartCapture {#fuchsia.hardware.display.capture/DisplayCaptureImpl.StartCapture}

<p>Starts capture into the resource mapped by capture_handle (non-blocking)
Only one active capture is allowed at a time.
A valid image must be displayed during capture. Otherwise unexpected hardware
behavior might occur.
Drivers should not leave display hardware in this unexpected state.
Drivers are expected to stop and/or abort capture if no valid
image is being displayed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>capture_handle</code></td>
            <td>
                <code>uint64</code>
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

## DisplayCaptureInterface {#DisplayCaptureInterface}
*Defined in [fuchsia.hardware.display.capture/display-capture.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.display.capture/display-capture.banjo;l=12)*


### OnCaptureComplete {#fuchsia.hardware.display.capture/DisplayCaptureInterface.OnCaptureComplete}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ZxUnownedHandle">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.display.capture/display-capture.banjo;l=9">ZxUnownedHandle</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr></table>

