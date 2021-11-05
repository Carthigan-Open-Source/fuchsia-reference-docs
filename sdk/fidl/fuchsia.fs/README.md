<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.fs



## **PROTOCOLS**

## Admin {#Admin}
*Defined in [fuchsia.fs/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/admin.fidl;l=10)*

<p>Administration functionality for filesystems.</p>


### GetRoot {#Admin.GetRoot}

<p>Opens the given handle to the root directory of the filesystem.
If the open fails, the handle will be closed with an epitaph indicating
what went wrong.</p>


#### Request {#Admin.GetRoot_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Shutdown {#Admin.Shutdown}

<p>Shuts down the filesystem. Once the filesystem recieves the shutdown request, it will
complete any active requests before terminating, but will not respond to new requests. This
call blocks until all open connections to the filesystem are terminated and any underlying
block devices or other owned channels are released, then it responds to this request and
closes this channel.</p>


#### Request {#Admin.Shutdown_Request}
&lt;EMPTY&gt;


#### Response {#Admin.Shutdown_Response}
&lt;EMPTY&gt;

## Query {#Query}
*Defined in [fuchsia.fs/query.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/query.fidl;l=12)*

<p><code>Query</code> exposes objective filesystem information independent of specific
files and directories.</p>


### GetInfo {#Query.GetInfo}

<p>Queries the filesystem.</p>
<ul>
<li><code>info</code> see <a class='link' href='../fuchsia.fs/'>fuchsia.fs</a>/<a class='link' href='../fuchsia.fs/#FilesystemInfo'>FilesystemInfo</a> for details on the fields.</li>
</ul>


#### Request {#Query.GetInfo_Request}
&lt;EMPTY&gt;


#### Response {#Query.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Query_GetInfo_Result'>Query_GetInfo_Result</a></code>
            </td>
        </tr></table>

### IsNodeInFilesystem {#Query.IsNodeInFilesystem}

<p>Checks if a node is associated with this filesystem, given some token
representing a connection to that node.</p>


#### Request {#Query.IsNodeInFilesystem_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response {#Query.IsNodeInFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>is_in_filesystem</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**

### Query_GetInfo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Query_GetInfo_Response data-text="Query_GetInfo_Response"}
*Defined in [fuchsia.fs/query.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/query.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Query_GetInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FsType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FsType}
Type: <code>uint32</code>

*Defined in [fuchsia.fs/query.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/query.fidl;l=78)*

<p>The type of the filesystem.</p>
<p>This enum should be flexible, to accommodate future additions.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FsType.BLOBFS">
            <td><code>BLOBFS</code></td>
            <td><code>2657701153</code></td>
            <td>
</td>
        </tr><tr id="FsType.FACTORYFS">
            <td><code>FACTORYFS</code></td>
            <td><code>510217505</code></td>
            <td>
</td>
        </tr><tr id="FsType.FATFS">
            <td><code>FATFS</code></td>
            <td><code>3463007521</code></td>
            <td>
</td>
        </tr><tr id="FsType.MINFS">
            <td><code>MINFS</code></td>
            <td><code>1852394785</code></td>
            <td>
</td>
        </tr><tr id="FsType.MEMFS">
            <td><code>MEMFS</code></td>
            <td><code>1047088417</code></td>
            <td>
</td>
        </tr><tr id="FsType.FXFS">
            <td><code>FXFS</code></td>
            <td><code>1936095334</code></td>
            <td>
</td>
        </tr><tr id="FsType.F2FS">
            <td><code>F2FS</code></td>
            <td><code>4268313889</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### FilesystemInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FilesystemInfo data-text="FilesystemInfo"}


*Defined in [fuchsia.fs/query.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/query.fidl;l=34)*

<p>Information about a filesystem.</p>
<p>If a particular field is not applicable or not supported, implementations
should leave it absent.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FilesystemInfo.total_bytes">
            <td>1</td>
            <td><code>total_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of data bytes which may be stored in the filesystem.</p>

</td>
        </tr><tr id="FilesystemInfo.used_bytes">
            <td>2</td>
            <td><code>used_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of data bytes which are in use by the filesystem.
Note that this value may change in the mean time.</p>

</td>
        </tr><tr id="FilesystemInfo.total_nodes">
            <td>3</td>
            <td><code>total_nodes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of nodes which may be stored in the filesystem.</p>

</td>
        </tr><tr id="FilesystemInfo.used_nodes">
            <td>4</td>
            <td><code>used_nodes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of nodes used by the filesystem.
Note that this value may change in the mean time.</p>

</td>
        </tr><tr id="FilesystemInfo.free_shared_pool_bytes">
            <td>5</td>
            <td><code>free_shared_pool_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of space which may be allocated from the underlying
volume manager. Note that this value may change in the mean time.</p>

</td>
        </tr><tr id="FilesystemInfo.fs_id">
            <td>6</td>
            <td><code>fs_id</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>A globally unique identifier for this filesystem instance.</p>

</td>
        </tr><tr id="FilesystemInfo.block_size">
            <td>7</td>
            <td><code>block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size of a single filesystem block.</p>

</td>
        </tr><tr id="FilesystemInfo.max_node_name_size">
            <td>8</td>
            <td><code>max_node_name_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum length of a filesystem name.</p>

</td>
        </tr><tr id="FilesystemInfo.fs_type">
            <td>9</td>
            <td><code>fs_type</code></td>
            <td>
                <code><a class='link' href='#FsType'>FsType</a></code>
            </td>
            <td><p>A unique identifier for the type of the underlying filesystem.</p>

</td>
        </tr><tr id="FilesystemInfo.name">
            <td>10</td>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The name of the filesystem.</p>

</td>
        </tr><tr id="FilesystemInfo.device_path">
            <td>11</td>
            <td><code>device_path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Path'>Path</a></code>
            </td>
            <td><p>Path to the device backing this filesystem.</p>

</td>
        </tr></table>



## **UNIONS**

### Query_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Query_GetInfo_Result data-text="Query_GetInfo_Result"}
*Defined in [fuchsia.fs/query.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/query.fidl;l=17)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Query_GetInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Query_GetInfo_Response'>Query_GetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Query_GetInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_FS_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fs/query.fidl;l=73">MAX_FS_NAME_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length of the name of a filesystem.</p>

</td>
        </tr>
    
</table>



