<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.camera.test.virtualcamera



## **PROTOCOLS**

## VirtualCameraDevice {#VirtualCameraDevice}
*Defined in [fuchsia.camera.test.virtualcamera/virtual_camera.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/virtual_camera/virtual_camera.test.fidl;l=21)*

<p>This interface provides a way for test clients to set up fake streams
using the 'virtual' camera.</p>


### AddStreamConfig {#VirtualCameraDevice.AddStreamConfig}



#### Request {#VirtualCameraDevice.AddStreamConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#StreamConfig'>StreamConfig</a></code>
            </td>
        </tr></table>



### AddToDeviceWatcher {#VirtualCameraDevice.AddToDeviceWatcher}



#### Request {#VirtualCameraDevice.AddToDeviceWatcher_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#VirtualCameraDevice.AddToDeviceWatcher_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#VirtualCameraDevice_AddToDeviceWatcher_Result'>VirtualCameraDevice_AddToDeviceWatcher_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### VirtualCameraDevice_AddToDeviceWatcher_Response  {#VirtualCameraDevice_AddToDeviceWatcher_Response data-text="VirtualCameraDevice_AddToDeviceWatcher_Response"}
*Defined in [fuchsia.camera.test.virtualcamera/virtual_camera.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/virtual_camera/virtual_camera.test.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.camera.test.virtualcamera/virtual_camera.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/virtual_camera/virtual_camera.test.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.ALREADY_ADDED_TO_DEVICE_WATCHER">
            <td><code>ALREADY_ADDED_TO_DEVICE_WATCHER</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### StreamConfig  {#StreamConfig data-text="StreamConfig"}


*Defined in [fuchsia.camera.test.virtualcamera/virtual_camera.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/virtual_camera/virtual_camera.test.fidl;l=13)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="StreamConfig.width">
            <td>1</td>
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="StreamConfig.height">
            <td>2</td>
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### VirtualCameraDevice_AddToDeviceWatcher_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#VirtualCameraDevice_AddToDeviceWatcher_Result data-text="VirtualCameraDevice_AddToDeviceWatcher_Result"}
*Defined in [fuchsia.camera.test.virtualcamera/virtual_camera.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/virtual_camera/virtual_camera.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="VirtualCameraDevice_AddToDeviceWatcher_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VirtualCameraDevice_AddToDeviceWatcher_Response'>VirtualCameraDevice_AddToDeviceWatcher_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="VirtualCameraDevice_AddToDeviceWatcher_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







