<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.qualcomm.fastrpc

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## RemoteDomain {#RemoteDomain}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=100)*


### Close {#RemoteDomain.Close}

<p>Closes down the domain. This will release all resources associated with this domain.
The server end will close the channel when this is completed.</p>



#### Request {#RemoteDomain.Close_Request}

&lt;EMPTY&gt;


### GetPayloadBufferSet {#RemoteDomain.GetPayloadBufferSet}

<p>Requests |count| payload buffers from the driver. The returned vector of buffers should be
managed by the client entirely. When making an |Invoke| request, the client can provide
the |id| of the buffer of their chosing inside the |payload_buffer_id|. The client should
ensure only 1 invoke is active for each of these buffers.</p>



#### Request {#RemoteDomain.GetPayloadBufferSet_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>count</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#RemoteDomain.GetPayloadBufferSet_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RemoteDomain_GetPayloadBufferSet_Result'>RemoteDomain_GetPayloadBufferSet_Result</a></code>
            </td>
        </tr>
</table>

### Invoke {#RemoteDomain.Invoke}

<p>A user invocation on the remote domain.</p>



#### Request {#RemoteDomain.Invoke_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>remote_thread_id</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>method_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>payload_buffer_id</code></td>
            <td>
                <code><a class='link' href='#PayloadBufferId'>PayloadBufferId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>input_arguments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ArgumentEntry'>ArgumentEntry</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>output_arguments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ArgumentEntry'>ArgumentEntry</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#RemoteDomain.Invoke_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RemoteDomain_Invoke_Result'>RemoteDomain_Invoke_Result</a></code>
            </td>
        </tr>
</table>

## SecureFastRpc {#SecureFastRpc}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=62)*
<p>This is a secure fastrpc protocol and provides certain privileged operations like attaching
to the root protection domain in a remote processor. Currently starnix is the only direct user
of this protocol, therefore we don't need an unsecure variant. If in the future we want to
provide this to client applications directly, we will need to make sure there is also an
UnsecureFastRpc protocol.</p>


### Allocate {#SecureFastRpc.Allocate}

<p>Allocate a contiguous region of memory of at least |size|. This memory is meant to be used
in |VmoArgument| typed arguments in an |InvokeParameters|. This vmo is owned exclusively
by the caller.</p>



#### Request {#SecureFastRpc.Allocate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#SecureFastRpc.Allocate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_Allocate_Result'>SecureFastRpc_Allocate_Result</a></code>
            </td>
        </tr>
</table>

### AttachRootDomain {#SecureFastRpc.AttachRootDomain}

<p>Attaches to the root (Guest OS) protection domain in the remote processor.
This domain can access to the memory of its own protection domain,
the memory of the user protection domains, and some system registers.</p>



#### Request {#SecureFastRpc.AttachRootDomain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#RemoteDomain'>RemoteDomain</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureFastRpc.AttachRootDomain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_AttachRootDomain_Result'>SecureFastRpc_AttachRootDomain_Result</a></code>
            </td>
        </tr>
</table>

### CreateStaticDomain {#SecureFastRpc.CreateStaticDomain}

<p>Creates the static (user) protection domain identified by |name| on the remote processor.
This is provided with a memory of size |memory_size|. This protection domain can access
only its own memory. Static domains are created for specific use cases like audio.</p>



#### Request {#SecureFastRpc.CreateStaticDomain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>memory_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#RemoteDomain'>RemoteDomain</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureFastRpc.CreateStaticDomain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_CreateStaticDomain_Result'>SecureFastRpc_CreateStaticDomain_Result</a></code>
            </td>
        </tr>
</table>

### GetCapabilities {#SecureFastRpc.GetCapabilities}

<p>Get the vector of capabilities from the remote processor.</p>



#### Request {#SecureFastRpc.GetCapabilities_Request}

&lt;EMPTY&gt;


#### Response {#SecureFastRpc.GetCapabilities_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_GetCapabilities_Result'>SecureFastRpc_GetCapabilities_Result</a></code>
            </td>
        </tr>
</table>

### GetChannelId {#SecureFastRpc.GetChannelId}

<p>Used to identify the channel id that this device instance talks to.
The channel id is associated with the remote processor target.</p>



#### Request {#SecureFastRpc.GetChannelId_Request}

&lt;EMPTY&gt;


#### Response {#SecureFastRpc.GetChannelId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_GetChannelId_Result'>SecureFastRpc_GetChannelId_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Argument  {#Argument data-text="Argument"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=42)*
<p>A FastRPC argument that lives in the shared |payload_buffer|.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Argument.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The start offset of the argument within the |payload_buffer|.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Argument.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Length of the argument.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteDomain_GetPayloadBufferSet_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RemoteDomain_GetPayloadBufferSet_Response data-text="RemoteDomain_GetPayloadBufferSet_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=111)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RemoteDomain_GetPayloadBufferSet_Response.buffers">
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SharedPayloadBuffer'>SharedPayloadBuffer</a>&gt;:100</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RemoteDomain_Invoke_Response  {#RemoteDomain_Invoke_Response data-text="RemoteDomain_Invoke_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=137)*

&lt;EMPTY&gt;

### SecureFastRpc_Allocate_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SecureFastRpc_Allocate_Response data-text="SecureFastRpc_Allocate_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=74)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SecureFastRpc_Allocate_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SecureFastRpc_AttachRootDomain_Response  {#SecureFastRpc_AttachRootDomain_Response data-text="SecureFastRpc_AttachRootDomain_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=88)*

&lt;EMPTY&gt;

### SecureFastRpc_CreateStaticDomain_Response  {#SecureFastRpc_CreateStaticDomain_Response data-text="SecureFastRpc_CreateStaticDomain_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=97)*

&lt;EMPTY&gt;

### SecureFastRpc_GetCapabilities_Response  {#SecureFastRpc_GetCapabilities_Response data-text="SecureFastRpc_GetCapabilities_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=79)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SecureFastRpc_GetCapabilities_Response.capabilities">
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;:256</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SecureFastRpc_GetChannelId_Response  {#SecureFastRpc_GetChannelId_Response data-text="SecureFastRpc_GetChannelId_Response"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=65)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SecureFastRpc_GetChannelId_Response.channel_id">
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SharedPayloadBuffer [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SharedPayloadBuffer data-text="SharedPayloadBuffer"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=24)*
<p>These buffers are allocated in the driver, and provided to the client for use by their id when
communicating with the driver through the |payload_buffer_id|.
The ids will be non-zero, as 0 will imply no buffer.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SharedPayloadBuffer.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#PayloadBufferId'>PayloadBufferId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SharedPayloadBuffer.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VmoArgument [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoArgument data-text="VmoArgument"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=30)*
<p>A FastRPC argument that lives in a standalone vmo.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VmoArgument.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The vmo that this argument lives in.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VmoArgument.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The start offset of the argument within the vmo.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VmoArgument.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Length of the argument.</p>
</td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### ArgumentEntry [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ArgumentEntry data-text="ArgumentEntry"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=51)*
<p>A single FastRPC argument.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ArgumentEntry.argument">
<td><h3 id="ArgumentEntry.argument" class="add-link hide-from-toc">1</h3></td>
            <td><code>argument</code></td>
            <td>
                <code><a class='link' href='#Argument'>Argument</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ArgumentEntry.vmo_argument">
<td><h3 id="ArgumentEntry.vmo_argument" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo_argument</code></td>
            <td>
                <code><a class='link' href='#VmoArgument'>VmoArgument</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RemoteDomain_GetPayloadBufferSet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RemoteDomain_GetPayloadBufferSet_Result data-text="RemoteDomain_GetPayloadBufferSet_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=111)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RemoteDomain_GetPayloadBufferSet_Result.response">
<td><h3 id="RemoteDomain_GetPayloadBufferSet_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteDomain_GetPayloadBufferSet_Response'>RemoteDomain_GetPayloadBufferSet_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteDomain_GetPayloadBufferSet_Result.err">
<td><h3 id="RemoteDomain_GetPayloadBufferSet_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteDomain_GetPayloadBufferSet_Result.framework_err">
<td><h3 id="RemoteDomain_GetPayloadBufferSet_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RemoteDomain_Invoke_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RemoteDomain_Invoke_Result data-text="RemoteDomain_Invoke_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=137)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RemoteDomain_Invoke_Result.response">
<td><h3 id="RemoteDomain_Invoke_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteDomain_Invoke_Response'>RemoteDomain_Invoke_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteDomain_Invoke_Result.err">
<td><h3 id="RemoteDomain_Invoke_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteDomain_Invoke_Result.framework_err">
<td><h3 id="RemoteDomain_Invoke_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureFastRpc_Allocate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SecureFastRpc_Allocate_Result data-text="SecureFastRpc_Allocate_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=74)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureFastRpc_Allocate_Result.response">
<td><h3 id="SecureFastRpc_Allocate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_Allocate_Response'>SecureFastRpc_Allocate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_Allocate_Result.err">
<td><h3 id="SecureFastRpc_Allocate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_Allocate_Result.framework_err">
<td><h3 id="SecureFastRpc_Allocate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureFastRpc_AttachRootDomain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureFastRpc_AttachRootDomain_Result data-text="SecureFastRpc_AttachRootDomain_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureFastRpc_AttachRootDomain_Result.response">
<td><h3 id="SecureFastRpc_AttachRootDomain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_AttachRootDomain_Response'>SecureFastRpc_AttachRootDomain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_AttachRootDomain_Result.err">
<td><h3 id="SecureFastRpc_AttachRootDomain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_AttachRootDomain_Result.framework_err">
<td><h3 id="SecureFastRpc_AttachRootDomain_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureFastRpc_CreateStaticDomain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureFastRpc_CreateStaticDomain_Result data-text="SecureFastRpc_CreateStaticDomain_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=97)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureFastRpc_CreateStaticDomain_Result.response">
<td><h3 id="SecureFastRpc_CreateStaticDomain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_CreateStaticDomain_Response'>SecureFastRpc_CreateStaticDomain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_CreateStaticDomain_Result.err">
<td><h3 id="SecureFastRpc_CreateStaticDomain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_CreateStaticDomain_Result.framework_err">
<td><h3 id="SecureFastRpc_CreateStaticDomain_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureFastRpc_GetCapabilities_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureFastRpc_GetCapabilities_Result data-text="SecureFastRpc_GetCapabilities_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=79)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureFastRpc_GetCapabilities_Result.response">
<td><h3 id="SecureFastRpc_GetCapabilities_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_GetCapabilities_Response'>SecureFastRpc_GetCapabilities_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_GetCapabilities_Result.err">
<td><h3 id="SecureFastRpc_GetCapabilities_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_GetCapabilities_Result.framework_err">
<td><h3 id="SecureFastRpc_GetCapabilities_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureFastRpc_GetChannelId_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureFastRpc_GetChannelId_Result data-text="SecureFastRpc_GetChannelId_Result"}
*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=65)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureFastRpc_GetChannelId_Result.response">
<td><h3 id="SecureFastRpc_GetChannelId_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureFastRpc_GetChannelId_Response'>SecureFastRpc_GetChannelId_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_GetChannelId_Result.err">
<td><h3 id="SecureFastRpc_GetChannelId_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureFastRpc_GetChannelId_Result.framework_err">
<td><h3 id="SecureFastRpc_GetChannelId_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_CAPABILITIES_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=17">MAX_CAPABILITIES_COUNT</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PAYLOAD_BUFFER_SET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=19">MAX_PAYLOAD_BUFFER_SET</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Capability">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=13">Capability</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="Error">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=11">Error</a></td>
            <td>
                <code>int32</code></td>
            <td><p>See this header for error definitions:
https://github.com/quic/fastrpc/blob/main/inc/AEEStdErr.h</p>
</td>
        </tr>
        <tr id="PayloadBufferId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=15">PayloadBufferId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### SecureService {#SecureService data-text="SecureService"}

*Defined in [fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=140)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.qualcomm.fastrpc/fastrpc.fidl;l=141">device</a></td>
            <td>
                <code>fuchsia.hardware.qualcomm.fastrpc/SecureFastRpc</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
