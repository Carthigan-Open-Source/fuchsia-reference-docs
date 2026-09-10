<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.scenic

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span> <span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### ScreenshotData [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenshotData data-text="ScreenshotData"}
*Defined in [fuchsia.ui.scenic/scenic.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.scenic/scenic.fidl;l=12)*
<p>Scenic.TakeScreenshot() returns a raw BGRA formatted image in
sRGB color space and with a non-linear transfer function in this
struct.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ScreenshotData.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images/'>fuchsia.images</a>/<a class='link' href='../fuchsia.images/#ImageInfo'>ImageInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ScreenshotData.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>






