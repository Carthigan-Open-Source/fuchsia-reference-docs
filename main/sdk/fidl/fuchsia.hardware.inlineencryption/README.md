<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.inlineencryption

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=62)*
<p>Protocol used between block drivers and hardware inline encryption controllers.</p>


### DeriveRawSecret {#Controller.DeriveRawSecret}




#### Request {#Controller.DeriveRawSecret_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Controller.DeriveRawSecret_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_DeriveRawSecret_Result'>Controller_DeriveRawSecret_Result</a></code>
            </td>
        </tr>
</table>

### EvictKeySlot {#Controller.EvictKeySlot}

<p>Evicts any key material previously programmed into hardware key <code>slot</code>.</p>



#### Request {#Controller.EvictKeySlot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Controller.EvictKeySlot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_EvictKeySlot_Result'>Controller_EvictKeySlot_Result</a></code>
            </td>
        </tr>
</table>

### GetProperties {#Controller.GetProperties}

<p>Returns the static capabilities of this controller.</p>



#### Request {#Controller.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerProperties'>ControllerProperties</a></code>
            </td>
        </tr>
</table>

### ProgramKeySlot {#Controller.ProgramKeySlot}




#### Request {#Controller.ProgramKeySlot_Request}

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


#### Response {#Controller.ProgramKeySlot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_ProgramKeySlot_Result'>Controller_ProgramKeySlot_Result</a></code>
            </td>
        </tr>
</table>

### RestoreKeys {#Controller.RestoreKeys}

<p>Re-imports all active hardware wrapped keys into the inline encryption engine after a
host controller power-down. Callers should check the <code>supports_restore_keys</code> field
first via <code>GetProperties</code> to ensure that the controller supports key restoration.</p>



#### Request {#Controller.RestoreKeys_Request}

&lt;EMPTY&gt;


#### Response {#Controller.RestoreKeys_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_RestoreKeys_Result'>Controller_RestoreKeys_Result</a></code>
            </td>
        </tr>
</table>

## Device {#Device}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=12)*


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
next available slot and returns a <code>key_token</code> capability representing that slot. The
returned <code>key_token</code> must be registered with a block session via
<code>fuchsia.storage.block/Session.RegisterKey</code> before the slot can be used in block I/O
requests. All slots programmed via the connection this method is called on will be evicted
once the connection is dropped. It is not possible to evict individual keys (not for any
technical reasons; a need for this has not yet arisen). <code>wrapped_key</code> must be a key wrapped
by the inline encryption hardware (in the same session/boot) via a separate mechanism to
this protocol.</p>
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
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=93)*
<p>A driver transport variant of the <code>Controller</code> protocol.</p>


### DeriveRawSecret {#DriverDevice.DeriveRawSecret}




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
                <code><a class='link' href='#Controller_DeriveRawSecret_Result'>Controller_DeriveRawSecret_Result</a></code>
            </td>
        </tr>
</table>

### EvictKeySlot {#DriverDevice.EvictKeySlot}

<p>Evicts any key material previously programmed into hardware key <code>slot</code>.</p>



#### Request {#DriverDevice.EvictKeySlot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.EvictKeySlot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_EvictKeySlot_Result'>Controller_EvictKeySlot_Result</a></code>
            </td>
        </tr>
</table>

### GetProperties {#DriverDevice.GetProperties}

<p>Returns the static capabilities of this controller.</p>



#### Request {#DriverDevice.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerProperties'>ControllerProperties</a></code>
            </td>
        </tr>
</table>

### ProgramKeySlot {#DriverDevice.ProgramKeySlot}




#### Request {#DriverDevice.ProgramKeySlot_Request}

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


#### Response {#DriverDevice.ProgramKeySlot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_ProgramKeySlot_Result'>Controller_ProgramKeySlot_Result</a></code>
            </td>
        </tr>
</table>

### RestoreKeys {#DriverDevice.RestoreKeys}

<p>Re-imports all active hardware wrapped keys into the inline encryption engine after a
host controller power-down. Callers should check the <code>supports_restore_keys</code> field
first via <code>GetProperties</code> to ensure that the controller supports key restoration.</p>



#### Request {#DriverDevice.RestoreKeys_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.RestoreKeys_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_RestoreKeys_Result'>Controller_RestoreKeys_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Controller_DeriveRawSecret_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_DeriveRawSecret_Response data-text="Controller_DeriveRawSecret_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=75)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controller_DeriveRawSecret_Response.secret">
            <td><code>secret</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_EvictKeySlot_Response  {#Controller_EvictKeySlot_Response data-text="Controller_EvictKeySlot_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=82)*

&lt;EMPTY&gt;

### Controller_ProgramKeySlot_Response  {#Controller_ProgramKeySlot_Response data-text="Controller_ProgramKeySlot_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=69)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controller_ProgramKeySlot_Response.slot">
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_RestoreKeys_Response  {#Controller_RestoreKeys_Response data-text="Controller_RestoreKeys_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=87)*

&lt;EMPTY&gt;

### Device_DeriveRawSecret_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_DeriveRawSecret_Response data-text="Device_DeriveRawSecret_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=48)*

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

### Device_ProgramKey_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_ProgramKey_Response data-text="Device_ProgramKey_Response"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=32)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ProgramKey_Response.key_token">
            <td><code>key_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### ControllerProperties  {#ControllerProperties data-text="ControllerProperties"}


*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=54)*
<p>Static capabilities reported by a hardware inline encryption controller.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerProperties.supports_restore_keys">
<td><h3 id="ControllerProperties.supports_restore_keys" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_restore_keys</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, indicates that this controller supports <code>Controller.RestoreKeys</code> which shall
re-import all active hardware wrapped keys after a power-down or reset clears the slots.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Controller_DeriveRawSecret_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_DeriveRawSecret_Result data-text="Controller_DeriveRawSecret_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=75)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_DeriveRawSecret_Result.response">
<td><h3 id="Controller_DeriveRawSecret_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_DeriveRawSecret_Response'>Controller_DeriveRawSecret_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_DeriveRawSecret_Result.err">
<td><h3 id="Controller_DeriveRawSecret_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_EvictKeySlot_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_EvictKeySlot_Result data-text="Controller_EvictKeySlot_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_EvictKeySlot_Result.response">
<td><h3 id="Controller_EvictKeySlot_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_EvictKeySlot_Response'>Controller_EvictKeySlot_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_EvictKeySlot_Result.err">
<td><h3 id="Controller_EvictKeySlot_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_ProgramKeySlot_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_ProgramKeySlot_Result data-text="Controller_ProgramKeySlot_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_ProgramKeySlot_Result.response">
<td><h3 id="Controller_ProgramKeySlot_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ProgramKeySlot_Response'>Controller_ProgramKeySlot_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_ProgramKeySlot_Result.err">
<td><h3 id="Controller_ProgramKeySlot_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_RestoreKeys_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_RestoreKeys_Result data-text="Controller_RestoreKeys_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=87)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_RestoreKeys_Result.response">
<td><h3 id="Controller_RestoreKeys_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_RestoreKeys_Response'>Controller_RestoreKeys_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_RestoreKeys_Result.err">
<td><h3 id="Controller_RestoreKeys_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_DeriveRawSecret_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_DeriveRawSecret_Result data-text="Device_DeriveRawSecret_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=48)*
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

### Device_ProgramKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_ProgramKey_Result data-text="Device_ProgramKey_Result"}
*Defined in [fuchsia.hardware.inlineencryption/inlineencryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.inlineencryption/inlineencryption.fidl;l=32)*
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



