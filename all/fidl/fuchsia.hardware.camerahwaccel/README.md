[TOC]

# fuchsia.hardware.camerahwaccel


## **PROTOCOLS**

## HwAccelFrameCallback {#HwAccelFrameCallback}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=36)*


### FrameReady {#fuchsia.hardware.camerahwaccel/HwAccelFrameCallback.FrameReady}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameAvailableInfo'>FrameAvailableInfo</a></code>
            </td>
        </tr></table>



## HwAccelRemoveTaskCallback {#HwAccelRemoveTaskCallback}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=52)*


### TaskRemoved {#fuchsia.hardware.camerahwaccel/HwAccelRemoveTaskCallback.TaskRemoved}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#TaskRemoveStatus'>TaskRemoveStatus</a></code>
            </td>
        </tr></table>



## HwAccelResChangeCallback {#HwAccelResChangeCallback}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=45)*


### FrameResolutionChanged {#fuchsia.hardware.camerahwaccel/HwAccelResChangeCallback.FrameResolutionChanged}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameAvailableInfo'>FrameAvailableInfo</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### FrameAvailableInfo {#FrameAvailableInfo}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameAvailableInfo.frame_status">
            <td><code>frame_status</code></td>
            <td>
                <code><a class='link' href='#FrameStatus'>FrameStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FrameAvailableInfo.buffer_id">
            <td><code>buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FrameAvailableInfo.metadata">
            <td><code>metadata</code></td>
            <td>
                <code><a class='link' href='#FrameMetadata'>FrameMetadata</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FrameMetadata {#FrameMetadata}
*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameMetadata.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.image_format_index">
            <td><code>image_format_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.input_buffer_index">
            <td><code>input_buffer_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.capture_timestamp">
            <td><code>capture_timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FrameStatus {#FrameStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FrameStatus.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="FrameStatus.ERROR_FRAME">
            <td><code>ERROR_FRAME</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="FrameStatus.ERROR_BUFFER_FULL">
            <td><code>ERROR_BUFFER_FULL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### TaskRemoveStatus {#TaskRemoveStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camerahwaccel/camerahwaccel.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.camerahwaccel/camerahwaccel.banjo;l=13)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TaskRemoveStatus.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="TaskRemoveStatus.ERROR_INVALID">
            <td><code>ERROR_INVALID</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>











