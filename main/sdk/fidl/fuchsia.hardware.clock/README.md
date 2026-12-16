<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.clock

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>


## **PROTOCOLS**

## Clock {#Clock}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=15)*
<p>Used for driver-to-driver communication.</p>


### Disable {#Clock.Disable}

<p>Withdraws this connection's vote. Succeeds (no-op) if no vote is held.
The resource is disabled only when no connection or system hold votes for it.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>Disable</code>.
Returns <code>ZX_ERR_INTERNAL</code> if the operation failed for any other reason.</p>



#### Request {#Clock.Disable_Request}

&lt;EMPTY&gt;


#### Response {#Clock.Disable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_Disable_Result'>Clock_Disable_Result</a></code>
            </td>
        </tr>
</table>

### Enable {#Clock.Enable}

<p>Votes for this resource to be enabled on behalf of this connection.
Idempotent: repeated calls on one connection do not stack.
If this connection closes, the vote is retained until the owning node's
driver is rebound and has started, at which point any vote the new
driver did not re-assert is released.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>Enable</code>.
Returns <code>ZX_ERR_TIMED_OUT</code> if an operation timed out (for instance, a PLL was unable to lock).
Returns <code>ZX_ERR_INTERNAL</code> if the operation failed for any other reason.</p>



#### Request {#Clock.Enable_Request}

&lt;EMPTY&gt;


#### Response {#Clock.Enable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_Enable_Result'>Clock_Enable_Result</a></code>
            </td>
        </tr>
</table>

### GetInput {#Clock.GetInput}

<p>Returns the index of the current input of this clock.
GetInput shall not alter the state of the clock tree in any way.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>GetInput</code>.</p>



#### Request {#Clock.GetInput_Request}

&lt;EMPTY&gt;


#### Response {#Clock.GetInput_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_GetInput_Result'>Clock_GetInput_Result</a></code>
            </td>
        </tr>
</table>

### GetNumInputs {#Clock.GetNumInputs}

<p>Returns the number of inputs this clock has.
Any value between 0 and UINT32_MAX is a valid return for this method.
A Root Oscillator may return 0 for instance, if it has no inputs.
GetNumInputs shall not alter the state of the clock tree in any way.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>GetNumInputs</code>.</p>



#### Request {#Clock.GetNumInputs_Request}

&lt;EMPTY&gt;


#### Response {#Clock.GetNumInputs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_GetNumInputs_Result'>Clock_GetNumInputs_Result</a></code>
            </td>
        </tr>
</table>

### GetProperties {#Clock.GetProperties}

<p>Returns the static properties of a clock.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>



#### Request {#Clock.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Clock.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_GetProperties_Result'>Clock_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### GetRate {#Clock.GetRate}

<p>Returns the current rate that a given clock is running at.
GetRate shall not alter the state of the clock tree in any way.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>GetRate </code>.</p>



#### Request {#Clock.GetRate_Request}

&lt;EMPTY&gt;


#### Response {#Clock.GetRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_GetRate_Result'>Clock_GetRate_Result</a></code>
            </td>
        </tr>
</table>

### IsEnabled {#Clock.IsEnabled}

<p>Returns the aggregate hardware state, not this connection's vote.
May query the hardware or return a cached value.
IsEnabled shall not alter the state of the clock tree in any way.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>IsEnabled</code>.</p>



#### Request {#Clock.IsEnabled_Request}

&lt;EMPTY&gt;


#### Response {#Clock.IsEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_IsEnabled_Result'>Clock_IsEnabled_Result</a></code>
            </td>
        </tr>
</table>

### QuerySupportedRate {#Clock.QuerySupportedRate}

<p>Query the hardware for the highest supported rate that does not
exceed hz_in.
<code>QuerySupportedRate</code> shall not alter the state of the clock tree in any way.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>QuerySupportedRate</code>.
Returns <code>ZX_ERR_OUT_OF_RANGE</code> if a suitable rate could not be found.</p>



#### Request {#Clock.QuerySupportedRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>hz_in</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Clock.QuerySupportedRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_QuerySupportedRate_Result'>Clock_QuerySupportedRate_Result</a></code>
            </td>
        </tr>
</table>

### SetInput {#Clock.SetInput}

<p>Sets the input of this clock by index. I.e. by selecting a mux.
This clock has N inputs defined 0 through N-1, which are valid arguemts
as the index to SetInput.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>SetInput</code>
Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>idx</code> is outside of the range supplied by <code>GetNumInputs</code>.
Returns <code>ZX_ERR_INTERNAL</code> if the operation failed for any other reason.</p>



#### Request {#Clock.SetInput_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Clock.SetInput_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_SetInput_Result'>Clock_SetInput_Result</a></code>
            </td>
        </tr>
</table>

### SetRate {#Clock.SetRate}

<p>Attempt to set the rate of the clock provider.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if this clock type does not support <code>SetRate</code>
Returns <code>ZX_ERR_INVALID_ARGS</code> if the requested rate is not one that is reported as supported by <code>QuerySupportedRate</code>.
Returns <code>ZX_ERR_TIMED_OUT</code> if an operation timed out (for instance, a PLL was unable to lock).
Returns <code>ZX_ERR_INTERNAL</code> if the operation failed for any other reason.</p>



#### Request {#Clock.SetRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Clock.SetRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Clock_SetRate_Result'>Clock_SetRate_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Clock_Disable_Response  {#Clock_Disable_Response data-text="Clock_Disable_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=31)*

&lt;EMPTY&gt;

### Clock_Enable_Response  {#Clock_Enable_Response data-text="Clock_Enable_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=25)*

&lt;EMPTY&gt;

### Clock_GetInput_Response  {#Clock_GetInput_Response data-text="Clock_GetInput_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=90)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Clock_GetInput_Response.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Clock_GetNumInputs_Response  {#Clock_GetNumInputs_Response data-text="Clock_GetNumInputs_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=83)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Clock_GetNumInputs_Response.n">
            <td><code>n</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Clock_GetProperties_Response  {#Clock_GetProperties_Response data-text="Clock_GetProperties_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=96)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Clock_GetProperties_Response.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The platform-specific number of this clock, set as a bind property on the driver node.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Clock_GetProperties_Response.name">
            <td><code>name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The human-readable name of this clock. Either provided by the implementation, or the
device tree.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Clock_GetRate_Response  {#Clock_GetRate_Response data-text="Clock_GetRate_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=64)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Clock_GetRate_Response.hz">
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Clock_IsEnabled_Response  {#Clock_IsEnabled_Response data-text="Clock_IsEnabled_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=37)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Clock_IsEnabled_Response.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Clock_QuerySupportedRate_Response  {#Clock_QuerySupportedRate_Response data-text="Clock_QuerySupportedRate_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=57)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Clock_QuerySupportedRate_Response.hz_out">
            <td><code>hz_out</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Clock_SetInput_Response  {#Clock_SetInput_Response data-text="Clock_SetInput_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=76)*

&lt;EMPTY&gt;

### Clock_SetRate_Response  {#Clock_SetRate_Response data-text="Clock_SetRate_Response"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=48)*

&lt;EMPTY&gt;




## **UNIONS**

### Clock_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_Disable_Result data-text="Clock_Disable_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=31)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_Disable_Result.response">
<td><h3 id="Clock_Disable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_Disable_Response'>Clock_Disable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_Disable_Result.err">
<td><h3 id="Clock_Disable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_Disable_Result.framework_err">
<td><h3 id="Clock_Disable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_Enable_Result data-text="Clock_Enable_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_Enable_Result.response">
<td><h3 id="Clock_Enable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_Enable_Response'>Clock_Enable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_Enable_Result.err">
<td><h3 id="Clock_Enable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_Enable_Result.framework_err">
<td><h3 id="Clock_Enable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_GetInput_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_GetInput_Result data-text="Clock_GetInput_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_GetInput_Result.response">
<td><h3 id="Clock_GetInput_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_GetInput_Response'>Clock_GetInput_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetInput_Result.err">
<td><h3 id="Clock_GetInput_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetInput_Result.framework_err">
<td><h3 id="Clock_GetInput_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_GetNumInputs_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_GetNumInputs_Result data-text="Clock_GetNumInputs_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=83)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_GetNumInputs_Result.response">
<td><h3 id="Clock_GetNumInputs_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_GetNumInputs_Response'>Clock_GetNumInputs_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetNumInputs_Result.err">
<td><h3 id="Clock_GetNumInputs_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetNumInputs_Result.framework_err">
<td><h3 id="Clock_GetNumInputs_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_GetProperties_Result data-text="Clock_GetProperties_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=96)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_GetProperties_Result.response">
<td><h3 id="Clock_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_GetProperties_Response'>Clock_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetProperties_Result.framework_err">
<td><h3 id="Clock_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_GetRate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_GetRate_Result data-text="Clock_GetRate_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_GetRate_Result.response">
<td><h3 id="Clock_GetRate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_GetRate_Response'>Clock_GetRate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetRate_Result.err">
<td><h3 id="Clock_GetRate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_GetRate_Result.framework_err">
<td><h3 id="Clock_GetRate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_IsEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_IsEnabled_Result data-text="Clock_IsEnabled_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_IsEnabled_Result.response">
<td><h3 id="Clock_IsEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_IsEnabled_Response'>Clock_IsEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_IsEnabled_Result.err">
<td><h3 id="Clock_IsEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_IsEnabled_Result.framework_err">
<td><h3 id="Clock_IsEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_QuerySupportedRate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_QuerySupportedRate_Result data-text="Clock_QuerySupportedRate_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_QuerySupportedRate_Result.response">
<td><h3 id="Clock_QuerySupportedRate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_QuerySupportedRate_Response'>Clock_QuerySupportedRate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_QuerySupportedRate_Result.err">
<td><h3 id="Clock_QuerySupportedRate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_QuerySupportedRate_Result.framework_err">
<td><h3 id="Clock_QuerySupportedRate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_SetInput_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_SetInput_Result data-text="Clock_SetInput_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_SetInput_Result.response">
<td><h3 id="Clock_SetInput_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_SetInput_Response'>Clock_SetInput_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_SetInput_Result.err">
<td><h3 id="Clock_SetInput_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_SetInput_Result.framework_err">
<td><h3 id="Clock_SetInput_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Clock_SetRate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Clock_SetRate_Result data-text="Clock_SetRate_Result"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=48)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Clock_SetRate_Result.response">
<td><h3 id="Clock_SetRate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Clock_SetRate_Response'>Clock_SetRate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_SetRate_Result.err">
<td><h3 id="Clock_SetRate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Clock_SetRate_Result.framework_err">
<td><h3 id="Clock_SetRate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_CLOCK_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=11">MAX_CLOCK_NAME_LEN</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the clock name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### DebugService {#DebugService data-text="DebugService"}

*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=109)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=110">device</a></td>
            <td>
                <code>fuchsia.hardware.clock/Clock</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=105)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="clock">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=106">clock</a></td>
            <td>
                <code>fuchsia.hardware.clock/Clock</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
