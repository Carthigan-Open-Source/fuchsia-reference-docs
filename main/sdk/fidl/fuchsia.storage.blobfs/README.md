<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.storage.blobfs

<p>Provides control of the blobfs overwrite preference to the product.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


## **PROTOCOLS**

## OverwriteConfiguration {#OverwriteConfiguration}
*Defined in [fuchsia.storage.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.blobfs/blobfs.fidl;l=34)*
<p>Provides control of the blobfs overwrite configuration to the product, which
controls how it reponds to <code>fuchsia.fxfs.BlobCreator.NeedsOverwrite</code>
during updates and what format all writes will use.</p>


### Set {#OverwriteConfiguration.Set}

<p>Set the current configuration.</p>



#### Request {#OverwriteConfiguration.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>overwrite_format</code></td>
            <td>
                <code><a class='link' href='#OverwriteFormat'>OverwriteFormat</a></code>
            </td>
        </tr>
</table>


#### Response {#OverwriteConfiguration.Set_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#OverwriteConfiguration_Set_Result'>OverwriteConfiguration_Set_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### OverwriteConfiguration_Set_Response  {#OverwriteConfiguration_Set_Response data-text="OverwriteConfiguration_Set_Response"}
*Defined in [fuchsia.storage.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.blobfs/blobfs.fidl;l=38)*

&lt;EMPTY&gt;


## **ENUMS**

### OverwriteFormat [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OverwriteFormat data-text="OverwriteFormat"}
Type: <code>uint32</code>

*Defined in [fuchsia.storage.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.blobfs/blobfs.fidl;l=12)*
<p>The list of configuration options.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OverwriteFormat.NO_OVERWRITE">
<td><h3 id="OverwriteFormat.NO_OVERWRITE" class="add-link hide-from-toc">NO_OVERWRITE</h3></td>
            <td><code>1</code></td>
            <td><p>Instructs Blobfs to always respond false to
<code>fuchsia.fxfs.BlobCreator.NeedsOverwrite</code>. Blobs written will use the
the default format in the filesystem superblock. Note that this does not
prevent a caller from overwriting a blob.</p>
</td>
        </tr>
        <tr id="OverwriteFormat.OVERWRITE_TO_COMPACT">
<td><h3 id="OverwriteFormat.OVERWRITE_TO_COMPACT" class="add-link hide-from-toc">OVERWRITE_TO_COMPACT</h3></td>
            <td><code>2</code></td>
            <td><p>Instructs Blobfs to respond true to
<code>fuchsia.fxfs.BlobCreator.NeedsOverwrite</code> for existing blobs not in
compact format, and all blobs written will be written in compact format.</p>
</td>
        </tr>
        <tr id="OverwriteFormat.OVERWRITE_TO_PADDED">
<td><h3 id="OverwriteFormat.OVERWRITE_TO_PADDED" class="add-link hide-from-toc">OVERWRITE_TO_PADDED</h3></td>
            <td><code>3</code></td>
            <td><p>Instructs Blobfs to respond true to
<code>fuchsia.fxfs.BlobCreator.NeedsOverwrite</code> for existing blobs not in
padded format, and all blobs written will be written in padded format.</p>
</td>
        </tr>
</table>



## **UNIONS**

### OverwriteConfiguration_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#OverwriteConfiguration_Set_Result data-text="OverwriteConfiguration_Set_Result"}
*Defined in [fuchsia.storage.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.blobfs/blobfs.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="OverwriteConfiguration_Set_Result.response">
<td><h3 id="OverwriteConfiguration_Set_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#OverwriteConfiguration_Set_Response'>OverwriteConfiguration_Set_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="OverwriteConfiguration_Set_Result.err">
<td><h3 id="OverwriteConfiguration_Set_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



