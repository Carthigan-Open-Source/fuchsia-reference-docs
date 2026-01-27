<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.inlineencryption

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=10)*


### DeriveRawSecret {#Device.DeriveRawSecret}

<p>Derives a raw software secret from the ephemerally wrapped <code>wrapped_key</code>. <code>wrapped_key</code>
must be a key wrapped by the inline encryption hardware (in the same session/boot) via a
separate mechanism to this protocol. The returned secret can be used for non-inline
cryptographic operations e.g. it can be used for encrypting filesystem metadata not covered
by inline encryption.
Returns</p>
<ul>
<li>ZX_ERR_INVALID_ARGS if <code>wrapped_key</code> is not the expected size or if the <code>wrapped_key</code>
fails authentication (e.g. wrapped_key is from a previous boot).</li>
<li>ZX_ERR_TIMED_OUT if the operation times out.</li>
<li>ZX_ERR_INTERNAL if the operation failed for any other reason.</li>
</ul>



#### Request {#Device.DeriveRawSecret_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.DeriveRawSecret_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DeriveRawSecret_Result'>Device_DeriveRawSecret_Result</a></code>
            </td>
        </tr>
</table>

### ProgramKey {#Device.ProgramKey}

<p>Programs the ephemerally wrapped <code>wrapped_key</code> into the inline encryption hardware in the
next available <code>slot</code>. All slots programmed via the connection this method is called on
will be evicted once the connection is dropped. It is not possible to evict individual keys
(not for any technical reasons; a need for this has not yet arisen). <code>wrapped_key</code> must be
a key wrapped by the inline encryption hardware (in the same session/boot) via a separate
mechanism to this protocol.</p>
<p>Returns</p>
<ul>
<li>ZX_ERR_NO_RESOURCES if there are no available key slots.</li>
<li>ZX_ERR_INVALID_ARGS if <code>wrapped_key</code> is not the expected size or if the <code>wrapped_key</code>
fails authentication (e.g. wrapped_key is from a previous boot).</li>
<li>ZX_ERR_TIMED_OUT if the operation times out.</li>
<li>ZX_ERR_INTERNAL if the operation failed for any other reason.</li>
</ul>



#### Request {#Device.ProgramKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>data_unit_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.ProgramKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ProgramKey_Result'>Device_ProgramKey_Result</a></code>
            </td>
        </tr>
</table>

## DriverDevice {#DriverDevice}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=51)*
<p>A driver transport variant of the <code>Device</code> protocol.</p>


### DeriveRawSecret {#DriverDevice.DeriveRawSecret}

<p>Derives a raw software secret from the ephemerally wrapped <code>wrapped_key</code>. <code>wrapped_key</code>
must be a key wrapped by the inline encryption hardware (in the same session/boot) via a
separate mechanism to this protocol. The returned secret can be used for non-inline
cryptographic operations e.g. it can be used for encrypting filesystem metadata not covered
by inline encryption.
Returns</p>
<ul>
<li>ZX_ERR_INVALID_ARGS if <code>wrapped_key</code> is not the expected size or if the <code>wrapped_key</code>
fails authentication (e.g. wrapped_key is from a previous boot).</li>
<li>ZX_ERR_TIMED_OUT if the operation times out.</li>
<li>ZX_ERR_INTERNAL if the operation failed for any other reason.</li>
</ul>



#### Request {#DriverDevice.DeriveRawSecret_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.DeriveRawSecret_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DeriveRawSecret_Result'>Device_DeriveRawSecret_Result</a></code>
            </td>
        </tr>
</table>

### ProgramKey {#DriverDevice.ProgramKey}

<p>Programs the ephemerally wrapped <code>wrapped_key</code> into the inline encryption hardware in the
next available <code>slot</code>. All slots programmed via the connection this method is called on
will be evicted once the connection is dropped. It is not possible to evict individual keys
(not for any technical reasons; a need for this has not yet arisen). <code>wrapped_key</code> must be
a key wrapped by the inline encryption hardware (in the same session/boot) via a separate
mechanism to this protocol.</p>
<p>Returns</p>
<ul>
<li>ZX_ERR_NO_RESOURCES if there are no available key slots.</li>
<li>ZX_ERR_INVALID_ARGS if <code>wrapped_key</code> is not the expected size or if the <code>wrapped_key</code>
fails authentication (e.g. wrapped_key is from a previous boot).</li>
<li>ZX_ERR_TIMED_OUT if the operation times out.</li>
<li>ZX_ERR_INTERNAL if the operation failed for any other reason.</li>
</ul>



#### Request {#DriverDevice.ProgramKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>data_unit_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.ProgramKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ProgramKey_Result'>Device_ProgramKey_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_DeriveRawSecret_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_DeriveRawSecret_Response data-text="Device_DeriveRawSecret_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=43)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_DeriveRawSecret_Response.secret">
            <td><code>secret</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ProgramKey_Response  {#Device_ProgramKey_Response data-text="Device_ProgramKey_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=27)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ProgramKey_Response.slot">
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Device_DeriveRawSecret_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_DeriveRawSecret_Result data-text="Device_DeriveRawSecret_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=43)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_DeriveRawSecret_Result.response">
<td><h3 id="Device_DeriveRawSecret_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DeriveRawSecret_Response'>Device_DeriveRawSecret_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_DeriveRawSecret_Result.err">
<td><h3 id="Device_DeriveRawSecret_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ProgramKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ProgramKey_Result data-text="Device_ProgramKey_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=27)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ProgramKey_Result.response">
<td><h3 id="Device_ProgramKey_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ProgramKey_Response'>Device_ProgramKey_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ProgramKey_Result.err">
<td><h3 id="Device_ProgramKey_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



