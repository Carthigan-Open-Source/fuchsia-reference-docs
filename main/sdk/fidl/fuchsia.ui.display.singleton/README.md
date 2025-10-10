<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.display.singleton

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## DisplayPower {#DisplayPower}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=48)*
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

### SetPowerMode {#DisplayPower.SetPowerMode}

<p>Set the power state of the default connected display device to <code>power_mode</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code>: There is no connected display.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The default connected display driver or hardware
does not support the requested power mode.</li>
<li><code>ZX_ERR_INTERNAL</code>: Operation failed for another reason.</li>
</ul>



#### Request {#DisplayPower.SetPowerMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>power_mode</code></td>
            <td>
                <code><a class='link' href='#PowerMode'>PowerMode</a></code>
            </td>
        </tr>
</table>


#### Response {#DisplayPower.SetPowerMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DisplayPower_SetPowerMode_Result'>DisplayPower_SetPowerMode_Result</a></code>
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
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=75)*

&lt;EMPTY&gt;

### DisplayPower_SetPowerMode_Response  {#DisplayPower_SetPowerMode_Response data-text="DisplayPower_SetPowerMode_Response"}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=61)*

&lt;EMPTY&gt;


## **ENUMS**

### PowerMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerMode data-text="PowerMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=10)*
<p>The power mode of the display hardware.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerMode.OFF">
<td><h3 id="PowerMode.OFF" class="add-link hide-from-toc">OFF</h3></td>
            <td><code>0</code></td>
            <td><p>The display is powered off. The hardware will not apply new display
configs nor generate new VSync events.</p>
<p>All display devices must support this power mode.</p>
</td>
        </tr>
        <tr id="PowerMode.ON">
<td><h3 id="PowerMode.ON" class="add-link hide-from-toc">ON</h3></td>
            <td><code>1</code></td>
            <td><p>The display is fully powered on.</p>
<p>All display devices must support this power mode.</p>
</td>
        </tr>
        <tr id="PowerMode.DOZE">
<td><h3 id="PowerMode.DOZE" class="add-link hide-from-toc">DOZE</h3></td>
            <td><code>2</code></td>
            <td><p>The display is powered on and configured in a low power state that
is suitable for presenting ambient information to the user,
possibly with lower fidelity than ON, but with greater efficiency.</p>
<p>A display device must support both <code>DOZE</code> and <code>DOZE_SUSPEND</code> power
modes, or neither.</p>
</td>
        </tr>
        <tr id="PowerMode.DOZE_SUSPEND">
<td><h3 id="PowerMode.DOZE_SUSPEND" class="add-link hide-from-toc">DOZE_SUSPEND</h3></td>
            <td><code>3</code></td>
            <td><p>The display is configured as the same state in DOZE but may stop
applying display updates from the client.</p>
<p>This is effectively a hint to the device that drawing to the display
has been suspended and that the device must remain in a low power state
and continue displaying its current contents indefinitely until the
power mode changes.</p>
<p>A display device must support both <code>DOZE</code> and <code>DOZE_SUSPEND</code> power
modes, or neither. When both modes are supported, the display device
is allowed to not use the hint above, in which case <code>DOZE_SUSPEND</code>
is identical to <code>DOZE</code>.</p>
</td>
        </tr>
</table>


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
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=75)*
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

### DisplayPower_SetPowerMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DisplayPower_SetPowerMode_Result data-text="DisplayPower_SetPowerMode_Result"}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=61)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayPower_SetPowerMode_Result.response">
<td><h3 id="DisplayPower_SetPowerMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DisplayPower_SetPowerMode_Response'>DisplayPower_SetPowerMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayPower_SetPowerMode_Result.err">
<td><h3 id="DisplayPower_SetPowerMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DisplayPower_SetPowerMode_Result.framework_err">
<td><h3 id="DisplayPower_SetPowerMode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



