<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.display.controller



## **PROTOCOLS**

## DisplayControllerImpl {#DisplayControllerImpl}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=414)*

<p>The client guarantees that check_configuration and apply_configuration are always
made from a single thread. The client makes no other threading guarantees.</p>


### ApplyConfiguration {#DisplayControllerImpl.ApplyConfiguration}

<p>Applies the configuration.</p>
<p>All configurations passed to this function will be derived from configurations which
have been successfully validated, with the only differences either being omitted layers
or different image handles. To account for any layers which are not present, the driver
must use the z_index values of the present layers to configure them as if the whole
configuration was present.</p>
<p>Unlike with check_configuration, displays included in the configuration are not
guaranteed to include any layers. Both omitted displays and displays with no layers
can either be turned off or set to display a blank screen, but for displays with no
layers there is a strong preference to display a blank screen instead of turn them off.
In either case, the driver must drop all references to old images and invoke the vsync
callback after doing so.</p>
<p><code>config_stamp</code> is a non-zero unique stamp to identify each configuration.
Callers must guarantee that <code>config_stamp</code> is unique for each <code>ApplyConfiguration()</code>
call.</p>
<p>The driver must not retain references to the configuration after this function returns.</p>


#### Request {#DisplayControllerImpl.ApplyConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_config</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DisplayConfig'>DisplayConfig</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>config_stamp</code></td>
            <td>
                <code><a class='link' href='#ConfigStamp'>ConfigStamp</a></code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.ApplyConfiguration_Response}
&lt;EMPTY&gt;

### CheckConfiguration {#DisplayControllerImpl.CheckConfiguration}

<p>Validates the given configuration.</p>
<p>The configuration may not include all displays. Omitted displays should be treated as
whichever of off or displaying a blank screen results in a more permissive validation.</p>
<p>All displays in a configuration will have at least one layer. The layers will be
arranged in increasing z-order, and their z_index fields will be set consecutively.</p>
<p>Whether or not the driver can accept the configuration cannot depend on the
particular image handles, as it must always be possible to present a new image in
place of another image with a matching configuration. It also cannot depend on the
cursor position, as that can be updated without another call to check_configuration.</p>
<p>display_cfg_result should be set to a CONFIG_DISPLAY_* error if the combination of
display modes is not supported.</p>
<p>layer_cfg_result points to an array of arrays. The primary length is display_count, the
secondary lengths are the corresponding display_cfg's layer_count. If display_cfg_result
is CONFIG_DISPLAY_OK, any errors in layer configuration should be returned as a CLIENT*
flag in the corresponding layer_cfg_result entry.</p>
<p>The driver must not retain references to the configuration after this function returns.
TODO: Fix me...</p>


#### Request {#DisplayControllerImpl.CheckConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_config</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DisplayConfig'>DisplayConfig</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.CheckConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_cfg_result</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>layer_cfg_result</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>

### GetSingleBufferFramebuffer {#DisplayControllerImpl.GetSingleBufferFramebuffer}



#### Request {#DisplayControllerImpl.GetSingleBufferFramebuffer_Request}
&lt;EMPTY&gt;


#### Response {#DisplayControllerImpl.GetSingleBufferFramebuffer_Response}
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
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>stride</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetSysmemConnection {#DisplayControllerImpl.GetSysmemConnection}



#### Request {#DisplayControllerImpl.GetSysmemConnection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sysmem_handle</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.GetSysmemConnection_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ImportImage {#DisplayControllerImpl.ImportImage}

<p>Imports an image from a buffer collection into the driver. The driver should set
image-&gt;handle.</p>


#### Request {#DisplayControllerImpl.ImportImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
        </tr><tr>
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#ZxUnownedHandle'>ZxUnownedHandle</a></code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.ImportImage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ImportVmoImage {#DisplayControllerImpl.ImportVmoImage}

<p>Imports a VMO backed image into the driver. The driver should set image-&gt;handle. The
driver does not own the vmo handle passed to this function.</p>


#### Request {#DisplayControllerImpl.ImportVmoImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.ImportVmoImage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ReleaseImage {#DisplayControllerImpl.ReleaseImage}

<p>Releases any driver state associated with the given image. The client guarantees that
any images passed to apply_config will not be released until a vsync occurs with a
more recent image.</p>


#### Request {#DisplayControllerImpl.ReleaseImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.ReleaseImage_Response}
&lt;EMPTY&gt;

### SetBufferCollectionConstraints {#DisplayControllerImpl.SetBufferCollectionConstraints}



#### Request {#DisplayControllerImpl.SetBufferCollectionConstraints_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
        </tr><tr>
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#ZxUnownedHandle'>ZxUnownedHandle</a></code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.SetBufferCollectionConstraints_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetDisplayControllerInterface {#DisplayControllerImpl.SetDisplayControllerInterface}

<p>The function will only be called once, and it will be called before any other
functions are called.</p>


#### Request {#DisplayControllerImpl.SetDisplayControllerInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#DisplayControllerInterface'>DisplayControllerInterface</a></code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.SetDisplayControllerInterface_Response}
&lt;EMPTY&gt;

### SetEld {#DisplayControllerImpl.SetEld}

<p>Set ELD for one display.</p>
<p>This method is called independently from the CheckConfiguration and ApplyConfiguration
methods. The display_id may be unconfigured at the time this method is called.
raw_eld is the ELD raw data formatted according to the HDA specification version 1.0a
section 7.3.3.34.1.
https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf
The driver must not retain references to the ELD after this function returns.</p>


#### Request {#DisplayControllerImpl.SetEld_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>raw_eld</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerImpl.SetEld_Response}
&lt;EMPTY&gt;

## DisplayControllerInterface {#DisplayControllerInterface}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=131)*

<p>The client will not make any <code>ZX_PROTOCOL_DISPLAY_CONTROLLER_IMPL</code> calls into the device
during these callbacks.</p>


### GetAudioFormat {#DisplayControllerInterface.GetAudioFormat}



#### Request {#DisplayControllerInterface.GetAudioFormat_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>fmt_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerInterface.GetAudioFormat_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>fmt</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audiotypes/'>fuchsia.hardware.audiotypes</a>/<a class='link' href='../fuchsia.hardware.audiotypes/#AudioTypesAudioStreamFormatRange'>AudioTypesAudioStreamFormatRange</a></code>
            </td>
        </tr></table>

### OnDisplayVsync {#DisplayControllerInterface.OnDisplayVsync}

<p>[Deprecated]</p>
<p>|timestamp| is the ZX_CLOCK_MONOTONIC timestamp at which the vsync occurred.
|handles| points to an array of image handles of each framebuffer being
displayed, in increasing z-order.</p>
<p>The driver must call this function (or <code>OnDisplayVsync2</code> function, as
described in the following section) for all vsync events, even if the
display has no images displayed.</p>
<p>Note: This method is deprecated and new drivers should only use
<code>OnDisplayVsync2()</code> which takes a <code>config_stamp</code> instead. A driver
should only emit either <code>OnDisplayVsync</code> events or <code>OnDisplayVsync2</code>
events.</p>
<p>TODO(fxbug.dev/72588): Remove this function once we migrate all
drivers to use <code>OnDisplayVsync2()</code>.</p>


#### Request {#DisplayControllerInterface.OnDisplayVsync_Request}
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerInterface.OnDisplayVsync_Response}
&lt;EMPTY&gt;

### OnDisplayVsync2 {#DisplayControllerInterface.OnDisplayVsync2}

<p>Events which are invoked when display vsync occurs.</p>
<p>Arguments</p>
<ul>
<li>|timestamp|
The ZX_CLOCK_MONOTONIC timestamp at which the vsync occurred.</li>
<li>|config_stamp|
The config stamp of the latest configuration that is currently
fully applied to all the layers of the display with <code>display_id</code>.
If none of the configurations are currently fully applied to
this display, a null value will be passed to the driver.
Note that an <code>ApplyConfiguration()</code> call may contain multiple
configurations with a certain <code>config_stamp</code>; Only the application
status of the configuration with ID <code>display_id</code> is related.</li>
</ul>
<p>The driver must call this function for all vsync events, even if the
display has no images displayed.</p>
<p>TODO(fxbug.dev/72588): Migrate all drivers to use <code>OnDisplayVsync2()</code>.</p>


#### Request {#DisplayControllerInterface.OnDisplayVsync2_Request}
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>config_stamp</code></td>
            <td>
                <code><a class='link' href='#ConfigStamp'>ConfigStamp</a>?</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerInterface.OnDisplayVsync2_Response}
&lt;EMPTY&gt;

### OnDisplaysChanged {#DisplayControllerInterface.OnDisplaysChanged}

<p>Callbacks which are invoked when displays are added or removed. |added_display_list| and
|removed_display_list| point to arrays of the display ids which were added and removed. If
|added_display_count| or |removed_display_count| is 0, the corresponding array can be NULL.</p>
<p>The driver must be done accessing any images which were on the removed displays.</p>
<p>The driver should call this function when the callback is registered if any displays
are present.</p>


#### Request {#DisplayControllerInterface.OnDisplaysChanged_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>added_display</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AddedDisplayArgs'>AddedDisplayArgs</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>removed_display</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>


#### Response {#DisplayControllerInterface.OnDisplaysChanged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AddedDisplayInfo'>AddedDisplayInfo</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### AddedDisplayArgs  {#AddedDisplayArgs data-text="AddedDisplayArgs"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=76)*

<p>A structure containing information a connected display.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddedDisplayArgs.display_id">
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayArgs.edid_present">
            <td><code>edid_present</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag indicating whether or not the display has a valid edid.</p>
<p>If true, the device should expose an ZX_PROTOCOL_I2C_IMPL device through get_protocol, in
addition to the ZX_PROTOCOL_DISPLAY_CONTROLLER_IMPL protocol. Note that the i2c device
will be called from the on_displays_changed callback, so care should be taken to avoid
deadlocks or double-locking.</p>
<p>If no edid is present, then the meaning of display_config's mode structure is
undefined, and drivers should ignore it in check_configuration and apply_configuration.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayArgs.panel">
            <td><code>panel</code></td>
            <td>
                <code><a class='link' href='#Panel'>Panel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayArgs.pixel_format">
            <td><code>pixel_format</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td><p>A list of pixel formats supported by the display. The first entry is the
preferred pixel format.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayArgs.cursor_info">
            <td><code>cursor_info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CursorInfo'>CursorInfo</a>&gt;</code>
            </td>
            <td><p>A list of cursor configurations most likely to be accepted by the driver. Can
be null if cursor_count is 0.</p>
<p>The driver may reject some of these configurations in some circumstances, and
it may accept other configurations, but at least one of these configurations
should be valid at most times.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AddedDisplayInfo  {#AddedDisplayInfo data-text="AddedDisplayInfo"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=105)*

<p>Out parameters will be populated before on_displays_changed returns.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddedDisplayInfo.is_hdmi_out">
            <td><code>is_hdmi_out</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.is_standard_srgb_out">
            <td><code>is_standard_srgb_out</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.audio_format_count">
            <td><code>audio_format_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.manufacturer_id">
            <td><code>manufacturer_id</code></td>
            <td>
                <code>string[4]</code>
            </td>
            <td><p>All strings are null-terminated. |manufacturer_id| is guaranteed to have
length 3, all other strings may be empty.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.manufacturer_name">
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>non-null</p>

</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.monitor_name">
            <td><code>monitor_name</code></td>
            <td>
                <code>string[14]</code>
            </td>
            <td><p>null-terminated</p>

</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.monitor_serial">
            <td><code>monitor_serial</code></td>
            <td>
                <code>string[14]</code>
            </td>
            <td><p>null-terminated</p>

</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.horizontal_size_mm">
            <td><code>horizontal_size_mm</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddedDisplayInfo.vertical_size_mm">
            <td><code>vertical_size_mm</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ColorLayer  {#ColorLayer data-text="ColorLayer"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=271)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ColorLayer.format">
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#ZxPixelFormat'>ZxPixelFormat</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ColorLayer.color">
            <td><code>color</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The color to use for the layer. The color is little-endian, and is
guaranteed to be of the appropriate size.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ConfigStamp  {#ConfigStamp data-text="ConfigStamp"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=47)*

<p>A unique stamp representing a unique set of display configuration
in ApplyConfiguration().</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ConfigStamp.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>For valid configurations, the value should not be equal to
<code>INVALID_CONFIG_STAMP</code>.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### CursorInfo  {#CursorInfo data-text="CursorInfo"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=61)*

<p>Info about valid cursor configurations.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CursorInfo.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The width and height of the cursor configuration, in pixels.</p>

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
        </tr><tr id="CursorInfo.format">
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#ZxPixelFormat'>ZxPixelFormat</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CursorLayer  {#CursorLayer data-text="CursorLayer"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=261)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CursorLayer.image">
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CursorLayer.x_pos">
            <td><code>x_pos</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The position of the top-left corner of the cursor's image. When being
applied to a display, the cursor is guaranteed to have at least one
pixel of overlap with the display.</p>

</td>
            <td>No default</td>
        </tr><tr id="CursorLayer.y_pos">
            <td><code>y_pos</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DisplayConfig  {#DisplayConfig data-text="DisplayConfig"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=331)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisplayConfig.display_id">
            <td><code>display_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>the display id to which the configuration applies</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.mode">
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#DisplayMode'>DisplayMode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.cc_flags">
            <td><code>cc_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Bitmask of COLOR_CONVERSION_* flags</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.cc_preoffsets">
            <td><code>cc_preoffsets</code></td>
            <td>
                <code>float32[3]</code>
            </td>
            <td><p>Color conversion is applied to each pixel according to the formula:</p>
<p>(cc_coefficients * (pixel + cc_preoffsets)) + cc_postoffsets</p>
<p>where pixel is a column vector consisting of the pixel's 3 components.</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.cc_coefficients">
            <td><code>cc_coefficients</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.cc_postoffsets">
            <td><code>cc_postoffsets</code></td>
            <td>
                <code>float32[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.layer">
            <td><code>layer</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Layer'>Layer</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.gamma_table_present">
            <td><code>gamma_table_present</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Flag to indicate valid gamma table</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.apply_gamma_table">
            <td><code>apply_gamma_table</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Flag to indicate whether display driver should re-apply gamma correction table to hardware</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.gamma_red">
            <td><code>gamma_red</code></td>
            <td>
                <code>vector&lt;float32&gt;</code>
            </td>
            <td><p>Gamma Table (Red, Green and Blue)</p>

</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.gamma_green">
            <td><code>gamma_green</code></td>
            <td>
                <code>vector&lt;float32&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayConfig.gamma_blue">
            <td><code>gamma_blue</code></td>
            <td>
                <code>vector&lt;float32&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DisplayMode  {#DisplayMode data-text="DisplayMode"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=308)*

<p>The video parameters which specify the display mode.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisplayMode.pixel_clock_10khz">
            <td><code>pixel_clock_10khz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.h_addressable">
            <td><code>h_addressable</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.h_front_porch">
            <td><code>h_front_porch</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.h_sync_pulse">
            <td><code>h_sync_pulse</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.h_blanking">
            <td><code>h_blanking</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.v_addressable">
            <td><code>v_addressable</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.v_front_porch">
            <td><code>v_front_porch</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.v_sync_pulse">
            <td><code>v_sync_pulse</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.v_blanking">
            <td><code>v_blanking</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayMode.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A bitmask of MODE_FLAG_* values</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DisplayParams  {#DisplayParams data-text="DisplayParams"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=54)*

<p>A fallback structure to convey display information without an edid.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisplayParams.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayParams.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisplayParams.refresh_rate_e2">
            <td><code>refresh_rate_e2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Frame  {#Frame data-text="Frame"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=221)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frame.x_pos">
            <td><code>x_pos</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>(|x_pos|, |y_pos|) specifies the position of the upper-left corner
of the frame.</p>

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

### Image  {#Image data-text="Image"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=24)*

<p>A structure containing information about an image.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Image.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The width and height of the image in pixels.</p>

</td>
            <td>No default</td>
        </tr><tr id="Image.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Image.pixel_format">
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='#ZxPixelFormat'>ZxPixelFormat</a></code>
            </td>
            <td><p>The pixel format of the image.</p>

</td>
            <td>No default</td>
        </tr><tr id="Image.type">
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The type conveys information about what is providing the pixel data. If this is not
IMAGE_TYPE_SIMPLE, it is up to the driver and buffer producer to agree on the meaning
of the value through some mechanism outside the scope of this API.</p>

</td>
            <td>No default</td>
        </tr><tr id="Image.handle">
            <td><code>handle</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A driver-defined handle to the image. Each handle must be unique.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Layer  {#Layer data-text="Layer"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=291)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Layer.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#LayerType'>LayerType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Layer.z_index">
            <td><code>z_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>z_index of the layer. See |check_configuration| and |apply_configuration|.</p>

</td>
            <td>No default</td>
        </tr><tr id="Layer.cfg">
            <td><code>cfg</code></td>
            <td>
                <code><a class='link' href='#LayerConfig'>LayerConfig</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PrimaryLayer  {#PrimaryLayer data-text="PrimaryLayer"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=230)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PrimaryLayer.image">
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PrimaryLayer.alpha_mode">
            <td><code>alpha_mode</code></td>
            <td>
                <code><a class='link' href='#Alpha'>Alpha</a></code>
            </td>
            <td><p>An ALPHA_* constant.</p>
<p>If |alpha_mode| == <code>ALPHA_DISABLED</code>, the layer is opaque and alpha_layer_val is ignored.</p>
<p>If |alpha_mode| == <code>PREMULTIPLIED</code> or <code>HW_MULTIPLY</code> and |alpha_layer_val| is NaN, the alpha
used when blending is determined by the per-pixel alpha channel.</p>
<p>If |alpha_mode| == <code>PREMULTIPLIED</code> or <code>HW_MULTIPLY</code> and |alpha_layer_val| is not NaN, the
alpha used when blending is the product of alpha_layer_val and any per-pixel alpha.
Additionally, if alpha_mode == PREMULTIPLIED, then the hardware must premultiply the color
channel with alpha_layer_val before blending.</p>
<p>If alpha_layer_val is not NaN, it will be in the range [0, 1].</p>

</td>
            <td>No default</td>
        </tr><tr id="PrimaryLayer.alpha_layer_val">
            <td><code>alpha_layer_val</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PrimaryLayer.transform_mode">
            <td><code>transform_mode</code></td>
            <td>
                <code><a class='link' href='#FrameTransform'>FrameTransform</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PrimaryLayer.src_frame">
            <td><code>src_frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
            <td><p>The source frame, where (0,0) is the top-left corner of the image. The
client guarantees that src_frame lies entirely within the image.</p>

</td>
            <td>No default</td>
        </tr><tr id="PrimaryLayer.dest_frame">
            <td><code>dest_frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
            <td><p>The destination frame, where (0,0) is the top-left corner of the
composed output. The client guarantees that dest_frame lies entirely
within the composed output.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Alpha [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Alpha}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=203)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Alpha.DISABLE">
            <td><code>DISABLE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Alpha.PREMULTIPLIED">
            <td><code>PREMULTIPLIED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Alpha.HW_MULTIPLY">
            <td><code>HW_MULTIPLY</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### Client [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Client}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=379)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Client.USE_PRIMARY">
            <td><code>USE_PRIMARY</code></td>
            <td><code>1</code></td>
            <td><p>The client should convert the corresponding layer to a primary layer.</p>

</td>
        </tr><tr id="Client.MERGE_BASE">
            <td><code>MERGE_BASE</code></td>
            <td><code>2</code></td>
            <td><p>The client should compose all layers with MERGE_BASE and MERGE_SRC into a new,
single primary layer at the MERGE_BASE layer's z-order. The driver must accept
a fullscreen layer with the default pixel format, but may accept other layer
parameters.</p>
<p>MERGE_BASE should only be set on one layer per display. If it is set on multiple
layers, the client will arbitrarily pick one and change the rest to MERGE_SRC.</p>

</td>
        </tr><tr id="Client.MERGE_SRC">
            <td><code>MERGE_SRC</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Client.FRAME_SCALE">
            <td><code>FRAME_SCALE</code></td>
            <td><code>8</code></td>
            <td><p>The client should pre-scale the image so that src_frame's dimensions are equal
to dest_frame's dimensions.</p>

</td>
        </tr><tr id="Client.SRC_FRAME">
            <td><code>SRC_FRAME</code></td>
            <td><code>16</code></td>
            <td><p>The client should pre-clip the image so that src_frame's dimensions are equal to
the image's dimensions.</p>

</td>
        </tr><tr id="Client.TRANSFORM">
            <td><code>TRANSFORM</code></td>
            <td><code>32</code></td>
            <td><p>The client should pre-apply the transformation so TRANSFORM_IDENTITY can be used.</p>

</td>
        </tr><tr id="Client.COLOR_CONVERSION">
            <td><code>COLOR_CONVERSION</code></td>
            <td><code>64</code></td>
            <td><p>The client should apply the color conversion.</p>

</td>
        </tr><tr id="Client.ALPHA">
            <td><code>ALPHA</code></td>
            <td><code>128</code></td>
            <td><p>The client should apply the alpha transformation itself.</p>

</td>
        </tr><tr id="Client.GAMMA">
            <td><code>GAMMA</code></td>
            <td><code>256</code></td>
            <td><p>The client cannot control the display gamma, and must accept
the uncalibrated output. Clients are expected to produce linear
buffers, and as such they cannot perform software gamma
correction.</p>

</td>
        </tr></table>

### ColorConversion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ColorConversion}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=322)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorConversion.PREOFFSET">
            <td><code>PREOFFSET</code></td>
            <td><code>1</code></td>
            <td><p>If set, use the 0 vector for the color conversion preoffset</p>

</td>
        </tr><tr id="ColorConversion.COEFFICIENTS">
            <td><code>COEFFICIENTS</code></td>
            <td><code>2</code></td>
            <td><p>If set, use the identity matrix for the color conversion coefficients</p>

</td>
        </tr><tr id="ColorConversion.POSTOFFSET">
            <td><code>POSTOFFSET</code></td>
            <td><code>4</code></td>
            <td><p>If set, use the 0 vector for the color conversion postoffset</p>

</td>
        </tr></table>

### ConfigDisplay [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ConfigDisplay}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=365)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConfigDisplay.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td><p>The display mode configuration is valid. Note that this is distinct from
whether or not the layer configuration is valid.</p>

</td>
        </tr><tr id="ConfigDisplay.TOO_MANY">
            <td><code>TOO_MANY</code></td>
            <td><code>1</code></td>
            <td><p>Error indicating that the hardware cannot simultaneously support the
requested number of displays.</p>

</td>
        </tr><tr id="ConfigDisplay.UNSUPPORTED_MODES">
            <td><code>UNSUPPORTED_MODES</code></td>
            <td><code>2</code></td>
            <td><p>Error indicating that the hardware cannot simultaneously support the given
set of display modes. To support a mode, the display must be able to display
a single layer with width and height equal to the requested mode and the
preferred pixel format.</p>

</td>
        </tr></table>

### FrameTransform [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FrameTransform}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=210)*

<p>Rotations are applied counter-clockwise, and are applied before reflections.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FrameTransform.IDENTITY">
            <td><code>IDENTITY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.REFLECT_X">
            <td><code>REFLECT_X</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.REFLECT_Y">
            <td><code>REFLECT_Y</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.ROT_90">
            <td><code>ROT_90</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.ROT_180">
            <td><code>ROT_180</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.ROT_270">
            <td><code>ROT_270</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.ROT_90_REFLECT_X">
            <td><code>ROT_90_REFLECT_X</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="FrameTransform.ROT_90_REFLECT_Y">
            <td><code>ROT_90_REFLECT_Y</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr></table>

### ImageType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ImageType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ImageType.SIMPLE">
            <td><code>SIMPLE</code></td>
            <td><code>0</code></td>
            <td><p>The image is linear and VMO backed.</p>

</td>
        </tr><tr id="ImageType.CAPTURE">
            <td><code>CAPTURE</code></td>
            <td><code>10</code></td>
            <td><p>The image is used for capture</p>

</td>
        </tr></table>

### LayerType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LayerType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=279)*

<p>Types of layers.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LayerType.PRIMARY">
            <td><code>PRIMARY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="LayerType.CURSOR">
            <td><code>CURSOR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="LayerType.COLOR">
            <td><code>COLOR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ModeFlag [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ModeFlag}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=299)*

<p>constants for display_config's mode_flags field</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ModeFlag.VSYNC_POSITIVE">
            <td><code>VSYNC_POSITIVE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ModeFlag.HSYNC_POSITIVE">
            <td><code>HSYNC_POSITIVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ModeFlag.INTERLACED">
            <td><code>INTERLACED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ModeFlag.ALTERNATING_VBLANK">
            <td><code>ALTERNATING_VBLANK</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ModeFlag.DOUBLE_CLOCKED">
            <td><code>DOUBLE_CLOCKED</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### LayerConfig [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LayerConfig data-text="LayerConfig"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=285)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="LayerConfig.primary">
            <td>1</td>
            <td><code>primary</code></td>
            <td>
                <code><a class='link' href='#PrimaryLayer'>PrimaryLayer</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LayerConfig.cursor">
            <td>2</td>
            <td><code>cursor</code></td>
            <td>
                <code><a class='link' href='#CursorLayer'>CursorLayer</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LayerConfig.color">
            <td>3</td>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#ColorLayer'>ColorLayer</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Panel [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Panel data-text="Panel"}
*Defined in [fuchsia.hardware.display.controller/display-controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=68)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Panel.i2c_bus_id">
            <td>1</td>
            <td><code>i2c_bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The bus_id to use to read this display's edid from the device's i2c protocol.</p>

</td>
        </tr><tr id="Panel.params">
            <td>2</td>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#DisplayParams'>DisplayParams</a></code>
            </td>
            <td><p>The display's parameters if an edid is not present.</p>

</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="INVALID_CONFIG_STAMP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=43">INVALID_CONFIG_STAMP</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="INVALID_DISPLAY_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=41">INVALID_DISPLAY_ID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="INVALID_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=42">INVALID_ID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ZxPixelFormat">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=9">ZxPixelFormat</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr><tr id="ZxUnownedHandle">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.controller/display-controller.fidl;l=11">ZxUnownedHandle</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr></table>

