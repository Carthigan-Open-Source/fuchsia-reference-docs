[TOC]

# fuchsia.accessibility


## **PROTOCOLS**

## ColorTransformHandler {#ColorTransformHandler}
*Defined in [fuchsia.accessibility/color_transform.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.accessibility/color_transform.fidl#42)*

<p>Handler implemented by the owner of the presentation. Accessibility manager uses this protocol
to make changes to the screen's color transform.</p>

### SetColorTransformConfiguration {#SetColorTransformConfiguration}

<p>Called when the color transform configuration has changed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#ColorTransformConfiguration'>ColorTransformConfiguration</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## ColorTransform {#ColorTransform}
*Defined in [fuchsia.accessibility/color_transform.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.accessibility/color_transform.fidl#50)*

<p>Allows a presentation owner to register a handler for color transforms. This API is implemented
by the Accessibility manager and called by Root Presenter.</p>

### RegisterColorTransformHandler {#RegisterColorTransformHandler}

<p>Registers a handler for changes in the color transform configuration.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#ColorTransformHandler'>ColorTransformHandler</a></code>
            </td>
        </tr></table>



## MagnificationHandler {#MagnificationHandler}
*Defined in [fuchsia.accessibility/magnifier.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.accessibility/magnifier.fidl#9)*

<p>Exposes a privileged magnifier API for camera control, typically on a
|fuchsia.ui.policy.Presentation|.</p>

### SetClipSpaceTransform {#SetClipSpaceTransform}

<p>Sets clip-space x-offset, y-offset, and scale for the presentation.
x and y are in Vulkan NDC and are applied after scaling, which occurs
about the center of the presentation. The callback indicates when the
update has been presented. The identity transform (0, 0, 1) is the
natural state.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Magnifier {#Magnifier}
*Defined in [fuchsia.accessibility/magnifier.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.accessibility/magnifier.fidl#19)*


### RegisterHandler {#RegisterHandler}

<p>Registers the camera control to be used for applying magnification. If
a previous handler had been registered, that handler is dropped.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#MagnificationHandler'>MagnificationHandler</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*generated*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#ColorTransformConfiguration'>ColorTransformConfiguration</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*generated*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#ColorTransformHandler'>ColorTransformHandler</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*generated*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>scale</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*generated*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#MagnificationHandler'>MagnificationHandler</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ColorCorrectionMode {#ColorCorrectionMode}
Type: <code>uint32</code>

*Defined in [fuchsia.accessibility/color_transform.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.accessibility/color_transform.fidl#8)*

<p>Specifies color correction mode.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>DISABLED</code></td>
            <td><code>0</code></td>
            <td><p>No color correction.</p>
</td>
        </tr><tr>
            <td><code>CORRECT_PROTANOMALY</code></td>
            <td><code>1</code></td>
            <td><p>Color correction for protanomaly (red-green -- reduced sensitivity to red light).</p>
</td>
        </tr><tr>
            <td><code>CORRECT_DEUTERANOMALY</code></td>
            <td><code>2</code></td>
            <td><p>Color correction for deuteranomaly (red-green -- reduced sensitivity to green light).</p>
</td>
        </tr><tr>
            <td><code>CORRECT_TRITANOMALY</code></td>
            <td><code>3</code></td>
            <td><p>Color correction for tritanomaly (blue-yellow -- reduced sensitivity to blue light).</p>
</td>
        </tr></table>



## **TABLES**

### ColorTransformConfiguration {#ColorTransformConfiguration}


*Defined in [fuchsia.accessibility/color_transform.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.accessibility/color_transform.fidl#25)*

<p>The current configuration for accessibility color transforms, which includes color inversion and
color correction. This always includes the matrix required to apply the appropriate transforms.
Color correction and color inversion may be active simultaneously.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>color_inversion_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When color_inversion_enabled is true, certain colors are inverted across the entire screen.
If this field is omitted behavior should remain unchanged.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>color_correction</code></td>
            <td>
                <code><a class='link' href='#ColorCorrectionMode'>ColorCorrectionMode</a></code>
            </td>
            <td><p>When color_correction is set to DISABLED, colors are displayed normally. When
color_correction has different value, colors are modified to correct for the specified type
of color blindness. If this field is omitted behavior should remain unchanged.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>color_adjustment_matrix</code></td>
            <td>
                <code>float32[9]</code>
            </td>
            <td><p>3x3 Matrix in row-major form which will be used by root presenter to apply color correction
and color inversion, or a combination fo the two. This field should always be set.</p>
</td>
        </tr></table>











