<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.inspect

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## InspectSink {#InspectSink}
*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=25)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


### Escrow {#InspectSink.Escrow}

<p>Instructs the server to store the VMO provided to make its data
available to Inspect readers, even when the component that published
this VMO isn't running.</p>
<p>This is meant to be used when integrating with Component Framework's
Escrow APIs to enable stopping when IDLE but still ensure that some
useful diagnostics information is available.</p>
<p>The client must provide a <code>token</code> that will be used as a unique
identifier to this VMO by the the server. This token is an event pair, a
client must provide one end of this event pair and hold to the other end
(or escrow the handle it using Component APIs). If the server sees a
PEER_CLOSED on the handle it received, it will drop the VMO associated
with this token.</p>
<p>If any of the required arguments isn't passed the connection will be
closed.</p>
<p>To learn more about stopping IDLE components, please refer to:
https://fuchsia.dev/fuchsia-src/development/components/stop_idle</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#InspectSink.Escrow_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InspectSinkEscrowRequest'>InspectSinkEscrowRequest</a></code>
            </td>
        </tr>
</table>


### FetchEscrow {#InspectSink.FetchEscrow}

<p>Instructs the server to return (and stop tracking) the VMO associated
with the given token.</p>
<p>This is meant to be used when a component restarts and wants to fetch
Inspect data that it escrowed.</p>
<p>To learn more about stopping IDLE components, please refer to:
https://fuchsia.dev/fuchsia-src/development/components/stop_idle</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#InspectSink.FetchEscrow_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InspectSinkFetchEscrowRequest'>InspectSinkFetchEscrowRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#InspectSink.FetchEscrow_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InspectSink_FetchEscrow_Result'>InspectSink_FetchEscrow_Result</a></code>
            </td>
        </tr>
</table>

### Publish {#InspectSink.Publish}

<p>Publishes a handle to the <code>fuchsia.inspect.Tree</code> protocol that the
server can use to read Inspect data, including lazy nodes.</p>



#### Request {#InspectSink.Publish_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InspectSinkPublishRequest'>InspectSinkPublishRequest</a></code>
            </td>
        </tr>
</table>


## Tree {#Tree}
*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=56)*
<p>The Tree protocol represents a hierarchy of Inspect VMOs.</p>
<p>Link values stored in an Inspect file contain references to new
named files that contain a continuation of the data for the overall
hierarchy. Protocol Tree allows clients to request these named files so
long as the hosting component is still alive.</p>
<p>Connecting to a particular tree keeps the content for that Tree resident
in memory. Clients are recommended to traverse the trees in depth-first
order to reduce memory usage. Serving components are free to deny
connections to avoid unbounded memory usage.</p>


### GetContent {#Tree.GetContent}

<p>Get the content for the Inspect VMO backing this tree.</p>
<p>So long as the Tree connection is still maintained, the contents
of the tree are guaranteed to still be live. Once the connection is
lost, the serving component is free to clear the contents of returned
shared buffers.</p>
<p>Serving components may return different buffers to GetContent
requests for the same Tree.</p>



#### Request {#Tree.GetContent_Request}

&lt;EMPTY&gt;


#### Response {#Tree.GetContent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>content</code></td>
            <td>
                <code><a class='link' href='#TreeContent'>TreeContent</a></code>
            </td>
        </tr>
</table>

### ListBlobChildNames {#Tree.ListBlobChildNames}

<p>Iterate over the names of Blob children (<code>BlobProperty</code>) of this Tree.</p>
<p>The underlying list of blob children may change in between calls to
ListBlobChildNames and OpenBlobChild.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Tree.ListBlobChildNames_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tree_iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#TreeNameIterator'>TreeNameIterator</a></code>
            </td>
        </tr>
</table>


### ListChildNames {#Tree.ListChildNames}

<p>Iterate over the names of Trees that are children of this Tree.</p>
<p>The underlying list of children may change in between calls to
ListChildNames and OpenChild.</p>



#### Request {#Tree.ListChildNames_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tree_iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#TreeNameIterator'>TreeNameIterator</a></code>
            </td>
        </tr>
</table>


### OpenBlobChild {#Tree.OpenBlobChild}

<p>Open a Blob child by <code>child_name</code> (the <code>content</code> field of a
<code>LINK_VALUE</code> block with <code>LinkNodeDisposition::Blob</code>).</p>
<p>Returns a read-only VMO handle (<code>BlobVmo</code>) containing the 32-byte "BLOB"
header (which stores the logical byte length in <code>vmo_size</code>) followed by
the raw payload bytes. Readers MUST bound reads using <code>vmo_size</code> inside
the 32-byte "BLOB" header rather than <code>zx_vmo_get_size</code> or
<code>ZX_PROP_VMO_CONTENT_SIZE</code>, because Copy-on-Write (<code>Frozen</code>) and <code>Live</code>
blob VMOs are padded up to page boundaries and their VMO size properties
include trailing padding bytes.</p>
<p>Returns <code>zx.Status.NOT_FOUND</code> if no blob child with <code>child_name</code> exists,
or <code>zx.Status.UNAVAILABLE</code> if the blob VMO cannot currently be
snapshotted or duplicated.</p>
<p>Note: Unlike <code>GetContent</code>, this method returns a typed VMO handle
directly instead of <code>fuchsia.mem.Buffer</code>, since <code>fuchsia.mem.Buffer</code> is
deprecated for new FIDL APIs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Tree.OpenBlobChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>child_name</code></td>
            <td>
                <code><a class='link' href='#TreeName'>TreeName</a></code>
            </td>
        </tr>
</table>


#### Response {#Tree.OpenBlobChild_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Tree_OpenBlobChild_Result'>Tree_OpenBlobChild_Result</a></code>
            </td>
        </tr>
</table>

### OpenChild {#Tree.OpenChild}

<p>Open a child Tree by name.</p>
<p>If the child cannot be opened, the given request is closed.</p>



#### Request {#Tree.OpenChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>child_name</code></td>
            <td>
                <code><a class='link' href='#TreeName'>TreeName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>tree</code></td>
            <td>
                <code>server_end:<a class='link' href='#Tree'>Tree</a></code>
            </td>
        </tr>
</table>


## TreeNameIterator {#TreeNameIterator}
*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=34)*
<p>Iterator protocol for listing the names of children of a particular Tree.</p>


### GetNext {#TreeNameIterator.GetNext}

<p>Get the next batch of names.</p>
<p>Returns an empty vector and closes the channel when no more names are present.
Implementors may eagerly close the channel after sending the last batch.</p>



#### Request {#TreeNameIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#TreeNameIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TreeName'>TreeName</a>&gt;</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### EscrowToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EscrowToken data-text="EscrowToken"}
*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=9)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="EscrowToken.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Tree_OpenBlobChild_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Tree_OpenBlobChild_Response data-text="Tree_OpenBlobChild_Response"}
*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=116)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Tree_OpenBlobChild_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='#BlobVmo'>BlobVmo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### InspectSinkEscrowRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectSinkEscrowRequest data-text="InspectSinkEscrowRequest"}


*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=66)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectSinkEscrowRequest.vmo">
<td><h3 id="InspectSinkEscrowRequest.vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='#EscrowedVmo'>EscrowedVmo</a></code>
            </td>
            <td><p>The VMO containing Inspect data that the server will store.
Required</p>
</td>
        </tr>
        <tr id="InspectSinkEscrowRequest.token">
<td><h3 id="InspectSinkEscrowRequest.token" class="add-link hide-from-toc">2</h3></td>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#EscrowToken'>EscrowToken</a></code>
            </td>
            <td><p>The token identifying this VMO and also serving as a controller to
stop storing this VMO in the server.
Required</p>
</td>
        </tr>
        <tr id="InspectSinkEscrowRequest.name">
<td><h3 id="InspectSinkEscrowRequest.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>An optional name to identify this VMO, that can be human readable.</p>
<p>Optional</p>
</td>
        </tr>
        <tr id="InspectSinkEscrowRequest.tree">
<td><h3 id="InspectSinkEscrowRequest.tree" class="add-link hide-from-toc">4</h3></td>
            <td><code>tree</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>An optional reference to the Tree that was previously provided to
the server using <code>Publish</code>. The server will drop the handle
associated with that tree connection, triggering a peer closed on
the tree server. This enables the client to ensure the following:</p>
<ul>
<li>Tree data and escrowed data won't be present twice in snapshots.</li>
<li>The caller can know when to stop serving the tree, preventing data
missing from snapshots.</li>
</ul>
<p>If <code>name</code> isn't provided, the <code>name</code> of this Inspect will be the one
associated with this tree.</p>
<p>If the server isn't tracking any handle associated with the source
component with this koid, this will be ignored and treated as if
nothing had been provided.</p>
<p>Optional</p>
</td>
        </tr>
</table>

### InspectSinkFetchEscrowRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectSinkFetchEscrowRequest data-text="InspectSinkFetchEscrowRequest"}


*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=110)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectSinkFetchEscrowRequest.token">
<td><h3 id="InspectSinkFetchEscrowRequest.token" class="add-link hide-from-toc">1</h3></td>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#EscrowToken'>EscrowToken</a></code>
            </td>
            <td><p>The token associated with the VMO taht we want to fetch. If this
token isn't associated with any VMO the response will be empty.</p>
<p>Required</p>
</td>
        </tr>
        <tr id="InspectSinkFetchEscrowRequest.tree">
<td><h3 id="InspectSinkFetchEscrowRequest.tree" class="add-link hide-from-toc">2</h3></td>
            <td><code>tree</code></td>
            <td>
                <code>client_end:<a class='link' href='#Tree'>Tree</a></code>
            </td>
            <td><p>A handle that the server can use to continue reading data associated
with this VMO. The previous name that the component had given to
this VMO will be maintained. This would be equivalent to calling
<code>Publish</code> with the return VMO, except that it removes the race that
can happen if Inspect data is read, between the time that the
component fetches the VMO and publishes a tree for it.</p>
<p>Optional</p>
</td>
        </tr>
</table>

### InspectSinkPublishRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectSinkPublishRequest data-text="InspectSinkPublishRequest"}


*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=28)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectSinkPublishRequest.tree">
<td><h3 id="InspectSinkPublishRequest.tree" class="add-link hide-from-toc">1</h3></td>
            <td><code>tree</code></td>
            <td>
                <code>client_end:<a class='link' href='#Tree'>Tree</a></code>
            </td>
            <td><p>The Tree that the server will use to fetch Inspect data.</p>
<p>The connection will be closed if this isn't provided.</p>
<p>Required</p>
</td>
        </tr>
        <tr id="InspectSinkPublishRequest.name">
<td><h3 id="InspectSinkPublishRequest.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>A name to identify this tree from the client perspective. This name
isn't required to be unique across multiple trees. Multiple trees
published under the same name are accepted and will not overwrite
previously published trees.</p>
<p>Optional</p>
</td>
        </tr>
</table>

### InspectSink_FetchEscrow_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectSink_FetchEscrow_Response data-text="InspectSink_FetchEscrow_Response"}


*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=126)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectSink_FetchEscrow_Response.vmo">
<td><h3 id="InspectSink_FetchEscrow_Response.vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='#EscrowedVmo'>EscrowedVmo</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TreeContent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TreeContent data-text="TreeContent"}


*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=28)*
<p>The content of a specific Inspect Tree.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TreeContent.buffer">
<td><h3 id="TreeContent.buffer" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>Buffer containing the bytes of a tree in Inspect format.</p>
</td>
        </tr>
</table>


## **UNIONS**

### InspectSink_FetchEscrow_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectSink_FetchEscrow_Result data-text="InspectSink_FetchEscrow_Result"}
*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=126)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectSink_FetchEscrow_Result.response">
<td><h3 id="InspectSink_FetchEscrow_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InspectSink_FetchEscrow_Response'>InspectSink_FetchEscrow_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InspectSink_FetchEscrow_Result.framework_err">
<td><h3 id="InspectSink_FetchEscrow_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Tree_OpenBlobChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Tree_OpenBlobChild_Result data-text="Tree_OpenBlobChild_Result"}
*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=116)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Tree_OpenBlobChild_Result.response">
<td><h3 id="Tree_OpenBlobChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tree_OpenBlobChild_Response'>Tree_OpenBlobChild_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Tree_OpenBlobChild_Result.err">
<td><h3 id="Tree_OpenBlobChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Tree_OpenBlobChild_Result.framework_err">
<td><h3 id="Tree_OpenBlobChild_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="DEFAULT_TREE_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=21">DEFAULT_TREE_NAME</a></td>
                    <td><code>root</code></td>
                    <td><code>String</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=18">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>
</td>
        </tr>
        <tr id="MAX_TREE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=10">MAX_TREE_NAME_LENGTH</a></td>
                <td>
                    <code>2040</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length of an Inspect Tree, specified by the format.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BlobVmo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=24">BlobVmo</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><p>A read-only VMO handle returned by <a class='link' href='#Tree.OpenBlobChild'>Tree.OpenBlobChild</a>.</p>
<p>Note: New methods on <a class='link' href='#Tree'>Tree</a> transfer a typed read-only VMO handle directly
rather than <code>fuchsia.mem.Buffer</code> (used by the older <a class='link' href='#Tree.GetContent'>Tree.GetContent</a>
method) because <code>fuchsia.mem.Buffer</code> is deprecated for new FIDL APIs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="EscrowedVmo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=14">EscrowedVmo</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="TreeName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=16">TreeName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_TREE_NAME_LENGTH'>MAX_TREE_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr>
</table>
