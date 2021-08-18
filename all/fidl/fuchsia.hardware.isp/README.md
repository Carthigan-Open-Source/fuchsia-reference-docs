<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.isp



## **PROTOCOLS**

## Isp {#Isp}
*Defined in [fuchsia.hardware.isp/isp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.isp/isp.fidl;l=58)*



### CreateOutputStream {#Isp.CreateOutputStream}



#### Request {#Isp.CreateOutputStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionInfo_2'>BufferCollectionInfo_2</a></code>
            </td>
        </tr><tr>
            <td><code>image_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a></code>
            </td>
        </tr><tr>
            <td><code>rate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#FrameRate'>FrameRate</a></code>
            </td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#StreamType'>StreamType</a></code>
            </td>
        </tr><tr>
            <td><code>frame_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelFrameCallback'>HwAccelFrameCallback</a></code>
            </td>
        </tr></table>


#### Response {#Isp.CreateOutputStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#OutputStream'>OutputStream</a></code>
            </td>
        </tr></table>

### SetDefaultSensorMode {#Isp.SetDefaultSensorMode}

<p>Sets the ISP driver's idea of default sensor mode.</p>


#### Request {#Isp.SetDefaultSensorMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Isp.SetDefaultSensorMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetFrameRateRange {#Isp.SetFrameRateRange}



#### Request {#Isp.SetFrameRateRange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_frame_rate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#FrameRate'>FrameRate</a></code>
            </td>
        </tr><tr>
            <td><code>max_frame_rate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#FrameRate'>FrameRate</a></code>
            </td>
        </tr></table>


#### Response {#Isp.SetFrameRateRange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTestPattern {#Isp.SetTestPattern}

<p>Changes the vendor-defined test pattern mode and sets any associated data.
|mode|  The test pattern to use. A value of 0 disables it.
|data|  Data associated with the mode, if applicable.
Returns ZX_OK if the mode was successfully applied.
Returns ZX_ERR_INVALID_ARGS if |mode| is invalid
or if |data| is invalid for the given |mode|.</p>


#### Request {#Isp.SetTestPattern_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Isp.SetTestPattern_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## IspStreamShutdownCallback {#IspStreamShutdownCallback}
*Defined in [fuchsia.hardware.isp/isp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.isp/isp.fidl;l=20)*



### ShutdownComplete {#IspStreamShutdownCallback.ShutdownComplete}



#### Request {#IspStreamShutdownCallback.ShutdownComplete_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## OutputStream {#OutputStream}
*Defined in [fuchsia.hardware.isp/isp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.isp/isp.fidl;l=29)*



### ReleaseFrame {#OutputStream.ReleaseFrame}



#### Request {#OutputStream.ReleaseFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#OutputStream.ReleaseFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Shutdown {#OutputStream.Shutdown}



#### Request {#OutputStream.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>shutdown_callback</code></td>
            <td>
                <code><a class='link' href='#IspStreamShutdownCallback'>IspStreamShutdownCallback</a></code>
            </td>
        </tr></table>


#### Response {#OutputStream.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#OutputStream.Start}



#### Request {#OutputStream.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#OutputStream.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#OutputStream.Stop}



#### Request {#OutputStream.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#OutputStream.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### StreamType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StreamType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.isp/isp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.isp/isp.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamType.INVALID">
            <td><code>INVALID</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="StreamType.FULL_RESOLUTION">
            <td><code>FULL_RESOLUTION</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StreamType.DOWNSCALED">
            <td><code>DOWNSCALED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StreamType.SCALAR">
            <td><code>SCALAR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>











