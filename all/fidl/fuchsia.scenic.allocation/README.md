[TOC]

# fuchsia.scenic.allocation


## **PROTOCOLS**

## Allocator {#Allocator}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=27)*


### RegisterBufferCollection {#fuchsia.scenic.allocation/Allocator.RegisterBufferCollection}

<p>A BufferCollection is a set of VMOs created by Sysmem and shared by a number of
participants, one of which is the Flatland Renderer. Some content, such as Images, use a
BufferCollection as their backing memory.</p>
<p>Clients can send <code>export_token</code> to register buffer collections with Allocator to be used
later in <a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland'>Flatland</a> instances or other Scenic APIs. For
example, by passing a <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a> containing the matching peer of
<a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a>, they can create image resources via
<a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland.CreateImage'>Flatland.CreateImage</a>. Clients should wait for the response
before using <code>export_token</code>.</p>
<p>Flatland participates in the allocation of buffers by setting constraints on the
BufferCollection referenced by <code>buffer_collection_token</code>. It will not block on buffers
being allocated until the client creates content using the BufferCollection.</p>
<p>The buffer collection registered with <code>export_token</code> is available and kept alive as long
as the client holds a valid <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>. They will be garbage collected
when all <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>s are closed and all the associated Image resources
are released.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>export_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a></code>
            </td>
        </tr><tr>
            <td><code>buffer_collection_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Result'>Allocator_RegisterBufferCollection_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Allocator_RegisterBufferCollection_Response {#Allocator_RegisterBufferCollection_Response}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BufferCollectionExportToken {#BufferCollectionExportToken}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=16)*

<p>A typed wrapper for an eventpair, representing the registry endpoint of a buffer collection.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferCollectionExportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BufferCollectionImportToken {#BufferCollectionImportToken}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=22)*

<p>A typed wrapper for an eventpair, representing the Image import endpoint of a buffer
collection.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferCollectionImportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### RegisterBufferCollectionError {#RegisterBufferCollectionError}
Type: <code>uint32</code>

*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterBufferCollectionError.BAD_OPERATION">
            <td><code>BAD_OPERATION</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Allocator_RegisterBufferCollection_Result {#Allocator_RegisterBufferCollection_Result}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Allocator_RegisterBufferCollection_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Response'>Allocator_RegisterBufferCollection_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Allocator_RegisterBufferCollection_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionError'>RegisterBufferCollectionError</a></code>
            </td>
            <td></td>
        </tr></table>







