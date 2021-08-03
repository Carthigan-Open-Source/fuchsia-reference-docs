<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.accessibility



## **PROTOCOLS**

## ColorTransform {#ColorTransform}
*Defined in [fuchsia.accessibility/color_transform.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.accessibility/color_transform.fidl;l=64)*

<p>Allows a presentation owner to register a handler for color transforms. This API is implemented
by the Accessibility manager and called by Root Presenter.</p>


### RegisterColorTransformHandler {#ColorTransform.RegisterColorTransformHandler}

<p>Registers a handler for changes in the color transform configuration.</p>


#### Request {#ColorTransform.RegisterColorTransformHandler_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#ColorTransformHandler'>ColorTransformHandler</a></code>
            </td>
        </tr></table>



## ColorTransformHandler {#ColorTransformHandler}
*Defined in [fuchsia.accessibility/color_transform.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.accessibility/color_transform.fidl;l=54)*

<p>Handler implemented by the owner of the presentation. Accessibility manager uses this protocol
to make changes to the screen's color transform.</p>


### SetColorTransformConfiguration {#ColorTransformHandler.SetColorTransformConfiguration}

<p>Called when the color transform configuration has changed.</p>


#### Request {#ColorTransformHandler.SetColorTransformConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#ColorTransformConfiguration'>ColorTransformConfiguration</a></code>
            </td>
        </tr></table>


#### Response {#ColorTransformHandler.SetColorTransformConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## MagnificationHandler {#MagnificationHandler}
*Defined in [fuchsia.accessibility/magnifier.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.accessibility/magnifier.fidl;l=8)*

<p>Exposes a privileged magnifier API for camera control, typically on a
<code>fuchsia.ui.policy.Presentation</code>.</p>


### SetClipSpaceTransform {#MagnificationHandler.SetClipSpaceTransform}

<p>Sets clip-space x-offset, y-offset, and scale for the presentation.
x and y are in Vulkan NDC and are applied after scaling, which occurs
about the center of the presentation. The callback indicates when the
update has been presented. The identity transform (0, 0, 1) is the
natural state.</p>


#### Request {#MagnificationHandler.SetClipSpaceTransform_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>scale</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response {#MagnificationHandler.SetClipSpaceTransform_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Magnifier {#Magnifier}
*Defined in [fuchsia.accessibility/magnifier.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.accessibility/magnifier.fidl;l=22)*



### RegisterHandler {#Magnifier.RegisterHandler}

<p>Registers the camera control to be used for applying magnification. If
a previous handler had been registered, that handler is dropped.</p>


#### Request {#Magnifier.RegisterHandler_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#MagnificationHandler'>MagnificationHandler</a></code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### ColorCorrectionMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ColorCorrectionMode}
Type: <code>uint32</code>

*Defined in [fuchsia.accessibility/color_transform.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.accessibility/color_transform.fidl;l=7)*

<p>Specifies color correction mode.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorCorrectionMode.DISABLED">
            <td><code>DISABLED</code></td>
            <td><code>0</code></td>
            <td><p>No color correction.</p>

</td>
        </tr><tr id="ColorCorrectionMode.CORRECT_PROTANOMALY">
            <td><code>CORRECT_PROTANOMALY</code></td>
            <td><code>1</code></td>
            <td><p>Color correction for protanomaly (red-green -- reduced sensitivity to red light).</p>

</td>
        </tr><tr id="ColorCorrectionMode.CORRECT_DEUTERANOMALY">
            <td><code>CORRECT_DEUTERANOMALY</code></td>
            <td><code>2</code></td>
            <td><p>Color correction for deuteranomaly (red-green -- reduced sensitivity to green light).</p>

</td>
        </tr><tr id="ColorCorrectionMode.CORRECT_TRITANOMALY">
            <td><code>CORRECT_TRITANOMALY</code></td>
            <td><code>3</code></td>
            <td><p>Color correction for tritanomaly (blue-yellow -- reduced sensitivity to blue light).</p>

</td>
        </tr></table>



## **TABLES**

### ColorTransformConfiguration  {#ColorTransformConfiguration data-text="ColorTransformConfiguration"}


*Defined in [fuchsia.accessibility/color_transform.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.accessibility/color_transform.fidl;l=29)*

<p>The current configuration for accessibility color transforms, which includes color inversion and
color correction. This always includes the matrix required to apply the appropriate transforms.
Color correction and color inversion may be active simultaneously.</p>
<p>For original RGB value (r, g, b) (each component ranged between 0 and 1), the RGB value of
corrected color (r', g', b') is
(r', g', b') = color_adjustment_post_offset
+ color_adjustment_matrix . ((r, g, b) + color_adjustment_pre_offset).</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ColorTransformConfiguration.color_inversion_enabled">
            <td>1</td>
            <td><code>color_inversion_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When color_inversion_enabled is true, certain colors are inverted across the entire screen.
If this field is omitted behavior should remain unchanged.</p>

</td>
        </tr><tr id="ColorTransformConfiguration.color_correction">
            <td>2</td>
            <td><code>color_correction</code></td>
            <td>
                <code><a class='link' href='#ColorCorrectionMode'>ColorCorrectionMode</a></code>
            </td>
            <td><p>When color_correction is set to DISABLED, colors are displayed normally. When
color_correction has different value, colors are modified to correct for the specified type
of color blindness. If this field is omitted behavior should remain unchanged.</p>

</td>
        </tr><tr id="ColorTransformConfiguration.color_adjustment_matrix">
            <td>3</td>
            <td><code>color_adjustment_matrix</code></td>
            <td>
                <code>float32[9]</code>
            </td>
            <td><p>3x3 Matrix in row-major form which will be used by root presenter to apply color correction
and color inversion, or a combination fo the two. This field should always be set.</p>

</td>
        </tr><tr id="ColorTransformConfiguration.color_adjustment_pre_offset">
            <td>4</td>
            <td><code>color_adjustment_pre_offset</code></td>
            <td>
                <code>float32[3]</code>
            </td>
            <td><p>3x1 vector which is used by root presenter as an offset added to the original RGB color,
before it multiplies with the |color_adjustment_matrix|. This field should always be set.</p>

</td>
        </tr><tr id="ColorTransformConfiguration.color_adjustment_post_offset">
            <td>5</td>
            <td><code>color_adjustment_post_offset</code></td>
            <td>
                <code>float32[3]</code>
            </td>
            <td><p>3x1 vector which is used by root presenter as an offset added to the multiplied result
of |color_adjustment_matrix| and original RGB color. This field should always be set.</p>

</td>
        </tr></table>









