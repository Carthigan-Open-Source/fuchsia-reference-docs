[TOC]

# fuchsia.hardware.amlogiccanvas


## **PROTOCOLS**

## AmlogicCanvas {#AmlogicCanvas}
*Defined in [fuchsia.hardware.amlogiccanvas/amlogic-canvas.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.amlogiccanvas/amlogic-canvas.banjo;l=24)*


### Config {#fuchsia.hardware.amlogiccanvas/AmlogicCanvas.Config}

<p>Configures a canvas.
Adds a framebuffer to the canvas lookup table.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#CanvasInfo'>CanvasInfo</a></code>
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
            <td><code>canvas_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### Free {#fuchsia.hardware.amlogiccanvas/AmlogicCanvas.Free}

<p>Frees up a canvas.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>canvas_idx</code></td>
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



## **STRUCTS**

### CanvasInfo {#CanvasInfo}
*Defined in [fuchsia.hardware.amlogiccanvas/amlogic-canvas.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.amlogiccanvas/amlogic-canvas.banjo;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CanvasInfo.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.stride_bytes">
            <td><code>stride_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.wrap">
            <td><code>wrap</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.blkmode">
            <td><code>blkmode</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.endianness">
            <td><code>endianness</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CanvasFlags {#CanvasFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.amlogiccanvas/amlogic-canvas.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.amlogiccanvas/amlogic-canvas.banjo;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CanvasFlags.READ">
            <td><code>READ</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="CanvasFlags.WRITE">
            <td><code>WRITE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











