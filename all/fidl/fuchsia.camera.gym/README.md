<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.camera.gym



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=62)*



### SendCommand {#Controller.SendCommand}



#### Request {#Controller.SendCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#Command'>Command</a></code>
            </td>
        </tr></table>


#### Response {#Controller.SendCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SendCommand_Result'>Controller_SendCommand_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AddStreamCommand  {#AddStreamCommand data-text="AddStreamCommand"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=19)*

<p>&quot;add-stream&quot; command shall add the specified stream to the collage.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddStreamCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddStreamCommand.async">
            <td><code>async</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CaptureFrameCommand  {#CaptureFrameCommand data-text="CaptureFrameCommand"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=48)*

<p>&quot;capture-frame&quot; command shall attempt to capture a frame in the specified stream</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CaptureFrameCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_SendCommand_Response  {#Controller_SendCommand_Response data-text="Controller_SendCommand_Response"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=68)*




&lt;EMPTY&gt;

### SetConfigCommand  {#SetConfigCommand data-text="SetConfigCommand"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=13)*

<p>&quot;set-config&quot; command shall call SetCurrentConfiguration for current camera.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetConfigCommand.config_id">
            <td><code>config_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetConfigCommand.async">
            <td><code>async</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetCropCommand  {#SetCropCommand data-text="SetCropCommand"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=25)*

<p>&quot;set-crop&quot; command shall set the crop region for the specified stream.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetCropCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.width">
            <td><code>width</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.height">
            <td><code>height</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.async">
            <td><code>async</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetDescriptionCommand  {#SetDescriptionCommand data-text="SetDescriptionCommand"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=43)*

<p>&quot;set-description&quot; command shall turn on or off the text description on displayed streams</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetDescriptionCommand.enable">
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetResolutionCommand  {#SetResolutionCommand data-text="SetResolutionCommand"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=35)*

<p>&quot;set-resolution&quot; command shall set the output resolution for the specified stream.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetResolutionCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetResolutionCommand.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetResolutionCommand.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetResolutionCommand.async">
            <td><code>async</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CommandError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CommandError}
Type: <code>uint32</code>

*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=8)*

<p>CommandError is the return status for the transactions between the camera-gym CLI front end and
the instance of camera-gym running.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CommandError.OUT_OF_RANGE">
            <td><code>OUT_OF_RANGE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Command [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Command data-text="Command"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=52)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Command.set_config">
            <td>1</td>
            <td><code>set_config</code></td>
            <td>
                <code><a class='link' href='#SetConfigCommand'>SetConfigCommand</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Command.add_stream">
            <td>2</td>
            <td><code>add_stream</code></td>
            <td>
                <code><a class='link' href='#AddStreamCommand'>AddStreamCommand</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Command.set_crop">
            <td>3</td>
            <td><code>set_crop</code></td>
            <td>
                <code><a class='link' href='#SetCropCommand'>SetCropCommand</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Command.set_resolution">
            <td>4</td>
            <td><code>set_resolution</code></td>
            <td>
                <code><a class='link' href='#SetResolutionCommand'>SetResolutionCommand</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Command.set_description">
            <td>5</td>
            <td><code>set_description</code></td>
            <td>
                <code><a class='link' href='#SetDescriptionCommand'>SetDescriptionCommand</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Command.capture_frame">
            <td>6</td>
            <td><code>capture_frame</code></td>
            <td>
                <code><a class='link' href='#CaptureFrameCommand'>CaptureFrameCommand</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_SendCommand_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_SendCommand_Result data-text="Controller_SendCommand_Result"}
*Defined in [fuchsia.camera.gym/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/camera-gym/fidl/controller.fidl;l=68)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_SendCommand_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SendCommand_Response'>Controller_SendCommand_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_SendCommand_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CommandError'>CommandError</a></code>
            </td>
            <td>
</td>
        </tr></table>







