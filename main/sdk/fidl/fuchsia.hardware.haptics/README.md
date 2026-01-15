<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.haptics

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=10)*


### GetProperties {#Device.GetProperties}

<p>Returns the haptics-related properties of the haptics device.</p>



#### Request {#Device.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Result'>Device_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### PlayVibration {#Device.PlayVibration}

<p>Play a constant vibration for a period of time. Returns an error if a vibration is currently
playing.</p>
<p>Function does not return until the vibration has completed.</p>



#### Request {#Device.PlayVibration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.PlayVibration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_PlayVibration_Result'>Device_PlayVibration_Result</a></code>
            </td>
        </tr>
</table>

### SetAmplitude {#Device.SetAmplitude}

<p>Alters the gain on vibrations played in the future.</p>



#### Request {#Device.SetAmplitude_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>amplitude</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetAmplitude_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetAmplitude_Result'>Device_SetAmplitude_Result</a></code>
            </td>
        </tr>
</table>

### StartVibration {#Device.StartVibration}

<p>Deprecated. Do not use.
TODO(b/419629139): Remove once no longer used.</p>



#### Request {#Device.StartVibration_Request}

&lt;EMPTY&gt;


#### Response {#Device.StartVibration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StartVibration_Result'>Device_StartVibration_Result</a></code>
            </td>
        </tr>
</table>

### StopVibration {#Device.StopVibration}

<p>Stops the vibration that is currently playing. Does nothing if there isn't a vibration
currently playing.</p>
<p>Function does not return until the vibration has stopped and its corresponding FIDL request
to play the vibration has completed.</p>



#### Request {#Device.StopVibration_Request}

&lt;EMPTY&gt;


#### Response {#Device.StopVibration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StopVibration_Result'>Device_StopVibration_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetProperties_Response  {#Device_GetProperties_Response data-text="Device_GetProperties_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=40)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetProperties_Response.fundamental_resonant_frequency_hz">
            <td><code>fundamental_resonant_frequency_hz</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The fundamental resonant frequency (F0) (in hertz) of the haptics device. Also known as
F0.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetProperties_Response.quality_factor">
            <td><code>quality_factor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The quality factor of the haptics device. Also known as the Q factor.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_PlayVibration_Response  {#Device_PlayVibration_Response data-text="Device_PlayVibration_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=22)*

&lt;EMPTY&gt;

### Device_SetAmplitude_Response  {#Device_SetAmplitude_Response data-text="Device_SetAmplitude_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=37)*

&lt;EMPTY&gt;

### Device_StartVibration_Response  {#Device_StartVibration_Response data-text="Device_StartVibration_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=13)*

&lt;EMPTY&gt;

### Device_StopVibration_Response  {#Device_StopVibration_Response data-text="Device_StopVibration_Response"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=29)*

&lt;EMPTY&gt;




## **UNIONS**

### Device_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetProperties_Result data-text="Device_GetProperties_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=40)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetProperties_Result.response">
<td><h3 id="Device_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Response'>Device_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetProperties_Result.err">
<td><h3 id="Device_GetProperties_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetProperties_Result.framework_err">
<td><h3 id="Device_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_PlayVibration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_PlayVibration_Result data-text="Device_PlayVibration_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=22)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_PlayVibration_Result.response">
<td><h3 id="Device_PlayVibration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_PlayVibration_Response'>Device_PlayVibration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayVibration_Result.err">
<td><h3 id="Device_PlayVibration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PlayVibration_Result.framework_err">
<td><h3 id="Device_PlayVibration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetAmplitude_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetAmplitude_Result data-text="Device_SetAmplitude_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetAmplitude_Result.response">
<td><h3 id="Device_SetAmplitude_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetAmplitude_Response'>Device_SetAmplitude_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetAmplitude_Result.err">
<td><h3 id="Device_SetAmplitude_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetAmplitude_Result.framework_err">
<td><h3 id="Device_SetAmplitude_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StartVibration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_StartVibration_Result data-text="Device_StartVibration_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=13)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StartVibration_Result.response">
<td><h3 id="Device_StartVibration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StartVibration_Response'>Device_StartVibration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartVibration_Result.err">
<td><h3 id="Device_StartVibration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartVibration_Result.framework_err">
<td><h3 id="Device_StartVibration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StopVibration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_StopVibration_Result data-text="Device_StopVibration_Result"}
*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=29)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StopVibration_Result.response">
<td><h3 id="Device_StopVibration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StopVibration_Response'>Device_StopVibration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StopVibration_Result.err">
<td><h3 id="Device_StopVibration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StopVibration_Result.framework_err">
<td><h3 id="Device_StopVibration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.haptics/haptics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=50)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.haptics/haptics.fidl;l=51">device</a></td>
            <td>
                <code>fuchsia.hardware.haptics/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
