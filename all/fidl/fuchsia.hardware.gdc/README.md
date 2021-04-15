[TOC]

# fuchsia.hardware.gdc


## **PROTOCOLS**

## Gdc {#Gdc}
*Defined in [fuchsia.hardware.gdc/gdc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.gdc/gdc.banjo;l=16)*


### InitTask {#fuchsia.hardware.gdc/Gdc.InitTask}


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
            <td><code>input_image_format</code></td>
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
            <td><code>config_vmos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#GdcConfigInfo'>GdcConfigInfo</a>&gt;</code>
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

### ProcessFrame {#fuchsia.hardware.gdc/Gdc.ProcessFrame}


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

### ReleaseFrame {#fuchsia.hardware.gdc/Gdc.ReleaseFrame}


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



### RemoveTask {#fuchsia.hardware.gdc/Gdc.RemoveTask}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>task_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetOutputResolution {#fuchsia.hardware.gdc/Gdc.SetOutputResolution}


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

### GdcConfigInfo {#GdcConfigInfo}
*Defined in [fuchsia.hardware.gdc/gdc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.gdc/gdc.banjo;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GdcConfigInfo.config_vmo">
            <td><code>config_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GdcConfigInfo.size">
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













