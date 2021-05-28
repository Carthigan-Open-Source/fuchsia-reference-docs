[TOC]

# fuchsia.scenic.allocation


## **PROTOCOLS**

## Allocator {#Allocator}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=76)*


### RegisterBufferCollection {#Allocator.RegisterBufferCollection}

<p>A BufferCollection is a set of VMOs created by Sysmem and shared by a number of
participants, one of which is the Flatland Renderer. Some content, such as Images, use a
BufferCollection as their backing memory.</p>
<p>See <a class='link' href='#RegisterBufferCollectionArgs'>RegisterBufferCollectionArgs</a> for information on each argument.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionArgs'>RegisterBufferCollectionArgs</a></code>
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
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BufferCollectionExportToken {#BufferCollectionExportToken}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=16)*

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
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=22)*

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

*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=11)*

<p>The set of error codes returned by Allocator::RegisterBufferCollection().</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterBufferCollectionError.BAD_OPERATION">
            <td><code>BAD_OPERATION</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### RegisterBufferCollectionUsage {#RegisterBufferCollectionUsage}
Type: <code>uint32</code>

*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=27)*

<p>The possible usages for registered buffer collection.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterBufferCollectionUsage.DEFAULT">
            <td><code>DEFAULT</code></td>
            <td><code>0</code></td>
            <td><p>DEFAULT means that the specified buffer collection will be used for
Flatland and gfx image creation.</p>
<p>See <a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland.CreateImage'>Flatland.CreateImage</a> for more.</p>
</td>
        </tr><tr id="RegisterBufferCollectionUsage.SCREENSHOT">
            <td><code>SCREENSHOT</code></td>
            <td><code>1</code></td>
            <td><p>SCREENSHOT means that the specified buffer collection will be used for
screenshotting purposes.</p>
</td>
        </tr></table>



## **TABLES**

### RegisterBufferCollectionArgs {#RegisterBufferCollectionArgs}


*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=41)*

<p>The table of arguments for <a class='link' href='#RegisterBufferCollection'>RegisterBufferCollection</a>. Note that some
fields below are REQUIRED.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RegisterBufferCollectionArgs.export_token">
            <td>1</td>
            <td><code>export_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a></code>
            </td>
            <td><p>Clients can send <a class='link' href='#export_token'>export_token</a> to register buffer collections with Allocator to be used
later in <a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland'>Flatland</a> instances or other Scenic APIs, such as
Screenshot.</p>
<p>For example, by passing a <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a> containing the matching peer of
<a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a>, they can create image resources via
<a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland.CreateImage'>Flatland.CreateImage</a>.</p>
<p>Clients should wait for the response before using <code>import_token</code>.</p>
<p>This field is REQUIRED.</p>
</td>
        </tr><tr id="RegisterBufferCollectionArgs.buffer_collection_token">
            <td>2</td>
            <td><code>buffer_collection_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td><p>Flatland participates in the allocation of buffers by setting constraints on the
BufferCollection referenced by <code>buffer_collection_token</code>. It will not block on buffers
being allocated until the client creates content using the BufferCollection.</p>
<p>The buffer collection registered with <code>export_token</code> is available and kept alive as long
as the client holds a valid <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>. They will be garbage collected
when all <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>s are closed and all the associated Image resources
are released.</p>
<p>This field is REQUIRED.</p>
</td>
        </tr><tr id="RegisterBufferCollectionArgs.usage">
            <td>3</td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionUsage'>RegisterBufferCollectionUsage</a></code>
            </td>
            <td><p>The client can register a buffer collection for various uses, each
coming with their own unique constraints.</p>
<p>This field is OPTIONAL. If <code>usage</code> is omitted it will be treated as if
it has the DEFAULT option.</p>
</td>
        </tr></table>



## **UNIONS**

### Allocator_RegisterBufferCollection_Result {#Allocator_RegisterBufferCollection_Result}
*Defined in [fuchsia.scenic.allocation/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scenic.allocation/allocator.fidl;l=83)*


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







