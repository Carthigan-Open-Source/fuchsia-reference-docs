<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.display.singleton

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## DisplayPower {#DisplayPower}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=48)*
<p>Controls the power state of the default display device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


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
*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=90)*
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
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


### GetLastVsync {#VsyncSource.GetLastVsync}

<p>Returns the most recently known VSync timestamp and estimated VSync
period, regardless of whether <code>OnVsync</code> notifications are currently
enabled.</p>
<p>On both fixed-rate and VRR displays, <code>timestamp</code> reflects the most
recently observed hardware VSync tick or frame-latch edge. On
fixed-rate displays (continuous hardware VSync ticks), while the
display is powered on, owned, and not throttled, the age of <code>timestamp</code>
is bounded by approximately one refresh period (plus delivery latency)
and <code>vsync_period</code> is continuously smoothed. On VRR displays (on-demand
hardware VSync ticks), hardware VSync ticks are disabled while no
<code>VsyncSource</code> client enables them, so <code>timestamp</code> may be stale while
idle, while <code>vsync_period</code> is updated from both observed VSync ticks
and hardware frame-latch edges.</p>
<p>Returns <code>ZX_ERR_UNAVAILABLE</code> if no display is attached or no VSync tick
or frame-latch edge has been observed yet.</p>



#### Request {#VsyncSource.GetLastVsync_Request}

&lt;EMPTY&gt;


#### Response {#VsyncSource.GetLastVsync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#VsyncSource_GetLastVsync_Result'>VsyncSource_GetLastVsync_Result</a></code>
            </td>
        </tr>
</table>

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

### DisplayPower_SetPowerMode_Response  {#DisplayPower_SetPowerMode_Response data-text="DisplayPower_SetPowerMode_Response"}
*Defined in [fuchsia.ui.display.singleton/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/power.fidl;l=61)*

&lt;EMPTY&gt;

### FrameIntervalPowerHint  {#FrameIntervalPowerHint data-text="FrameIntervalPowerHint"}
*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=18)*
<p>Maps a target presentation cadence to the physical panel's average refresh
period when panel self-refresh or frame insertion causes extra panel scans.</p>
<p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#FrameIntervalPowerHint'>FrameIntervalPowerHint</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="FrameIntervalPowerHint.frame_interval">
            <td><code>frame_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#FrameIntervalPowerHint.frame_interval'>FrameIntervalPowerHint.frame_interval</a>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="FrameIntervalPowerHint.average_refresh_period">
            <td><code>average_refresh_period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#FrameIntervalPowerHint.average_refresh_period'>FrameIntervalPowerHint.average_refresh_period</a>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NotifyExpectedPresentConfig  {#NotifyExpectedPresentConfig data-text="NotifyExpectedPresentConfig"}
*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=30)*
<p>Advance-notice parameters for waking or retiming a variable-refresh-rate
display after idle periods or cadence transitions.</p>
<p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#NotifyExpectedPresentConfig'>NotifyExpectedPresentConfig</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NotifyExpectedPresentConfig.heads_up">
            <td><code>heads_up</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#NotifyExpectedPresentConfig.heads_up'>NotifyExpectedPresentConfig.heads_up</a>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="NotifyExpectedPresentConfig.timeout">
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#NotifyExpectedPresentConfig.timeout'>NotifyExpectedPresentConfig.timeout</a>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### VsyncSource_GetLastVsync_Response  {#VsyncSource_GetLastVsync_Response data-text="VsyncSource_GetLastVsync_Response"}
*Defined in [fuchsia.ui.display.singleton/vsync_source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/vsync_source.fidl;l=50)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VsyncSource_GetLastVsync_Response.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantMono'>InstantMono</a></code>
            </td>
            <td><p>The monotonic time when the most recent observed hardware VSync
tick or frame-latch edge occurred.</p>
<p>Guaranteed to be non-negative (<code>&gt;= 0</code>).</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VsyncSource_GetLastVsync_Response.vsync_period">
            <td><code>vsync_period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>The display's current estimated VSync period, initialized from the
display's configured refresh rate and smoothed over a sliding
window of recent observed VSync intervals.</p>
<p>Guaranteed to be strictly positive (<code>&gt; 0</code>).</p>
</td>
            <td>No default</td>
        </tr>
</table>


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


*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=53)*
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
            <td><p>The number of physical pixels per "logical" pixel, for example as in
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
        <tr id="Metrics.vsync_period">
<td><h3 id="Metrics.vsync_period" class="add-link hide-from-toc">5</h3></td>
            <td><code>vsync_period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Nominal hardware VSync scheduling grid period for the active display mode.</p>
<p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#VrrConfig.vsync_period'>VrrConfig.vsync_period</a>, or
the reciprocal of <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#Mode.refresh_rate_millihertz'>Mode.refresh_rate_millihertz</a>
(<code>(1e12 / refresh_rate_millihertz)</code> nanoseconds) when omitted or on
fixed-refresh modes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="Metrics.vrr_config">
<td><h3 id="Metrics.vrr_config" class="add-link hide-from-toc">6</h3></td>
            <td><code>vrr_config</code></td>
            <td>
                <code><a class='link' href='#VrrConfig'>VrrConfig</a></code>
            </td>
            <td><p>Present iff the active display mode has
<a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#ModeFlags.VARIABLE_REFRESH_RATE'>ModeFlags.VARIABLE_REFRESH_RATE</a>.</p>
<p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#VrrConfig'>VrrConfig</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### VrrConfig  {#VrrConfig data-text="VrrConfig"}


*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=42)*
<p>Variable-refresh-rate capabilities for Scenic's primary display.</p>
<p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#VrrConfig'>VrrConfig</a>, with <code>vsync_period</code>
surfaced on <a class='link' href='#Metrics.vsync_period'>Metrics.vsync_period</a> for both fixed and variable modes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VrrConfig.min_frame_interval">
<td><h3 id="VrrConfig.min_frame_interval" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_frame_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#VrrConfig.min_frame_interval'>VrrConfig.min_frame_interval</a>.</p>
</td>
        </tr>
        <tr id="VrrConfig.frame_interval_power_hints">
<td><h3 id="VrrConfig.frame_interval_power_hints" class="add-link hide-from-toc">2</h3></td>
            <td><code>frame_interval_power_hints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FrameIntervalPowerHint'>FrameIntervalPowerHint</a>&gt;:32</code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#VrrConfig.frame_interval_power_hints'>VrrConfig.frame_interval_power_hints</a>.</p>
</td>
        </tr>
        <tr id="VrrConfig.notify_expected_present_config">
<td><h3 id="VrrConfig.notify_expected_present_config" class="add-link hide-from-toc">3</h3></td>
            <td><code>notify_expected_present_config</code></td>
            <td>
                <code><a class='link' href='#NotifyExpectedPresentConfig'>NotifyExpectedPresentConfig</a></code>
            </td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#VrrConfig.notify_expected_present_config'>VrrConfig.notify_expected_present_config</a>.</p>
</td>
        </tr>
</table>


## **UNIONS**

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

### VsyncSource_GetLastVsync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#VsyncSource_GetLastVsync_Result data-text="VsyncSource_GetLastVsync_Result"}
*Defined in [fuchsia.ui.display.singleton/vsync_source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/vsync_source.fidl;l=50)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="VsyncSource_GetLastVsync_Result.response">
<td><h3 id="VsyncSource_GetLastVsync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VsyncSource_GetLastVsync_Response'>VsyncSource_GetLastVsync_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="VsyncSource_GetLastVsync_Result.err">
<td><h3 id="VsyncSource_GetLastVsync_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_COUNT_FRAME_INTERVAL_POWER_HINTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=11">MAX_COUNT_FRAME_INTERVAL_POWER_HINTS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maps to <a class='link' href='../fuchsia.hardware.display.types/'>fuchsia.hardware.display.types</a>/<a class='link' href='../fuchsia.hardware.display.types/#MAX_COUNT_FRAME_INTERVAL_POWER_HINTS'>MAX_COUNT_FRAME_INTERVAL_POWER_HINTS</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
