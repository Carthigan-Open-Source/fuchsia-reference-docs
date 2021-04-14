[TOC]

# fuchsia.hardware.isp


## **PROTOCOLS**

## Isp {#Isp}
*Defined in [fuchsia.hardware.isp/isp.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.isp/isp.banjo;l=42)*


### CreateOutputStream {#fuchsia.hardware.isp/Isp.CreateOutputStream}


#### Request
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


#### Response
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

### SetFrameRateRange {#fuchsia.hardware.isp/Isp.SetFrameRateRange}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTestPattern {#fuchsia.hardware.isp/Isp.SetTestPattern}

<p>Changes the vendor-defined test pattern mode and sets any associated data.
|mode|  The test pattern to use. A value of 0 disables it.
|data|  Data associated with the mode, if applicable.
Returns ZX_OK if the mode was successfully applied.
Returns ZX_ERR_INVALID_ARGS if |mode| is invalid
or if |data| is invalid for the given |mode|.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## IspStreamShutdownCallback {#IspStreamShutdownCallback}
*Defined in [fuchsia.hardware.isp/isp.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.isp/isp.banjo;l=20)*


### ShutdownComplete {#fuchsia.hardware.isp/IspStreamShutdownCallback.ShutdownComplete}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## OutputStream {#OutputStream}
*Defined in [fuchsia.hardware.isp/isp.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.isp/isp.banjo;l=26)*


### ReleaseFrame {#fuchsia.hardware.isp/OutputStream.ReleaseFrame}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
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

### Shutdown {#fuchsia.hardware.isp/OutputStream.Shutdown}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>shutdown_callback</code></td>
            <td>
                <code><a class='link' href='#IspStreamShutdownCallback'>IspStreamShutdownCallback</a></code>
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

### Start {#fuchsia.hardware.isp/OutputStream.Start}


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
        </tr></table>

### Stop {#fuchsia.hardware.isp/OutputStream.Stop}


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
        </tr></table>



## **STRUCTS**



## **ENUMS**

### StreamType {#StreamType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.isp/isp.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.isp/isp.banjo;l=12)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamType.INVALID">
            <td><code>INVALID</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="StreamType.FULL_RESOLUTION">
            <td><code>FULL_RESOLUTION</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="StreamType.DOWNSCALED">
            <td><code>DOWNSCALED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="StreamType.SCALAR">
            <td><code>SCALAR</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>











