<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.inlineencryption

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## InlineEncryption {#InlineEncryption}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=10)*


### DeriveRawSecret {#InlineEncryption.DeriveRawSecret}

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



#### Request {#InlineEncryption.DeriveRawSecret_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#InlineEncryption.DeriveRawSecret_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InlineEncryption_DeriveRawSecret_Result'>InlineEncryption_DeriveRawSecret_Result</a></code>
            </td>
        </tr>
</table>

### ProgramKey {#InlineEncryption.ProgramKey}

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



#### Request {#InlineEncryption.ProgramKey_Request}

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


#### Response {#InlineEncryption.ProgramKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InlineEncryption_ProgramKey_Result'>InlineEncryption_ProgramKey_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### InlineEncryption_DeriveRawSecret_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InlineEncryption_DeriveRawSecret_Response data-text="InlineEncryption_DeriveRawSecret_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=43)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InlineEncryption_DeriveRawSecret_Response.secret">
            <td><code>secret</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InlineEncryption_ProgramKey_Response  {#InlineEncryption_ProgramKey_Response data-text="InlineEncryption_ProgramKey_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=27)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InlineEncryption_ProgramKey_Response.slot">
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### InlineEncryption_DeriveRawSecret_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InlineEncryption_DeriveRawSecret_Result data-text="InlineEncryption_DeriveRawSecret_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=43)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InlineEncryption_DeriveRawSecret_Result.response">
<td><h3 id="InlineEncryption_DeriveRawSecret_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InlineEncryption_DeriveRawSecret_Response'>InlineEncryption_DeriveRawSecret_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InlineEncryption_DeriveRawSecret_Result.err">
<td><h3 id="InlineEncryption_DeriveRawSecret_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InlineEncryption_ProgramKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InlineEncryption_ProgramKey_Result data-text="InlineEncryption_ProgramKey_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=27)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InlineEncryption_ProgramKey_Result.response">
<td><h3 id="InlineEncryption_ProgramKey_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InlineEncryption_ProgramKey_Response'>InlineEncryption_ProgramKey_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InlineEncryption_ProgramKey_Result.err">
<td><h3 id="InlineEncryption_ProgramKey_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### InlineCryptoService {#InlineCryptoService data-text="InlineCryptoService"}

*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=48)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=49">device</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/InlineEncryption</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
