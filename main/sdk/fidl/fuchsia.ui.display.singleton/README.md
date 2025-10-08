<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.display.singleton

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## DisplayPower {#DisplayPower}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=11)*
<p>Controls the power state of the default display device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### SetDisplayPower {#DisplayPower.SetDisplayPower}

<p>Set the power state of the default connected display device to <code>power_on</code>.</p>
<p>When successfull, the connected display is turned on or off. Once the
display device is turned off, <a class='link' href='../fuchsia.hardware.display/'>fuchsia.hardware.display</a>/<a class='link' href='../fuchsia.hardware.display/#Coordinator'>Coordinator</a>
clients will not receive <code>OnVsync</code> events anymore until the display device is
turned on again.</p>
<p>Fails with ZX_ERR_NOT_SUPPORTED if the connected display fails to turn on/off.</p>
<p>All display devices are turned on by default.</p>



#### Request {#DisplayPower.SetDisplayPower_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>power_on</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#DisplayPower.SetDisplayPower_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayPower_SetDisplayPower_Result'>DisplayPower_SetDisplayPower_Result</a></code>
            </td>
        </tr>
</table>

## Info {#Info}
*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=32)*
<p>Get information about Scenic's primary display.</p>


### GetMetrics {#Info.GetMetrics}




#### Request {#Info.GetMetrics_Request}

&lt;EMPTY&gt;


#### Response {#Info.GetMetrics_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Metrics'>Metrics</a></code>
            </td>
        </tr>
</table>

## VsyncSource {#VsyncSource}
*Defined in [fuchsia.ui.display.singleton/vsync_source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/vsync_source.fidl;l=10)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OnVsync {#VsyncSource.OnVsync}

<p>Notifies the client that a vsync event has occurred.</p>




#### Response {#VsyncSource.OnVsync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
        </tr>
</table>

### SetVsyncEnabled {#VsyncSource.SetVsyncEnabled}

<p>Enables or disables receiving <code>OnVsync</code> for the given display.</p>
<p>The client receives <code>OnVsync</code> callbacks iff this function is called with <code>enabled=true</code>.
Calling this with <code>enabled=false</code> stops generating callbacks. Note that there may be a
race with a server receiving this and extra <code>OnVsync</code> may be received.</p>
<p>By default, the listener is assumed to have called <code>enabled=false</code>.</p>



#### Request {#VsyncSource.SetVsyncEnabled_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>



## **STRUCTS**

### DisplayPower_SetDisplayPower_Response  {#DisplayPower_SetDisplayPower_Response data-text="DisplayPower_SetDisplayPower_Response"}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=24)*

&lt;EMPTY&gt;



## **TABLES**

### Metrics  {#Metrics data-text="Metrics"}


*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=9)*
<p>Describes the physical display, and how to map between physical and logical pixels.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metrics.extent_in_px">
<td><h3 id="Metrics.extent_in_px" class="add-link hide-from-toc">1</h3></td>
            <td><code>extent_in_px</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Same meaning as <code>horizontal_resolution</code> and <code>vertical_resolution</code>
in <code>fuchsia.hardware.display.Mode</code>. Given in physical pixels.</p>
</td>
        </tr>
        <tr id="Metrics.extent_in_mm">
<td><h3 id="Metrics.extent_in_mm" class="add-link hide-from-toc">2</h3></td>
            <td><code>extent_in_mm</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Same meaning as <code>horizontal_size_mm</code> and <code>vertical_size_mm</code>
in <code>fuchsia.hardware.display.Info</code>.</p>
</td>
        </tr>
        <tr id="Metrics.recommended_device_pixel_ratio">
<td><h3 id="Metrics.recommended_device_pixel_ratio" class="add-link hide-from-toc">3</h3></td>
            <td><code>recommended_device_pixel_ratio</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#VecF'>VecF</a></code>
            </td>
            <td><p>The number of physical pixels per &quot;logical&quot; pixel, for example as in
<code>fuchsia.ui.composition.LayoutInfo.logical_size</code>.  It provides an indication
of the size of image buffers that should be allocated.  This value would typically
be used by a component near the root of the scene graph to set a scale for the rest
of the scene beneath.</p>
</td>
        </tr>
        <tr id="Metrics.maximum_refresh_rate_in_millihertz">
<td><h3 id="Metrics.maximum_refresh_rate_in_millihertz" class="add-link hide-from-toc">4</h3></td>
            <td><code>maximum_refresh_rate_in_millihertz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum mumber of images transmitted to the display in 1000 seconds.
This is the display's maximum vertical refresh rate, in millihertz (0.001 Hz).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### DisplayPower_SetDisplayPower_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DisplayPower_SetDisplayPower_Result data-text="DisplayPower_SetDisplayPower_Result"}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=24)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayPower_SetDisplayPower_Result.response">
<td><h3 id="DisplayPower_SetDisplayPower_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DisplayPower_SetDisplayPower_Response'>DisplayPower_SetDisplayPower_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayPower_SetDisplayPower_Result.err">
<td><h3 id="DisplayPower_SetDisplayPower_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



