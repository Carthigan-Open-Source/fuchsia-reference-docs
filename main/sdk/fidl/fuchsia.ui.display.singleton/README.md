<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.display.singleton

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## Info {#Info}
*Defined in [fuchsia.ui.display.singleton/info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.display.singleton/info.fidl;l=28)*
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
</table>




