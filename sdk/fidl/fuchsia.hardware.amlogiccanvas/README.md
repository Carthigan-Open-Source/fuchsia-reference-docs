<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.amlogiccanvas



## **PROTOCOLS**

## AmlogicCanvas {#AmlogicCanvas}
*Defined in [fuchsia.hardware.amlogiccanvas/amlogic-canvas.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.amlogiccanvas/amlogic-canvas.fidl;l=24)*



### Config {#AmlogicCanvas.Config}

<p>Configures a canvas.
Adds a framebuffer to the canvas lookup table.</p>


#### Request {#AmlogicCanvas.Config_Request}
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


#### Response {#AmlogicCanvas.Config_Response}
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

### Free {#AmlogicCanvas.Free}

<p>Frees up a canvas.</p>


#### Request {#AmlogicCanvas.Free_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>canvas_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#AmlogicCanvas.Free_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CanvasInfo  {#CanvasInfo data-text="CanvasInfo"}
*Defined in [fuchsia.hardware.amlogiccanvas/amlogic-canvas.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.amlogiccanvas/amlogic-canvas.fidl;l=13)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CanvasInfo.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.stride_bytes">
            <td><code>stride_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.wrap">
            <td><code>wrap</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.blkmode">
            <td><code>blkmode</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.endianness">
            <td><code>endianness</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CanvasInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CanvasFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CanvasFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.amlogiccanvas/amlogic-canvas.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.amlogiccanvas/amlogic-canvas.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CanvasFlags.READ">
            <td><code>READ</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="CanvasFlags.WRITE">
            <td><code>WRITE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>











