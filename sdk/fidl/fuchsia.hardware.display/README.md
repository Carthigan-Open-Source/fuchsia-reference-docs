<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.display



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=258)*

<p>Interface for accessing the display hardware.</p>
<p>A display configuration can be separated into two parts: the layer layout and
the layer contents. The layout includes all parts of a configuration other
than the image handles. The active configuration is composed of the most
recently applied layout and an active image from each layer - see
SetLayerImage for details on how the active image is defined. Note the
requirement that each layer has an active image. Whenever a new active
configuration is available, it is immediately given to the hardware. This
allows the layout and each layer's contents to advance independently when
possible.</p>
<p>Performing illegal actions on the interface will result in the interface
being closed.</p>


### AcknowledgeVsync {#Controller.AcknowledgeVsync}



#### Request {#Controller.AcknowledgeVsync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cookie</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ApplyConfig {#Controller.ApplyConfig}



#### Request {#Controller.ApplyConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ApplyConfig2 {#Controller.ApplyConfig2}

<p>Applies any pending changes to the current configuration. This will
not apply pending changes to layers which are not on any display.</p>
<p>For each <code>event</code> in <code>signal_fences</code>, once the pending configuration is
applied to and contents are displayed on all the displays in its
<code>displays</code> bitmap, the fence signal will be signaled immediately.</p>
<p>Arguments</p>
<p><code>display_ids</code>:
Lists all display IDs which are used on the incoming configuration.
Each display ID represents the corresponding bit in the <code>display</code>
field of <code>signal_fences</code>.</p>
<p><code>signal_fences</code>:
Stores all fence events that will be signaled once the configuration
is applied and display scopes of each event. See the definition of
<code>DisplayFences</code> for details.</p>
<p>Error handling</p>
<pre><code> If the input is invalid, for example:
     - `signal_fences` contains invalid events
     - `display` has bits referring to display ID `INVALID_DISP_ID`.
 or the pending configuration cannot be applied, this call will
 silently fail, so the client should ensure its configuration is
 valid with CheckConfig().
</code></pre>


#### Request {#Controller.ApplyConfig2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;[32]</code>
            </td>
        </tr><tr>
            <td><code>signal_fences</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DisplayFence'>DisplayFence</a>&gt;[32]</code>
            </td>
        </tr></table>



### CheckConfig {#Controller.CheckConfig}



#### Request {#Controller.CheckConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>discard</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Controller.CheckConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='#ConfigResult'>ConfigResult</a></code>
            </td>
        </tr><tr>
            <td><code>ops</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ClientCompositionOp'>ClientCompositionOp</a>&gt;</code>
            </td>
        </tr></table>

### CreateLayer {#Controller.CreateLayer}



#### Request {#Controller.CreateLayer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.CreateLayer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### DestroyLayer {#Controller.DestroyLayer}



#### Request {#Controller.DestroyLayer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### EnableVsync {#Controller.EnableVsync}



#### Request {#Controller.EnableVsync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### GetSingleBufferFramebuffer {#Controller.GetSingleBufferFramebuffer}



#### Request {#Controller.GetSingleBufferFramebuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetSingleBufferFramebuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>stride</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ImportBufferCollection {#Controller.ImportBufferCollection}



#### Request {#Controller.ImportBufferCollection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>collection_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
        </tr></table>


#### Response {#Controller.ImportBufferCollection_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ImportEvent {#Controller.ImportEvent}

<p>Imports an event into the driver and associates it with the given id.</p>
<p>It is illegal for id to be equal to INVALID_DISP_ID, and it is undefined to
import one event with two different ids or to import two different events
with the same id (note that ids map well to koids).</p>
<p>If a client is reusing events, they must clear the signal
before referencing the id again.</p>


#### Request {#Controller.ImportEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ImportGammaTable {#Controller.ImportGammaTable}

<p>Import a gamma table for display calibration.</p>
<p>Each array is a quantized representation of the gamma curve for a single
color channel. An input luminance in [0.0, 1.0] is mapped to an index
between 0-255, and the value in the array is used as the output
luminance. Rounding behavior is hardware-specific, and most often it
will floor(input * 255.0), requiring an input luminance of 1.0 to get
the max output luminance.</p>
<p>It is an error to use output luminances outside of [0.0, 1.0]. Hardware
drivers may either clamp such values or disconnect a client that
provides invalid tables.</p>


#### Request {#Controller.ImportGammaTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gamma_table_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>r</code></td>
            <td>
                <code>float32[256]</code>
            </td>
        </tr><tr>
            <td><code>g</code></td>
            <td>
                <code>float32[256]</code>
            </td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>float32[256]</code>
            </td>
        </tr></table>



### ImportImage {#Controller.ImportImage}



#### Request {#Controller.ImportImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_config</code></td>
            <td>
                <code><a class='link' href='#ImageConfig'>ImageConfig</a></code>
            </td>
        </tr><tr>
            <td><code>collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Controller.ImportImage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ImportImageForCapture {#Controller.ImportImageForCapture}

<p>Imports a buffer collection backed VMO into the display controller. The VMO
will be used by display controller to capture the image being displayed.
Returns ZX_OK along with an image_id.
image_id must be used by the client to start capture and/or release
resources allocated for capture.
Returns ZX_ERR_NOT_SUPPORTED if controller does not support capture</p>


#### Request {#Controller.ImportImageForCapture_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_config</code></td>
            <td>
                <code><a class='link' href='#ImageConfig'>ImageConfig</a></code>
            </td>
        </tr><tr>
            <td><code>collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Controller.ImportImageForCapture_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_ImportImageForCapture_Result'>Controller_ImportImageForCapture_Result</a></code>
            </td>
        </tr></table>

### ImportVmoImage {#Controller.ImportVmoImage}



#### Request {#Controller.ImportVmoImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_config</code></td>
            <td>
                <code><a class='link' href='#ImageConfig'>ImageConfig</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#Controller.ImportVmoImage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### IsCaptureSupported {#Controller.IsCaptureSupported}

<p>Returns true if Capture is supported on the platform.</p>


#### Request {#Controller.IsCaptureSupported_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.IsCaptureSupported_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_IsCaptureSupported_Result'>Controller_IsCaptureSupported_Result</a></code>
            </td>
        </tr></table>

### OnClientOwnershipChange {#Controller.OnClientOwnershipChange}





#### Response {#Controller.OnClientOwnershipChange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>has_ownership</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### OnDisplaysChanged {#Controller.OnDisplaysChanged}





#### Response {#Controller.OnDisplaysChanged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>added</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Info'>Info</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>

### OnVsync {#Controller.OnVsync}





#### Response {#Controller.OnVsync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>images</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr><tr>
            <td><code>cookie</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ReleaseBufferCollection {#Controller.ReleaseBufferCollection}



#### Request {#Controller.ReleaseBufferCollection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ReleaseCapture {#Controller.ReleaseCapture}

<p>Releases resources allocated for capture.
Returns ZX_ERR_NOT_SUPPORTED if controller does not support capture</p>


#### Request {#Controller.ReleaseCapture_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Controller.ReleaseCapture_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_ReleaseCapture_Result'>Controller_ReleaseCapture_Result</a></code>
            </td>
        </tr></table>

### ReleaseEvent {#Controller.ReleaseEvent}

<p>Releases the event imported with the given id.</p>
<p>If any images are currently using the given event, the event
will still be waited up or signaled as appropriate before its
resources are released. It is an error to reuse an ID while the
active config has references to it.</p>


#### Request {#Controller.ReleaseEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ReleaseGammaTable {#Controller.ReleaseGammaTable}

<p>Release an imported gamma table.</p>
<p>Subsequent calls to SetDisplayGammaTable cannot reference this
table. It is legal to re-use the gamma_table_id after making
this call. Releasing a table while it is set on a display is
safe, and will not modify the output of the display.</p>


#### Request {#Controller.ReleaseGammaTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gamma_table_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ReleaseImage {#Controller.ReleaseImage}



#### Request {#Controller.ReleaseImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### SetBufferCollectionConstraints {#Controller.SetBufferCollectionConstraints}



#### Request {#Controller.SetBufferCollectionConstraints_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#ImageConfig'>ImageConfig</a></code>
            </td>
        </tr></table>


#### Response {#Controller.SetBufferCollectionConstraints_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetDisplayColorConversion {#Controller.SetDisplayColorConversion}



#### Request {#Controller.SetDisplayColorConversion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>preoffsets</code></td>
            <td>
                <code>float32[3]</code>
            </td>
        </tr><tr>
            <td><code>coefficients</code></td>
            <td>
                <code>float32[9]</code>
            </td>
        </tr><tr>
            <td><code>postoffsets</code></td>
            <td>
                <code>float32[3]</code>
            </td>
        </tr></table>



### SetDisplayGammaTable {#Controller.SetDisplayGammaTable}

<p>Set the gamma correction table for a display.</p>
<p>gamma_table_id must be a table registered with ImportGammaTable. It is
safe to release a gamma table after using it here, and will not modify
display output.</p>


#### Request {#Controller.SetDisplayGammaTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>gamma_table_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### SetDisplayLayers {#Controller.SetDisplayLayers}



#### Request {#Controller.SetDisplayLayers_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>layer_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>



### SetDisplayMode {#Controller.SetDisplayMode}



#### Request {#Controller.SetDisplayMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#Mode'>Mode</a></code>
            </td>
        </tr></table>



### SetLayerColorConfig {#Controller.SetLayerColorConfig}



#### Request {#Controller.SetLayerColorConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>pixel_format</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>color_bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>



### SetLayerCursorConfig {#Controller.SetLayerCursorConfig}



#### Request {#Controller.SetLayerCursorConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>image_config</code></td>
            <td>
                <code><a class='link' href='#ImageConfig'>ImageConfig</a></code>
            </td>
        </tr></table>



### SetLayerCursorPosition {#Controller.SetLayerCursorPosition}



#### Request {#Controller.SetLayerCursorPosition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetLayerImage {#Controller.SetLayerImage}



#### Request {#Controller.SetLayerImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>wait_event_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>signal_event_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### SetLayerPrimaryAlpha {#Controller.SetLayerPrimaryAlpha}



#### Request {#Controller.SetLayerPrimaryAlpha_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#AlphaMode'>AlphaMode</a></code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### SetLayerPrimaryConfig {#Controller.SetLayerPrimaryConfig}



#### Request {#Controller.SetLayerPrimaryConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>image_config</code></td>
            <td>
                <code><a class='link' href='#ImageConfig'>ImageConfig</a></code>
            </td>
        </tr></table>



### SetLayerPrimaryPosition {#Controller.SetLayerPrimaryPosition}



#### Request {#Controller.SetLayerPrimaryPosition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>transform</code></td>
            <td>
                <code><a class='link' href='#Transform'>Transform</a></code>
            </td>
        </tr><tr>
            <td><code>src_frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
        </tr><tr>
            <td><code>dest_frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
        </tr></table>



### SetMinimumRgb {#Controller.SetMinimumRgb}

<p>Set the minimum value of rgb channels. Valid range [0 255] inclusive. Returns
ZX_ERR_NOT_SUPPORTED when the display hardware does not support this feature.
This API is meant to address backlight bleeding that may occur on some hardware
that have a specific type of panel and hardware assembly. The evolution of this
API is highly hardware and product dependant and therefore as products evolve, this
API may change or support for this API may become non-existent. Therefore, this
API should be used with caution.</p>


#### Request {#Controller.SetMinimumRgb_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>minimum_rgb</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Controller.SetMinimumRgb_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SetMinimumRgb_Result'>Controller_SetMinimumRgb_Result</a></code>
            </td>
        </tr></table>

### SetVirtconMode {#Controller.SetVirtconMode}



#### Request {#Controller.SetVirtconMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



### StartCapture {#Controller.StartCapture}

<p>Starts capture. Client must provide a valid signal_event_id and
image_id. signal_event_id must have been imported into the driver
using ImportEvent FIDL API. Image_id is the id from ImportImageForCapture.
The client will get notified once capture is complete via signal_event_id.
Returns ZX_ERR_NOT_SUPPORTED if controller does not support capture</p>


#### Request {#Controller.StartCapture_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>signal_event_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Controller.StartCapture_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_StartCapture_Result'>Controller_StartCapture_Result</a></code>
            </td>
        </tr></table>

## Provider {#Provider}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=210)*

<p>Provider for display controllers.</p>
<p>The driver supports two simultaneous clients - a primary client and a virtcon
client.  In some cases, the provider service may provide access to only one or
the other; if the client tries to open the other then <code>ZX_ERR_NOT_SUPPORTED</code> will
be returned.</p>


### OpenController {#Provider.OpenController}

<p>Open a primary client. <code>device</code> should be a handle to one endpoint of a
channel that (on success) will become an open connection to a new
instance of a display client device. A protocol request <code>controller</code>
provides an interface to the Controller for the new device. Closing the
connection to <code>device</code> will also close the <code>controller</code> interface. If
the display device already has a primary controller then this method
will return <code>ZX_ERR_ALREADY_BOUND</code>.</p>


#### Request {#Provider.OpenController_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Controller'>Controller</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Provider.OpenController_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OpenVirtconController {#Provider.OpenVirtconController}

<p>Open a virtcon client. <code>device</code> should be a handle to one endpoint of a
channel that (on success) will become an open connection to a new
instance of a display client device. A protocol request <code>controller</code>
provides an interface to the Controller for the new device. Closing the
connection to <code>device</code> will also close the <code>controller</code> interface. If
the display device already has a virtcon controller then this method
will return <code>ZX_ERR_ALREADY_BOUND</code>.</p>


#### Request {#Provider.OpenVirtconController_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Controller'>Controller</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Provider.OpenVirtconController_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ClientCompositionOp  {#ClientCompositionOp data-text="ClientCompositionOp"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=176)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ClientCompositionOp.display_id">
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>display_id and layer_id uniquely identify the subject of the
opcode.</p>

</td>
            <td>No default</td>
        </tr><tr id="ClientCompositionOp.layer_id">
            <td><code>layer_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>layer_id is 0 for whole-display issues like unsupported color
conversion and gamma tables.</p>

</td>
            <td>No default</td>
        </tr><tr id="ClientCompositionOp.opcode">
            <td><code>opcode</code></td>
            <td>
                <code><a class='link' href='#ClientCompositionOpcode'>ClientCompositionOpcode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_ImportImageForCapture_Response  {#Controller_ImportImageForCapture_Response data-text="Controller_ImportImageForCapture_Response"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=720)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_ImportImageForCapture_Response.image_id">
            <td><code>image_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_IsCaptureSupported_Response  {#Controller_IsCaptureSupported_Response data-text="Controller_IsCaptureSupported_Response"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=706)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_IsCaptureSupported_Response.supported">
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_ReleaseCapture_Response  {#Controller_ReleaseCapture_Response data-text="Controller_ReleaseCapture_Response"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=738)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_SetMinimumRgb_Response  {#Controller_SetMinimumRgb_Response data-text="Controller_SetMinimumRgb_Response"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=749)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_StartCapture_Response  {#Controller_StartCapture_Response data-text="Controller_StartCapture_Response"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=732)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### CursorInfo  {#CursorInfo data-text="CursorInfo"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CursorInfo.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CursorInfo.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CursorInfo.pixel_format">
            <td><code>pixel_format</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DisplayFence [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DisplayFence data-text="DisplayFence"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=186)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisplayFence.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The internal event object to signal.</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayFence.displays">
            <td><code>displays</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A bitmap indicating the scope of displays the event will affect.
Each bit in <code>displays</code> represents a display in an array defined
elsewhere (e.g. for ApplyConfig2(), the array is <code>display_ids</code>.)</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Frame  {#Frame data-text="Frame"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=120)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frame.x_pos">
            <td><code>x_pos</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Frame.y_pos">
            <td><code>y_pos</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Frame.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Frame.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ImageConfig  {#ImageConfig data-text="ImageConfig"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=81)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ImageConfig.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ImageConfig.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ImageConfig.pixel_format">
            <td><code>pixel_format</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ImageConfig.type">
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td><a class='link' href='#TYPE_SIMPLE'>TYPE_SIMPLE</a></td>
        </tr>
</table>

### Info  {#Info data-text="Info"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=47)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.modes">
            <td><code>modes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Mode'>Mode</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.pixel_format">
            <td><code>pixel_format</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.cursor_configs">
            <td><code>cursor_configs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CursorInfo'>CursorInfo</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.manufacturer_name">
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.monitor_name">
            <td><code>monitor_name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.monitor_serial">
            <td><code>monitor_serial</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.horizontal_size_mm">
            <td><code>horizontal_size_mm</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Physical horizontal size in millimeters.
If this value is not available, set to a best guess value and set the flag</p>

</td>
            <td>No default</td>
        </tr><tr id="Info.vertical_size_mm">
            <td><code>vertical_size_mm</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Physical vertical size in millimeters
If this value is not available, set to a best guess value and set the flag</p>

</td>
            <td>No default</td>
        </tr><tr id="Info.using_fallback_size">
            <td><code>using_fallback_size</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This flag is set if fallback horizontal and vertical sizes were used as opposed
to actual values reported by the display.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Mode  {#Mode data-text="Mode"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Mode.horizontal_resolution">
            <td><code>horizontal_resolution</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Mode.vertical_resolution">
            <td><code>vertical_resolution</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Mode.refresh_rate_e2">
            <td><code>refresh_rate_e2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Mode.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AlphaMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AlphaMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=111)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AlphaMode.DISABLE">
            <td><code>DISABLE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="AlphaMode.PREMULTIPLIED">
            <td><code>PREMULTIPLIED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AlphaMode.HW_MULTIPLY">
            <td><code>HW_MULTIPLY</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ClientCompositionOpcode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ClientCompositionOpcode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=129)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ClientCompositionOpcode.CLIENT_USE_PRIMARY">
            <td><code>CLIENT_USE_PRIMARY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_MERGE_BASE">
            <td><code>CLIENT_MERGE_BASE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_MERGE_SRC">
            <td><code>CLIENT_MERGE_SRC</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_FRAME_SCALE">
            <td><code>CLIENT_FRAME_SCALE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_SRC_FRAME">
            <td><code>CLIENT_SRC_FRAME</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_TRANSFORM">
            <td><code>CLIENT_TRANSFORM</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_COLOR_CONVERSION">
            <td><code>CLIENT_COLOR_CONVERSION</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_ALPHA">
            <td><code>CLIENT_ALPHA</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ClientCompositionOpcode.CLIENT_GAMMA">
            <td><code>CLIENT_GAMMA</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>

### ConfigResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ConfigResult}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=162)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConfigResult.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ConfigResult.INVALID_CONFIG">
            <td><code>INVALID_CONFIG</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ConfigResult.UNSUPPORTED_CONFIG">
            <td><code>UNSUPPORTED_CONFIG</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ConfigResult.TOO_MANY_DISPLAYS">
            <td><code>TOO_MANY_DISPLAYS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ConfigResult.UNSUPPORTED_DISPLAY_MODES">
            <td><code>UNSUPPORTED_DISPLAY_MODES</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### Transform [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Transform}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=100)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Transform.IDENTITY">
            <td><code>IDENTITY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Transform.REFLECT_X">
            <td><code>REFLECT_X</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Transform.REFLECT_Y">
            <td><code>REFLECT_Y</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Transform.ROT_90">
            <td><code>ROT_90</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Transform.ROT_180">
            <td><code>ROT_180</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Transform.ROT_270">
            <td><code>ROT_270</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Transform.ROT_90_REFLECT_X">
            <td><code>ROT_90_REFLECT_X</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="Transform.ROT_90_REFLECT_Y">
            <td><code>ROT_90_REFLECT_Y</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr></table>

### VirtconMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#VirtconMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="VirtconMode.INACTIVE">
            <td><code>INACTIVE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="VirtconMode.FALLBACK">
            <td><code>FALLBACK</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="VirtconMode.FORCED">
            <td><code>FORCED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Controller_ImportImageForCapture_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_ImportImageForCapture_Result data-text="Controller_ImportImageForCapture_Result"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=720)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_ImportImageForCapture_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ImportImageForCapture_Response'>Controller_ImportImageForCapture_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_ImportImageForCapture_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_IsCaptureSupported_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_IsCaptureSupported_Result data-text="Controller_IsCaptureSupported_Result"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=706)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_IsCaptureSupported_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_IsCaptureSupported_Response'>Controller_IsCaptureSupported_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_IsCaptureSupported_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_ReleaseCapture_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_ReleaseCapture_Result data-text="Controller_ReleaseCapture_Result"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=738)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_ReleaseCapture_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ReleaseCapture_Response'>Controller_ReleaseCapture_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_ReleaseCapture_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_SetMinimumRgb_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_SetMinimumRgb_Result data-text="Controller_SetMinimumRgb_Result"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=749)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_SetMinimumRgb_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SetMinimumRgb_Response'>Controller_SetMinimumRgb_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_SetMinimumRgb_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_StartCapture_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_StartCapture_Result data-text="Controller_StartCapture_Result"}
*Defined in [fuchsia.hardware.display/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=732)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_StartCapture_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_StartCapture_Response'>Controller_StartCapture_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_StartCapture_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="APPLY_CONFIG_MAX_DISPLAYS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=197">APPLY_CONFIG_MAX_DISPLAYS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum number of <code>displays</code> supported in an ApplyConfig2() call.</p>

</td>
        </tr>
    <tr id="APPLY_CONFIG_MAX_SIGNAL_FENCES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=200">APPLY_CONFIG_MAX_SIGNAL_FENCES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum number of <code>signal_fences</code> supported in an ApplyConfig2() call.</p>

</td>
        </tr>
    <tr id="IDENTIFIER_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=44">IDENTIFIER_MAX_LEN</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="INVALID_DISP_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=10">INVALID_DISP_ID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MODE_INTERLACED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=33">MODE_INTERLACED</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    <tr id="TYPE_CAPTURE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=97">TYPE_CAPTURE</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="TYPE_SIMPLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.display/display-controller.fidl;l=95">TYPE_SIMPLE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



