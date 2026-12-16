<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.sharedmemory

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## SharedVmoIo {#SharedVmoIo}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=48)*
<p>This is a generic protocol for driver IO using shared VMOs. Drivers may compose this protocol
and choose which methods to implement based on the uses of the hardware. This protocol is only
intended for simple use cases.</p>


### Exchange {#SharedVmoIo.Exchange}

<p>Simultaneously transmits and receives data. The size fields of tx_buffer and rx_buffer must
be the same.</p>



#### Request {#SharedVmoIo.Exchange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tx_buffer</code></td>
            <td>
                <code><a class='link' href='#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rx_buffer</code></td>
            <td>
                <code><a class='link' href='#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#SharedVmoIo.Exchange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SharedVmoIo_Exchange_Result'>SharedVmoIo_Exchange_Result</a></code>
            </td>
        </tr>
</table>

### Receive {#SharedVmoIo.Receive}

<p>Receives data from the device into buffer.</p>



#### Request {#SharedVmoIo.Receive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#SharedVmoIo.Receive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SharedVmoIo_Receive_Result'>SharedVmoIo_Receive_Result</a></code>
            </td>
        </tr>
</table>

### Transmit {#SharedVmoIo.Transmit}

<p>Sends the data in buffer to the device.</p>



#### Request {#SharedVmoIo.Transmit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#SharedVmoIo.Transmit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SharedVmoIo_Transmit_Result'>SharedVmoIo_Transmit_Result</a></code>
            </td>
        </tr>
</table>

## SharedVmoRegister {#SharedVmoRegister}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=24)*
<p>This is a generic protocol for sharing VMOs that drivers may compose.</p>


### RegisterVmo {#SharedVmoRegister.RegisterVmo}

<p>Registers a VMO and transfers ownership to the driver.
vmo_id: The ID chosen by the client that will be used in operations on this VMO.
vmo: The handle, offset, and size of this VMO. IO operations on this VMO will be relative to
the offset and size specified here.
rights: A bit field of SharedVmoRight values indicating how this VMO may be used. Callers
should assume that the driver will map and/or pin the VMO using these rights.</p>



#### Request {#SharedVmoRegister.RegisterVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#SharedVmoRight'>SharedVmoRight</a></code>
            </td>
        </tr>
</table>


#### Response {#SharedVmoRegister.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SharedVmoRegister_RegisterVmo_Result'>SharedVmoRegister_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterVmo {#SharedVmoRegister.UnregisterVmo}

<p>Unmaps and/or unpins the VMO and returns the handle to the caller.</p>



#### Request {#SharedVmoRegister.UnregisterVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#SharedVmoRegister.UnregisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SharedVmoRegister_UnregisterVmo_Result'>SharedVmoRegister_UnregisterVmo_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### SharedVmoBuffer  {#SharedVmoBuffer data-text="SharedVmoBuffer"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=17)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SharedVmoBuffer.vmo_id">
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SharedVmoBuffer.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SharedVmoBuffer.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SharedVmoIo_Exchange_Response  {#SharedVmoIo_Exchange_Response data-text="SharedVmoIo_Exchange_Response"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=64)*

&lt;EMPTY&gt;

### SharedVmoIo_Receive_Response  {#SharedVmoIo_Receive_Response data-text="SharedVmoIo_Receive_Response"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=57)*

&lt;EMPTY&gt;

### SharedVmoIo_Transmit_Response  {#SharedVmoIo_Transmit_Response data-text="SharedVmoIo_Transmit_Response"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=52)*

&lt;EMPTY&gt;

### SharedVmoRegister_RegisterVmo_Response  {#SharedVmoRegister_RegisterVmo_Response data-text="SharedVmoRegister_RegisterVmo_Response"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=35)*

&lt;EMPTY&gt;

### SharedVmoRegister_UnregisterVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SharedVmoRegister_UnregisterVmo_Response data-text="SharedVmoRegister_UnregisterVmo_Response"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=40)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SharedVmoRegister_UnregisterVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### SharedVmoIo_Exchange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SharedVmoIo_Exchange_Result data-text="SharedVmoIo_Exchange_Result"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SharedVmoIo_Exchange_Result.response">
<td><h3 id="SharedVmoIo_Exchange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SharedVmoIo_Exchange_Response'>SharedVmoIo_Exchange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SharedVmoIo_Exchange_Result.err">
<td><h3 id="SharedVmoIo_Exchange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SharedVmoIo_Receive_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SharedVmoIo_Receive_Result data-text="SharedVmoIo_Receive_Result"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SharedVmoIo_Receive_Result.response">
<td><h3 id="SharedVmoIo_Receive_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SharedVmoIo_Receive_Response'>SharedVmoIo_Receive_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SharedVmoIo_Receive_Result.err">
<td><h3 id="SharedVmoIo_Receive_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SharedVmoIo_Transmit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SharedVmoIo_Transmit_Result data-text="SharedVmoIo_Transmit_Result"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SharedVmoIo_Transmit_Result.response">
<td><h3 id="SharedVmoIo_Transmit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SharedVmoIo_Transmit_Response'>SharedVmoIo_Transmit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SharedVmoIo_Transmit_Result.err">
<td><h3 id="SharedVmoIo_Transmit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SharedVmoRegister_RegisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SharedVmoRegister_RegisterVmo_Result data-text="SharedVmoRegister_RegisterVmo_Result"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=35)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SharedVmoRegister_RegisterVmo_Result.response">
<td><h3 id="SharedVmoRegister_RegisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SharedVmoRegister_RegisterVmo_Response'>SharedVmoRegister_RegisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SharedVmoRegister_RegisterVmo_Result.err">
<td><h3 id="SharedVmoRegister_RegisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SharedVmoRegister_UnregisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SharedVmoRegister_UnregisterVmo_Result data-text="SharedVmoRegister_UnregisterVmo_Result"}
*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=40)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SharedVmoRegister_UnregisterVmo_Result.response">
<td><h3 id="SharedVmoRegister_UnregisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SharedVmoRegister_UnregisterVmo_Response'>SharedVmoRegister_UnregisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SharedVmoRegister_UnregisterVmo_Result.err">
<td><h3 id="SharedVmoRegister_UnregisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### SharedVmoRight [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SharedVmoRight data-text="SharedVmoRight"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sharedmemory/sharedmemory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sharedmemory/sharedmemory.fidl;l=10)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SharedVmoRight.READ">
<td><h3 id="SharedVmoRight.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>1</td>
            <td><p>The protocol implementation can read from this VMO (used for transmit requests).</p>
</td>
        </tr>
        <tr id="SharedVmoRight.WRITE">
<td><h3 id="SharedVmoRight.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>2</td>
            <td><p>The protocol implementation can write to this VMO (used for receive requests).</p>
</td>
        </tr>
</table>


