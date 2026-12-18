<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.clockimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>


## **PROTOCOLS**

## ClockImpl {#ClockImpl}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=55)*
<p>Low-level provider interface for clock drivers.</p>
<p>Each per-clock method mirrors <a class='link' href='../fuchsia.hardware.clock/'>fuchsia.hardware.clock</a>/<a class='link' href='../fuchsia.hardware.clock/#Clock'>Clock</a> with an added
<code>id</code> parameter selecting the target clock. Idempotent per-connection voting
and retaining votes across closed connections belong to <code>Clock</code>, not
<code>ClockImpl</code>. See <code>Clock</code> for methods other than <code>Enable</code>, <code>Disable</code>, and
<code>IsEnabled</code>.</p>
<p>Providers may track a per-clock enable count shared across connections.
Callers must pair every successful <code>Enable</code> with a <code>Disable</code>, including
<a class='link' href='../fuchsia.hardware.clockimpl/'>fuchsia.hardware.clockimpl</a>/<a class='link' href='../fuchsia.hardware.clockimpl/#InitMetadata'>InitMetadata</a> steps and recovery <code>Enable</code>
calls after a failed <code>Disable</code>. Calls returning an error status must leave
any enable count unchanged.</p>


### Disable {#ClockImpl.Disable}

<p>Disables (gates) the clock identified by <code>id</code>.</p>
<p>Providers with an enable count decrement a positive count and gate
hardware only at zero. The count must not underflow, and calling
<code>Disable</code> at zero must not panic; behavior is otherwise
implementation-defined (note <a class='link' href='../fuchsia.hardware.clockimpl/'>fuchsia.hardware.clockimpl</a>/<a class='link' href='../fuchsia.hardware.clockimpl/#InitMetadata'>InitMetadata</a>
may call <code>Disable</code> at zero). Providers without one gate hardware
immediately and must succeed if already disabled.</p>
<p>A provider-returned error (such as a downstream hardware or firmware
timeout or lost reply) may gate hardware while leaving any enable count
unchanged. Callers may retry <code>Disable</code> or call <code>Enable</code> to recover.</p>
<h2>Error</h2>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: <code>id</code> is invalid (some existing providers return
<code>ZX_ERR_OUT_OF_RANGE</code>).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: <code>Disable</code> is not supported for this clock.</li>
<li><code>ZX_ERR_TIMED_OUT</code>: The operation timed out.</li>
<li><code>ZX_ERR_INTERNAL</code>: An internal error occurred.</li>
</ul>
<p>Other device- or downstream-transport-specific errors may be returned.</p>



#### Request {#ClockImpl.Disable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.Disable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_Disable_Result'>ClockImpl_Disable_Result</a></code>
            </td>
        </tr>
</table>

### Enable {#ClockImpl.Enable}

<p>Enables (ungates) the clock identified by <code>id</code>.</p>
<p>Providers with an enable count increment it on each successful call. If
the count is already positive, <code>Enable</code> should still enable hardware
when a prior failed <code>Disable</code> left hardware state uncertain. Providers
without one enable hardware immediately and succeed if already enabled.</p>
<h2>Error</h2>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: <code>id</code> is invalid (some existing providers return
<code>ZX_ERR_OUT_OF_RANGE</code>).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: <code>Enable</code> is not supported for this clock.</li>
<li><code>ZX_ERR_TIMED_OUT</code>: The operation timed out (for example, PLL lock).</li>
<li><code>ZX_ERR_INTERNAL</code>: An internal error occurred.</li>
</ul>
<p>Other device- or downstream-transport-specific errors may be returned.</p>



#### Request {#ClockImpl.Enable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.Enable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_Enable_Result'>ClockImpl_Enable_Result</a></code>
            </td>
        </tr>
</table>

### GetClockProperties {#ClockImpl.GetClockProperties}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>



#### Request {#ClockImpl.GetClockProperties_Request}

&lt;EMPTY&gt;


#### Response {#ClockImpl.GetClockProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetClockProperties_Result'>ClockImpl_GetClockProperties_Result</a></code>
            </td>
        </tr>
</table>

### GetInput {#ClockImpl.GetInput}




#### Request {#ClockImpl.GetInput_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.GetInput_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetInput_Result'>ClockImpl_GetInput_Result</a></code>
            </td>
        </tr>
</table>

### GetNumInputs {#ClockImpl.GetNumInputs}




#### Request {#ClockImpl.GetNumInputs_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.GetNumInputs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetNumInputs_Result'>ClockImpl_GetNumInputs_Result</a></code>
            </td>
        </tr>
</table>

### GetRate {#ClockImpl.GetRate}




#### Request {#ClockImpl.GetRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.GetRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetRate_Result'>ClockImpl_GetRate_Result</a></code>
            </td>
        </tr>
</table>

### IsEnabled {#ClockImpl.IsEnabled}

<p>Reports whether the clock identified by <code>id</code> is enabled.</p>
<p>Providers may read hardware or return cached enable-count state, which
may diverge from hardware after a failed <code>Disable</code>. This method does not
alter clock state.</p>
<h2>Error</h2>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: <code>id</code> is invalid (some existing providers return
<code>ZX_ERR_OUT_OF_RANGE</code>).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: <code>IsEnabled</code> is not supported for this clock.</li>
</ul>



#### Request {#ClockImpl.IsEnabled_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.IsEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_IsEnabled_Result'>ClockImpl_IsEnabled_Result</a></code>
            </td>
        </tr>
</table>

### QuerySupportedRate {#ClockImpl.QuerySupportedRate}




#### Request {#ClockImpl.QuerySupportedRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.QuerySupportedRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_QuerySupportedRate_Result'>ClockImpl_QuerySupportedRate_Result</a></code>
            </td>
        </tr>
</table>

### SetInput {#ClockImpl.SetInput}

<p>Clock input control.</p>



#### Request {#ClockImpl.SetInput_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.SetInput_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_SetInput_Result'>ClockImpl_SetInput_Result</a></code>
            </td>
        </tr>
</table>

### SetRate {#ClockImpl.SetRate}

<p>Clock Frequency Scaling Control.</p>



#### Request {#ClockImpl.SetRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#ClockImpl.SetRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_SetRate_Result'>ClockImpl_SetRate_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ClockImpl_Disable_Response  {#ClockImpl_Disable_Response data-text="ClockImpl_Disable_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=100)*

&lt;EMPTY&gt;

### ClockImpl_Enable_Response  {#ClockImpl_Enable_Response data-text="ClockImpl_Enable_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=74)*

&lt;EMPTY&gt;

### ClockImpl_GetClockProperties_Response  {#ClockImpl_GetClockProperties_Response data-text="ClockImpl_GetClockProperties_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=153)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ClockImpl_GetClockProperties_Response.clock_properties">
            <td><code>clock_properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ClockProperties'>ClockProperties</a>&gt;:200</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClockImpl_GetInput_Response  {#ClockImpl_GetInput_Response data-text="ClockImpl_GetInput_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=148)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ClockImpl_GetInput_Response.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClockImpl_GetNumInputs_Response  {#ClockImpl_GetNumInputs_Response data-text="ClockImpl_GetNumInputs_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=143)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ClockImpl_GetNumInputs_Response.n">
            <td><code>n</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClockImpl_GetRate_Response  {#ClockImpl_GetRate_Response data-text="ClockImpl_GetRate_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=132)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ClockImpl_GetRate_Response.hz">
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClockImpl_IsEnabled_Response  {#ClockImpl_IsEnabled_Response data-text="ClockImpl_IsEnabled_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=115)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ClockImpl_IsEnabled_Response.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClockImpl_QuerySupportedRate_Response  {#ClockImpl_QuerySupportedRate_Response data-text="ClockImpl_QuerySupportedRate_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=127)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ClockImpl_QuerySupportedRate_Response.hz">
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ClockImpl_SetInput_Response  {#ClockImpl_SetInput_Response data-text="ClockImpl_SetInput_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=140)*

&lt;EMPTY&gt;

### ClockImpl_SetRate_Response  {#ClockImpl_SetRate_Response data-text="ClockImpl_SetRate_Response"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=123)*

&lt;EMPTY&gt;

### DisableType  {#DisableType data-text="DisableType"}
*Defined in [fuchsia.hardware.clockimpl/init.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/init.fidl;l=10)*

&lt;EMPTY&gt;

### EnableType  {#EnableType data-text="EnableType"}
*Defined in [fuchsia.hardware.clockimpl/init.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/init.fidl;l=9)*

&lt;EMPTY&gt;

### InitMetadata  {#InitMetadata data-text="InitMetadata"}
*Defined in [fuchsia.hardware.clockimpl/init.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/init.fidl;l=39)*
<p>Passed to the clock core driver in metadata. Steps are processed sequentially in the order that
they appear in the vector. Processing occurs once during the clock core driver's bind hook.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InitMetadata.steps">
            <td><code>steps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InitStep'>InitStep</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### ClockIdsMetadata  {#ClockIdsMetadata data-text="ClockIdsMetadata"}


*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=31)*
<p>Metadata containing the IDs of the available clocks.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockIdsMetadata.clock_nodes">
<td><h3 id="ClockIdsMetadata.clock_nodes" class="add-link hide-from-toc">1</h3></td>
            <td><code>clock_nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ClockNodeDescriptor'>ClockNodeDescriptor</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockNodeDescriptor  {#ClockNodeDescriptor data-text="ClockNodeDescriptor"}


*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=16)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockNodeDescriptor.clock_id">
<td><h3 id="ClockNodeDescriptor.clock_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>clock_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockNodeDescriptor.node_id">
<td><h3 id="ClockNodeDescriptor.node_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockNodeDescriptor.name">
<td><h3 id="ClockNodeDescriptor.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockProperties  {#ClockProperties data-text="ClockProperties"}


*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=36)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockProperties.clock_id">
<td><h3 id="ClockProperties.clock_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>clock_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockProperties.clock_name">
<td><h3 id="ClockProperties.clock_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>clock_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td></td>
        </tr>
</table>

### InitStep  {#InitStep data-text="InitStep"}


*Defined in [fuchsia.hardware.clockimpl/init.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/init.fidl;l=27)*
<p>A single init step to be performed by the clock core driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InitStep.id">
<td><h3 id="InitStep.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The platform-specific clock ID that this step operates on.
This must be unset if <code>call</code> is of type <code>InitCall::delay</code> and must be set otherwise.</p>
</td>
        </tr>
        <tr id="InitStep.call">
<td><h3 id="InitStep.call" class="add-link hide-from-toc">2</h3></td>
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#InitCall'>InitCall</a></code>
            </td>
            <td><p>A call to make on this clock. This must be set.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ClockImpl_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_Disable_Result data-text="ClockImpl_Disable_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_Disable_Result.response">
<td><h3 id="ClockImpl_Disable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_Disable_Response'>ClockImpl_Disable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_Disable_Result.err">
<td><h3 id="ClockImpl_Disable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_Disable_Result.framework_err">
<td><h3 id="ClockImpl_Disable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_Enable_Result data-text="ClockImpl_Enable_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=74)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_Enable_Result.response">
<td><h3 id="ClockImpl_Enable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_Enable_Response'>ClockImpl_Enable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_Enable_Result.err">
<td><h3 id="ClockImpl_Enable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_Enable_Result.framework_err">
<td><h3 id="ClockImpl_Enable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_GetClockProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_GetClockProperties_Result data-text="ClockImpl_GetClockProperties_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=153)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_GetClockProperties_Result.response">
<td><h3 id="ClockImpl_GetClockProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetClockProperties_Response'>ClockImpl_GetClockProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetClockProperties_Result.err">
<td><h3 id="ClockImpl_GetClockProperties_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetClockProperties_Result.framework_err">
<td><h3 id="ClockImpl_GetClockProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_GetInput_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_GetInput_Result data-text="ClockImpl_GetInput_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=148)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_GetInput_Result.response">
<td><h3 id="ClockImpl_GetInput_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetInput_Response'>ClockImpl_GetInput_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetInput_Result.err">
<td><h3 id="ClockImpl_GetInput_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetInput_Result.framework_err">
<td><h3 id="ClockImpl_GetInput_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_GetNumInputs_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_GetNumInputs_Result data-text="ClockImpl_GetNumInputs_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=143)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_GetNumInputs_Result.response">
<td><h3 id="ClockImpl_GetNumInputs_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetNumInputs_Response'>ClockImpl_GetNumInputs_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetNumInputs_Result.err">
<td><h3 id="ClockImpl_GetNumInputs_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetNumInputs_Result.framework_err">
<td><h3 id="ClockImpl_GetNumInputs_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_GetRate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_GetRate_Result data-text="ClockImpl_GetRate_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=132)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_GetRate_Result.response">
<td><h3 id="ClockImpl_GetRate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_GetRate_Response'>ClockImpl_GetRate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetRate_Result.err">
<td><h3 id="ClockImpl_GetRate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_GetRate_Result.framework_err">
<td><h3 id="ClockImpl_GetRate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_IsEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_IsEnabled_Result data-text="ClockImpl_IsEnabled_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=115)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_IsEnabled_Result.response">
<td><h3 id="ClockImpl_IsEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_IsEnabled_Response'>ClockImpl_IsEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_IsEnabled_Result.err">
<td><h3 id="ClockImpl_IsEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_IsEnabled_Result.framework_err">
<td><h3 id="ClockImpl_IsEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_QuerySupportedRate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_QuerySupportedRate_Result data-text="ClockImpl_QuerySupportedRate_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=127)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_QuerySupportedRate_Result.response">
<td><h3 id="ClockImpl_QuerySupportedRate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_QuerySupportedRate_Response'>ClockImpl_QuerySupportedRate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_QuerySupportedRate_Result.err">
<td><h3 id="ClockImpl_QuerySupportedRate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_QuerySupportedRate_Result.framework_err">
<td><h3 id="ClockImpl_QuerySupportedRate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_SetInput_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_SetInput_Result data-text="ClockImpl_SetInput_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=140)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_SetInput_Result.response">
<td><h3 id="ClockImpl_SetInput_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_SetInput_Response'>ClockImpl_SetInput_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_SetInput_Result.err">
<td><h3 id="ClockImpl_SetInput_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_SetInput_Result.framework_err">
<td><h3 id="ClockImpl_SetInput_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClockImpl_SetRate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClockImpl_SetRate_Result data-text="ClockImpl_SetRate_Result"}
*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=123)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClockImpl_SetRate_Result.response">
<td><h3 id="ClockImpl_SetRate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClockImpl_SetRate_Response'>ClockImpl_SetRate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_SetRate_Result.err">
<td><h3 id="ClockImpl_SetRate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ClockImpl_SetRate_Result.framework_err">
<td><h3 id="ClockImpl_SetRate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### InitCall [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InitCall data-text="InitCall"}
*Defined in [fuchsia.hardware.clockimpl/init.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/init.fidl;l=13)*
<p>A fuchsia.hardware.clock.Clock call to make as part of an <code>InitStep</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InitCall.enable">
<td><h3 id="InitCall.enable" class="add-link hide-from-toc">1</h3></td>
            <td><code>enable</code></td>
            <td>
                <code><a class='link' href='#EnableType'>EnableType</a></code>
            </td>
            <td><p>If set, the clock core driver will call <code>Enable</code>.</p>
</td>
        </tr>
        <tr id="InitCall.disable">
<td><h3 id="InitCall.disable" class="add-link hide-from-toc">2</h3></td>
            <td><code>disable</code></td>
            <td>
                <code><a class='link' href='#DisableType'>DisableType</a></code>
            </td>
            <td><p>If set, the clock core driver will call <code>Disable</code>.</p>
</td>
        </tr>
        <tr id="InitCall.rate_hz">
<td><h3 id="InitCall.rate_hz" class="add-link hide-from-toc">3</h3></td>
            <td><code>rate_hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If set, the clock core driver will call <code>SetRate</code> with the given frequency in Hertz.</p>
</td>
        </tr>
        <tr id="InitCall.input_idx">
<td><h3 id="InitCall.input_idx" class="add-link hide-from-toc">4</h3></td>
            <td><code>input_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If set, the clock core driver will call <code>SetInput</code> with the given input index.</p>
</td>
        </tr>
        <tr id="InitCall.delay">
<td><h3 id="InitCall.delay" class="add-link hide-from-toc">5</h3></td>
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>If set, the clock core driver will delay for this long before processing the next step.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_CLOCKS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=13">MAX_CLOCKS</a></td>
                <td>
                    <code>200</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=10">MAX_NAME_LEN</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.clockimpl/clock-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=158)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clockimpl/clock-impl.fidl;l=159">device</a></td>
            <td>
                <code>fuchsia.hardware.clockimpl/ClockImpl</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
