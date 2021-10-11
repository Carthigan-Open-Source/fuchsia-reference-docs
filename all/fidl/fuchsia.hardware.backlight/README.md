<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.backlight



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=21)*



### GetMaxAbsoluteBrightness {#Device.GetMaxAbsoluteBrightness}

<p>Gets the maximum supported backlight brightness in nits, if known.
Otherwise returns error ZX_ERR_NOT_SUPPORTED.</p>


#### Request {#Device.GetMaxAbsoluteBrightness_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetMaxAbsoluteBrightness_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetMaxAbsoluteBrightness_Result'>Device_GetMaxAbsoluteBrightness_Result</a></code>
            </td>
        </tr></table>

### GetNormalizedBrightnessScale {#Device.GetNormalizedBrightnessScale}

<p>Gets the current normalized brightness scale as a percentage value in
[0.0, 1.0].</p>


#### Request {#Device.GetNormalizedBrightnessScale_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetNormalizedBrightnessScale_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetNormalizedBrightnessScale_Result'>Device_GetNormalizedBrightnessScale_Result</a></code>
            </td>
        </tr></table>

### GetStateAbsolute {#Device.GetStateAbsolute}

<p>Gets the current backlight brightness in nits</p>


#### Request {#Device.GetStateAbsolute_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetStateAbsolute_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetStateAbsolute_Result'>Device_GetStateAbsolute_Result</a></code>
            </td>
        </tr></table>

### GetStateNormalized {#Device.GetStateNormalized}

<p>Gets the current backlight brightness as a percentage value between 0.0
and 1.0</p>


#### Request {#Device.GetStateNormalized_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetStateNormalized_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetStateNormalized_Result'>Device_GetStateNormalized_Result</a></code>
            </td>
        </tr></table>

### SetNormalizedBrightnessScale {#Device.SetNormalizedBrightnessScale}

<p>Scales the maximum normalized brightness by a percentage value in
[0.0, 1.0], if supported. Otherwise returns error ZX_ERR_NOT_SUPPORTED.
Values passed to SetStateNormalized will correspond to a maximum
brightness of scale * GetMaxAbsoluteBrightness(). Calling this may
change the current absolute brightness.</p>


#### Request {#Device.SetNormalizedBrightnessScale_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scale</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>


#### Response {#Device.SetNormalizedBrightnessScale_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_SetNormalizedBrightnessScale_Result'>Device_SetNormalizedBrightnessScale_Result</a></code>
            </td>
        </tr></table>

### SetStateAbsolute {#Device.SetStateAbsolute}

<p>Sets the current backlight brightness in nits. Not affected by the scale
set by SetNormalizedBrightnessScale.</p>


#### Request {#Device.SetStateAbsolute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
        </tr></table>


#### Response {#Device.SetStateAbsolute_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_SetStateAbsolute_Result'>Device_SetStateAbsolute_Result</a></code>
            </td>
        </tr></table>

### SetStateNormalized {#Device.SetStateNormalized}

<p>Sets the current backlight brightness as a percentage value between 0.0
and 1.0</p>


#### Request {#Device.SetStateNormalized_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
        </tr></table>


#### Response {#Device.SetStateNormalized_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_SetStateNormalized_Result'>Device_SetStateNormalized_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_GetMaxAbsoluteBrightness_Response  {#Device_GetMaxAbsoluteBrightness_Response data-text="Device_GetMaxAbsoluteBrightness_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=47)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetMaxAbsoluteBrightness_Response.max_brightness">
            <td><code>max_brightness</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetNormalizedBrightnessScale_Response  {#Device_GetNormalizedBrightnessScale_Response data-text="Device_GetNormalizedBrightnessScale_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=62)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetNormalizedBrightnessScale_Response.scale">
            <td><code>scale</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetStateAbsolute_Response  {#Device_GetStateAbsolute_Response data-text="Device_GetStateAbsolute_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=35)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetStateAbsolute_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetStateNormalized_Response  {#Device_GetStateNormalized_Response data-text="Device_GetStateNormalized_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=24)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetStateNormalized_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_SetNormalizedBrightnessScale_Response  {#Device_SetNormalizedBrightnessScale_Response data-text="Device_SetNormalizedBrightnessScale_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=58)*




&lt;EMPTY&gt;

### Device_SetStateAbsolute_Response  {#Device_SetStateAbsolute_Response data-text="Device_SetStateAbsolute_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=43)*




&lt;EMPTY&gt;

### Device_SetStateNormalized_Response  {#Device_SetStateNormalized_Response data-text="Device_SetStateNormalized_Response"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=32)*




&lt;EMPTY&gt;

### State  {#State data-text="State"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=7)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="State.backlight_on">
            <td><code>backlight_on</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="State.brightness">
            <td><code>brightness</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p><code>brightness</code> can either be:</p>
<ol>
<li>The unitless brightness value on a linear scale where 0.0 is the minimum
brightness and 1.0 is the maximum brightness - represents the current /
desired brightness as a percentage within the supported range. Used
by the <code>GetStateNormalized</code> / <code>SetStateNormalized</code> calls. The maximum
brightness that can be set using <code>SetStateNormalized</code> is
GetBrightnessScale() * GetMaxAbsoluteBrightness().</li>
<li>Absolute brightness in nits. Used by the <code>GetStateAbsolute</code> /
<code>SetStateAbsolute</code> calls.</li>
</ol>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_GetMaxAbsoluteBrightness_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetMaxAbsoluteBrightness_Result data-text="Device_GetMaxAbsoluteBrightness_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=47)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetMaxAbsoluteBrightness_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetMaxAbsoluteBrightness_Response'>Device_GetMaxAbsoluteBrightness_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetMaxAbsoluteBrightness_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetNormalizedBrightnessScale_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetNormalizedBrightnessScale_Result data-text="Device_GetNormalizedBrightnessScale_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=62)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetNormalizedBrightnessScale_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetNormalizedBrightnessScale_Response'>Device_GetNormalizedBrightnessScale_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetNormalizedBrightnessScale_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetStateAbsolute_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetStateAbsolute_Result data-text="Device_GetStateAbsolute_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=35)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetStateAbsolute_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetStateAbsolute_Response'>Device_GetStateAbsolute_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetStateAbsolute_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetStateNormalized_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetStateNormalized_Result data-text="Device_GetStateNormalized_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=24)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetStateNormalized_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetStateNormalized_Response'>Device_GetStateNormalized_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetStateNormalized_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_SetNormalizedBrightnessScale_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_SetNormalizedBrightnessScale_Result data-text="Device_SetNormalizedBrightnessScale_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=58)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_SetNormalizedBrightnessScale_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetNormalizedBrightnessScale_Response'>Device_SetNormalizedBrightnessScale_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_SetNormalizedBrightnessScale_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_SetStateAbsolute_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_SetStateAbsolute_Result data-text="Device_SetStateAbsolute_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=43)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_SetStateAbsolute_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetStateAbsolute_Response'>Device_SetStateAbsolute_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_SetStateAbsolute_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_SetStateNormalized_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_SetStateNormalized_Result data-text="Device_SetStateNormalized_Result"}
*Defined in [fuchsia.hardware.backlight/backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.backlight/backlight.fidl;l=32)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_SetStateNormalized_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetStateNormalized_Response'>Device_SetStateNormalized_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_SetStateNormalized_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







