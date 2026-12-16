<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.fs

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Admin {#Admin}
*Defined in [fuchsia.fs/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/admin.fidl;l=8)*
<p>Administration functionality for filesystems.</p>


### Shutdown {#Admin.Shutdown}

<p>Shuts down the filesystem. Once the filesystem receives the shutdown request, it will
complete any active requests before terminating, but will not respond to new requests. This
call blocks until all open connections to the filesystem are terminated and any underlying
block devices or other owned channels are released, then it responds to this request and
closes this channel.</p>



#### Request {#Admin.Shutdown_Request}

&lt;EMPTY&gt;


#### Response {#Admin.Shutdown_Response}

&lt;EMPTY&gt;



## **ENUMS**

### VfsType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VfsType data-text="VfsType"}
Type: <code>uint32</code>

*Defined in [fuchsia.fs/const.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/const.fidl;l=7)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VfsType.BLOBFS">
<td><h3 id="VfsType.BLOBFS" class="add-link hide-from-toc">BLOBFS</h3></td>
            <td><code>2657701153</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.FATFS">
<td><h3 id="VfsType.FATFS" class="add-link hide-from-toc">FATFS</h3></td>
            <td><code>3463007521</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.MINFS">
<td><h3 id="VfsType.MINFS" class="add-link hide-from-toc">MINFS</h3></td>
            <td><code>1852394785</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.MEMFS">
<td><h3 id="VfsType.MEMFS" class="add-link hide-from-toc">MEMFS</h3></td>
            <td><code>1047088417</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.FACTORYFS">
<td><h3 id="VfsType.FACTORYFS" class="add-link hide-from-toc">FACTORYFS</h3></td>
            <td><code>510217505</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.FXFS">
<td><h3 id="VfsType.FXFS" class="add-link hide-from-toc">FXFS</h3></td>
            <td><code>1936095334</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.F2FS">
<td><h3 id="VfsType.F2FS" class="add-link hide-from-toc">F2FS</h3></td>
            <td><code>4268313889</code></td>
            <td></td>
        </tr>
        <tr id="VfsType.EROFS">
<td><h3 id="VfsType.EROFS" class="add-link hide-from-toc">EROFS</h3></td>
            <td><code>1701998438</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>





