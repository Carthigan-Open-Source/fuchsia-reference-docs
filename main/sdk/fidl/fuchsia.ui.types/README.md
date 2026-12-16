<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.types

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>



## **STRUCTS**

### ColorRgb  {#ColorRgb data-text="ColorRgb"}
*Defined in [fuchsia.ui.types/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.types/types.fidl;l=19)*
<p>Represents a color without alpha channel. Range per channel is usually
between 0.0 and 1.0.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ColorRgb.red">
            <td><code>red</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgb.green">
            <td><code>green</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgb.blue">
            <td><code>blue</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ColorRgba  {#ColorRgba data-text="ColorRgba"}
*Defined in [fuchsia.ui.types/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.types/types.fidl;l=10)*
<p>Represents a color. Interfaces that use this struct should document whether
or not the floats have been premultiplied by alpha. Range per channel is
usually between 0.0 and 1.0.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ColorRgba.red">
            <td><code>red</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgba.green">
            <td><code>green</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgba.blue">
            <td><code>blue</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgba.alpha">
            <td><code>alpha</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>






