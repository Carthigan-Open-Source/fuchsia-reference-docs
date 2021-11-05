<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.display.clamprgb



## **PROTOCOLS**

## DisplayClampRgbImpl {#DisplayClampRgbImpl}
*Defined in [fuchsia.hardware.display.clamprgb/display-clamprgb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.display.clamprgb/display-clamprgb.fidl;l=14)*

<p>This is an experimental API meant to address a hardware issue where RGB channels need to get
clamped in order to reduce backlight bleeding. This API is not guaranteed to be stable
and future support for this API is not guaranteed. This protocol should not be included as
part of the SDK.</p>


### SetMinimumRgb {#DisplayClampRgbImpl.SetMinimumRgb}

<p>Set the minimum value of rgb channels. Value range [0 255] inclusive</p>


#### Request {#DisplayClampRgbImpl.SetMinimumRgb_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>minimum_rgb</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#DisplayClampRgbImpl.SetMinimumRgb_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













