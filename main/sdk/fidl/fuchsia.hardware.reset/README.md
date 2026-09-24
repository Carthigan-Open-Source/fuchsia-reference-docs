<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.reset

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Reset {#Reset}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=9)*


### Assert {#Reset.Assert}

<p>Asserts the reset pin and leaves it asserted until <code>Deassert</code> is called.</p>



#### Request {#Reset.Assert_Request}

&lt;EMPTY&gt;


#### Response {#Reset.Assert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reset_Assert_Result'>Reset_Assert_Result</a></code>
            </td>
        </tr>
</table>

### Deassert {#Reset.Deassert}

<p>Deasserts the reset pin.</p>



#### Request {#Reset.Deassert_Request}

&lt;EMPTY&gt;


#### Response {#Reset.Deassert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reset_Deassert_Result'>Reset_Deassert_Result</a></code>
            </td>
        </tr>
</table>

### Status {#Reset.Status}




#### Request {#Reset.Status_Request}

&lt;EMPTY&gt;


#### Response {#Reset.Status_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reset_Status_Result'>Reset_Status_Result</a></code>
            </td>
        </tr>
</table>

### Toggle {#Reset.Toggle}

<p>These methods assert the pin, wait a predetermined amount of time, and then deassert the
pin. The difference between <code>Toggle</code> and <code>ToggleWithTimeout</code> is that <code>Toggle</code> defers to the
Reset driver to choose the timeout duration and <code>ToggleWithTimeout</code> allows the client to
specify the timeout.</p>



#### Request {#Reset.Toggle_Request}

&lt;EMPTY&gt;


#### Response {#Reset.Toggle_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reset_Toggle_Result'>Reset_Toggle_Result</a></code>
            </td>
        </tr>
</table>

### ToggleWithTimeout {#Reset.ToggleWithTimeout}




#### Request {#Reset.ToggleWithTimeout_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
</table>


#### Response {#Reset.ToggleWithTimeout_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Reset_ToggleWithTimeout_Result'>Reset_ToggleWithTimeout_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Reset_Assert_Response  {#Reset_Assert_Response data-text="Reset_Assert_Response"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=11)*

&lt;EMPTY&gt;

### Reset_Deassert_Response  {#Reset_Deassert_Response data-text="Reset_Deassert_Response"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=14)*

&lt;EMPTY&gt;

### Reset_Status_Response  {#Reset_Status_Response data-text="Reset_Status_Response"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=26)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Reset_Status_Response.asserted">
            <td><code>asserted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Reset_ToggleWithTimeout_Response  {#Reset_ToggleWithTimeout_Response data-text="Reset_ToggleWithTimeout_Response"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=23)*

&lt;EMPTY&gt;

### Reset_Toggle_Response  {#Reset_Toggle_Response data-text="Reset_Toggle_Response"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=20)*

&lt;EMPTY&gt;



## **TABLES**

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.reset/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/metadata.fidl;l=16)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.controller_id">
<td><h3 id="Metadata.controller_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>controller_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Reset toggles are keyed by two properties: controller_id and reset_id.
This controller_id is provided to the reset driver by its parent and should
be used when creating child devices.</p>
</td>
        </tr>
        <tr id="Metadata.resets">
<td><h3 id="Metadata.resets" class="add-link hide-from-toc">2</h3></td>
            <td><code>resets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ResetDescriptor'>ResetDescriptor</a>&gt;</code>
            </td>
            <td><p>List of resets that this controller manages.
This is used to pass the list of valid reset IDs to the driver.</p>
</td>
        </tr>
</table>

### ResetDescriptor  {#ResetDescriptor data-text="ResetDescriptor"}


*Defined in [fuchsia.hardware.reset/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/metadata.fidl;l=8)*
<p>Describes a reset line managed by the controller.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ResetDescriptor.reset_id">
<td><h3 id="ResetDescriptor.reset_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>reset_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The hardware-specific ID for this reset line.</p>
</td>
        </tr>
        <tr id="ResetDescriptor.id">
<td><h3 id="ResetDescriptor.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The unique node ID / global ID for this reset line.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Reset_Assert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reset_Assert_Result data-text="Reset_Assert_Result"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=11)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reset_Assert_Result.response">
<td><h3 id="Reset_Assert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reset_Assert_Response'>Reset_Assert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Assert_Result.err">
<td><h3 id="Reset_Assert_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Assert_Result.framework_err">
<td><h3 id="Reset_Assert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Reset_Deassert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reset_Deassert_Result data-text="Reset_Deassert_Result"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=14)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reset_Deassert_Result.response">
<td><h3 id="Reset_Deassert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reset_Deassert_Response'>Reset_Deassert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Deassert_Result.err">
<td><h3 id="Reset_Deassert_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Deassert_Result.framework_err">
<td><h3 id="Reset_Deassert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Reset_Status_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reset_Status_Result data-text="Reset_Status_Result"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reset_Status_Result.response">
<td><h3 id="Reset_Status_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reset_Status_Response'>Reset_Status_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Status_Result.err">
<td><h3 id="Reset_Status_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Status_Result.framework_err">
<td><h3 id="Reset_Status_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Reset_ToggleWithTimeout_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reset_ToggleWithTimeout_Result data-text="Reset_ToggleWithTimeout_Result"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reset_ToggleWithTimeout_Result.response">
<td><h3 id="Reset_ToggleWithTimeout_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reset_ToggleWithTimeout_Response'>Reset_ToggleWithTimeout_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_ToggleWithTimeout_Result.err">
<td><h3 id="Reset_ToggleWithTimeout_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_ToggleWithTimeout_Result.framework_err">
<td><h3 id="Reset_ToggleWithTimeout_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Reset_Toggle_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Reset_Toggle_Result data-text="Reset_Toggle_Result"}
*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=20)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Reset_Toggle_Result.response">
<td><h3 id="Reset_Toggle_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reset_Toggle_Response'>Reset_Toggle_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Toggle_Result.err">
<td><h3 id="Reset_Toggle_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Reset_Toggle_Result.framework_err">
<td><h3 id="Reset_Toggle_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.reset/reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=31)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="reset">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.reset/reset.fidl;l=32">reset</a></td>
            <td>
                <code>fuchsia.hardware.reset/Reset</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
