<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.camera



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.camera/camera.fidl;l=10)*



### GetChannel {#Device.GetChannel}

<p>Note: this method obtains a channel to the capture device which
communicates using a non-simple fidl interface.  Once the
system has been updated to support normal fidl protocols, this method
can be replaced with the protocol itself.
Additionally, while the camera stack is migrating from camera to
camera2, two methods are available, corresponding to the two
versions of the protocol.</p>


#### Request {#Device.GetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ch</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### GetChannel2 {#Device.GetChannel2}



#### Request {#Device.GetChannel2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server_end</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.camera2.hal/'>fuchsia.camera2.hal</a>/<a class='link' href='../fuchsia.camera2.hal/#Controller'>Controller</a>&gt;</code>
            </td>
        </tr></table>



### GetDebugChannel {#Device.GetDebugChannel}



#### Request {#Device.GetDebugChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server_end</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.camera2.debug/'>fuchsia.camera2.debug</a>/<a class='link' href='../fuchsia.camera2.debug/#Debug'>Debug</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### ColorVal  {#ColorVal data-text="ColorVal"}
*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera/camera.fidl;l=14)*

<p>Encodes R, Gr, B, Gb pixel values.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ColorVal.red">
            <td><code>red</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ColorVal.green_r">
            <td><code>green_r</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ColorVal.blue">
            <td><code>blue</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ColorVal.green_b">
            <td><code>green_b</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Dimensions  {#Dimensions data-text="Dimensions"}
*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera/camera.fidl;l=31)*

<p>Encodes a pair of width and height values.
For example, for use as a representation of frame resolution
where |x| is width and |y| is height.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Dimensions.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Dimensions.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FrameRate  {#FrameRate data-text="FrameRate"}
*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera/camera.fidl;l=23)*

<p>Encodes frame rate as separate a separate numerator and denominator.
Decoded via frames_per_sec_numerator / frames_per_sec_denominator.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameRate.frames_per_sec_numerator">
            <td><code>frames_per_sec_numerator</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameRate.frames_per_sec_denominator">
            <td><code>frames_per_sec_denominator</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MinMaxConstraints  {#MinMaxConstraints data-text="MinMaxConstraints"}
*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera/camera.fidl;l=38)*

<p>Encodes a pair of minimum and maximum values.
For example, for use as sensor constraints for exposure settings.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinMaxConstraints.min">
            <td><code>min</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MinMaxConstraints.max">
            <td><code>max</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Rect  {#Rect data-text="Rect"}
*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera/camera.fidl;l=44)*

<p>Encodes information to represent a rectangle on a grid.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rect.x">
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rect.y">
            <td><code>y</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rect.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rect.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BayerPattern [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BayerPattern}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camera/camera.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera/camera.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BayerPattern.RGGB">
            <td><code>RGGB</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BayerPattern.GRBG">
            <td><code>GRBG</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="BayerPattern.GBRG">
            <td><code>GBRG</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="BayerPattern.BGGR">
            <td><code>BGGR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>











