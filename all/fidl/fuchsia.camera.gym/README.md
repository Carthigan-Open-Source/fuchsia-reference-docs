[TOC]

# fuchsia.camera.gym


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#64)*


### SendCommands {#fuchsia.camera.gym/Controller.SendCommands}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>commands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Command'>Command</a>&gt;[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SendCommands_Result'>Controller_SendCommands_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AddStreamCommand {#AddStreamCommand}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#31)*

<p>&quot;add-stream&quot; command shall add the specified stream to the collage.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddStreamCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AddStreamCommand.sync">
            <td><code>sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClearCommand {#ClearCommand}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#16)*

<p>&quot;clear&quot; command shall clear the stored command list.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_SendCommands_Response {#Controller_SendCommands_Response}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SetConfigCommand {#SetConfigCommand}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#25)*

<p>&quot;set-config&quot; command shall call SetCurrentConfiguration for current camera.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetConfigCommand.config_id">
            <td><code>config_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetConfigCommand.sync">
            <td><code>sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetCropCommand {#SetCropCommand}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#37)*

<p>&quot;set-crop&quot; command shall set the crop region for the specified stream.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetCropCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.width">
            <td><code>width</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.height">
            <td><code>height</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetCropCommand.sync">
            <td><code>sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetResolutionCommand {#SetResolutionCommand}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#47)*

<p>&quot;set-resolution&quot; command shall set the output resolution for the specified stream.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetResolutionCommand.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetResolutionCommand.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetResolutionCommand.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetResolutionCommand.sync">
            <td><code>sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SleepMsCommand {#SleepMsCommand}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#20)*

<p>&quot;sleep-ms&quot; command shall delay execution of the next command.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SleepMsCommand.delay">
            <td><code>delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CommandError {#CommandError}
Type: <code>uint32</code>

*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#11)*

<p>CommandError is the return status for the transactions between the camera-gym CLI front end and
the instance of camera-gym running.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CommandError.OUT_OF_RANGE">
            <td><code>OUT_OF_RANGE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Command {#Command}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Command.clear">
            <td><code>clear</code></td>
            <td>
                <code><a class='link' href='#ClearCommand'>ClearCommand</a></code>
            </td>
            <td></td>
        </tr><tr id="Command.sleep_ms">
            <td><code>sleep_ms</code></td>
            <td>
                <code><a class='link' href='#SleepMsCommand'>SleepMsCommand</a></code>
            </td>
            <td></td>
        </tr><tr id="Command.set_config">
            <td><code>set_config</code></td>
            <td>
                <code><a class='link' href='#SetConfigCommand'>SetConfigCommand</a></code>
            </td>
            <td></td>
        </tr><tr id="Command.add_stream">
            <td><code>add_stream</code></td>
            <td>
                <code><a class='link' href='#AddStreamCommand'>AddStreamCommand</a></code>
            </td>
            <td></td>
        </tr><tr id="Command.set_crop">
            <td><code>set_crop</code></td>
            <td>
                <code><a class='link' href='#SetCropCommand'>SetCropCommand</a></code>
            </td>
            <td></td>
        </tr><tr id="Command.set_resolution">
            <td><code>set_resolution</code></td>
            <td>
                <code><a class='link' href='#SetResolutionCommand'>SetResolutionCommand</a></code>
            </td>
            <td></td>
        </tr></table>

### Controller_SendCommands_Result {#Controller_SendCommands_Result}
*Defined in [fuchsia.camera.gym/controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#65)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_SendCommands_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SendCommands_Response'>Controller_SendCommands_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Controller_SendCommands_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CommandError'>CommandError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_COMMAND_ITEMS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/camera-gym/fidl/controller.fidl#7">MAX_COMMAND_ITEMS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



