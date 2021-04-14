[TOC]

# fuchsia.hardware.ge2d


## **PROTOCOLS**

## Ge2d {#Ge2d}
*Defined in [fuchsia.hardware.ge2d/ge2d.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ge2d/ge2d.banjo;l=40)*


### InitTaskInPlaceWaterMark {#fuchsia.hardware.ge2d/Ge2d.InitTaskInPlaceWaterMark}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionInfo_2'>BufferCollectionInfo_2</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WaterMarkInfo'>WaterMarkInfo</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>image_format_table</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>image_format_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>frame_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelFrameCallback'>HwAccelFrameCallback</a></code>
            </td>
        </tr><tr>
            <td><code>res_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelResChangeCallback'>HwAccelResChangeCallback</a></code>
            </td>
        </tr><tr>
            <td><code>task_remove_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelRemoveTaskCallback'>HwAccelRemoveTaskCallback</a></code>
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
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### InitTaskResize {#fuchsia.hardware.ge2d/Ge2d.InitTaskResize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input_buffer_collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionInfo_2'>BufferCollectionInfo_2</a></code>
            </td>
        </tr><tr>
            <td><code>output_buffer_collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionInfo_2'>BufferCollectionInfo_2</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ResizeInfo'>ResizeInfo</a></code>
            </td>
        </tr><tr>
            <td><code>image_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a></code>
            </td>
        </tr><tr>
            <td><code>output_image_format_table</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>output_image_format_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>frame_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelFrameCallback'>HwAccelFrameCallback</a></code>
            </td>
        </tr><tr>
            <td><code>res_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelResChangeCallback'>HwAccelResChangeCallback</a></code>
            </td>
        </tr><tr>
            <td><code>task_remove_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelRemoveTaskCallback'>HwAccelRemoveTaskCallback</a></code>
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
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### InitTaskWaterMark {#fuchsia.hardware.ge2d/Ge2d.InitTaskWaterMark}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input_buffer_collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionInfo_2'>BufferCollectionInfo_2</a></code>
            </td>
        </tr><tr>
            <td><code>output_buffer_collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionInfo_2'>BufferCollectionInfo_2</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WaterMarkInfo'>WaterMarkInfo</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>image_format_table</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>image_format_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>frame_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelFrameCallback'>HwAccelFrameCallback</a></code>
            </td>
        </tr><tr>
            <td><code>res_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelResChangeCallback'>HwAccelResChangeCallback</a></code>
            </td>
        </tr><tr>
            <td><code>task_remove_callback</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camerahwaccel/'>fuchsia.hardware.camerahwaccel</a>/<a class='link' href='../fuchsia.hardware.camerahwaccel/#HwAccelRemoveTaskCallback'>HwAccelRemoveTaskCallback</a></code>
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
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ProcessFrame {#fuchsia.hardware.ge2d/Ge2d.ProcessFrame}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>input_buffer_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>capture_timestamp</code></td>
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

### ReleaseFrame {#fuchsia.hardware.ge2d/Ge2d.ReleaseFrame}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>buffer_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### RemoveTask {#fuchsia.hardware.ge2d/Ge2d.RemoveTask}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetCropRect {#fuchsia.hardware.ge2d/Ge2d.SetCropRect}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>crop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Rect'>Rect</a></code>
            </td>
        </tr></table>



### SetInputAndOutputResolution {#fuchsia.hardware.ge2d/Ge2d.SetInputAndOutputResolution}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>new_image_format_index</code></td>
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

### SetOutputResolution {#fuchsia.hardware.ge2d/Ge2d.SetOutputResolution}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>new_output_image_format_index</code></td>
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



## **STRUCTS**

### ResizeInfo {#ResizeInfo}
*Defined in [fuchsia.hardware.ge2d/ge2d.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ge2d/ge2d.banjo;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResizeInfo.crop">
            <td><code>crop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Rect'>Rect</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ResizeInfo.output_rotation">
            <td><code>output_rotation</code></td>
            <td>
                <code><a class='link' href='#Ge2dRotation'>Ge2dRotation</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WaterMarkInfo {#WaterMarkInfo}
*Defined in [fuchsia.hardware.ge2d/ge2d.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ge2d/ge2d.banjo;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WaterMarkInfo.loc_x">
            <td><code>loc_x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WaterMarkInfo.loc_y">
            <td><code>loc_y</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WaterMarkInfo.wm_image_format">
            <td><code>wm_image_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WaterMarkInfo.watermark_vmo">
            <td><code>watermark_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WaterMarkInfo.global_alpha">
            <td><code>global_alpha</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Ge2dRotation {#Ge2dRotation}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.ge2d/ge2d.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ge2d/ge2d.banjo;l=11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Ge2dRotation.ROTATION_0">
            <td><code>ROTATION_0</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Ge2dRotation.ROTATION_90">
            <td><code>ROTATION_90</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Ge2dRotation.ROTATION_180">
            <td><code>ROTATION_180</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Ge2dRotation.ROTATION_270">
            <td><code>ROTATION_270</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="Ge2dRotation.MAX">
            <td><code>MAX</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>











