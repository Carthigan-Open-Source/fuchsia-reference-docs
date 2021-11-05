<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.camerahwaccel



## **PROTOCOLS**

## HwAccelFrameCallback {#HwAccelFrameCallback}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=36)*



### FrameReady {#HwAccelFrameCallback.FrameReady}



#### Request {#HwAccelFrameCallback.FrameReady_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameAvailableInfo'>FrameAvailableInfo</a></code>
            </td>
        </tr></table>



## HwAccelRemoveTaskCallback {#HwAccelRemoveTaskCallback}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=58)*



### TaskRemoved {#HwAccelRemoveTaskCallback.TaskRemoved}



#### Request {#HwAccelRemoveTaskCallback.TaskRemoved_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#TaskRemoveStatus'>TaskRemoveStatus</a></code>
            </td>
        </tr></table>



## HwAccelResChangeCallback {#HwAccelResChangeCallback}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=48)*



### FrameResolutionChanged {#HwAccelResChangeCallback.FrameResolutionChanged}



#### Request {#HwAccelResChangeCallback.FrameResolutionChanged_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameAvailableInfo'>FrameAvailableInfo</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### FrameAvailableInfo  {#FrameAvailableInfo data-text="FrameAvailableInfo"}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=28)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameAvailableInfo.frame_status">
            <td><code>frame_status</code></td>
            <td>
                <code><a class='link' href='#FrameStatus'>FrameStatus</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameAvailableInfo.buffer_id">
            <td><code>buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameAvailableInfo.metadata">
            <td><code>metadata</code></td>
            <td>
                <code><a class='link' href='#FrameMetadata'>FrameMetadata</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FrameMetadata  {#FrameMetadata data-text="FrameMetadata"}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameMetadata.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.image_format_index">
            <td><code>image_format_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.input_buffer_index">
            <td><code>input_buffer_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.capture_timestamp">
            <td><code>capture_timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FrameStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FrameStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FrameStatus.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="FrameStatus.ERROR_FRAME">
            <td><code>ERROR_FRAME</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FrameStatus.ERROR_BUFFER_FULL">
            <td><code>ERROR_BUFFER_FULL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### TaskRemoveStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TaskRemoveStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TaskRemoveStatus.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="TaskRemoveStatus.ERROR_INVALID">
            <td><code>ERROR_INVALID</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>











