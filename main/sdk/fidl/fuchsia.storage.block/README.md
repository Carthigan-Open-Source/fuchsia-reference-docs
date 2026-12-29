<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.storage.block

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Block {#Block}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=421)*
<p>Defines access to a device which is accessible in block-granularity chunks
for reading and writing.</p>


### ConnectMapper {#Block.ConnectMapper}

<p>Connects to the device's Mapper protocol, allowing read-only mapped page-in.
Since the caller already holds a handle to Block (which grants full read/write access
to the device), this method provides a direct way to obtain the corresponding Mapper
protocol without requiring an out-of-band channel or separate capability routing.</p>
<p>If the device or driver does not support the Mapper protocol, ZX_ERR_NOT_SUPPORTED
is returned.</p>



#### Request {#Block.ConnectMapper_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Mapper'>Mapper</a></code>
            </td>
        </tr>
</table>


#### Response {#Block.ConnectMapper_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Block_ConnectMapper_Result'>Block_ConnectMapper_Result</a></code>
            </td>
        </tr>
</table>

### Destroy {#Block.Destroy}

<p>Destroys the current volume, removing it from the VolumeManager, and
freeing all underlying storage. The connection to the volume is also closed.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device is not a volume.</p>



#### Request {#Block.Destroy_Request}

&lt;EMPTY&gt;


#### Response {#Block.Destroy_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### Extend {#Block.Extend}

<p>Extends the mapping of this partition.</p>
<p>The ability to extend the partition is dependent on having sufficient free space on the
underlying device, having sufficient free slots for tracking the bytes in the volume
manager header, and the partition limit (see VolumeManager.SetPartitionLimit).</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device is not a volume.</p>



#### Request {#Block.Extend_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_slice</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Block.Extend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### GetInfo {#Block.GetInfo}

<p>Get information about the underlying block device.</p>



#### Request {#Block.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#Block.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Block_GetInfo_Result'>Block_GetInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetInstanceGuid {#Block.GetInstanceGuid}

<p>Gets the instance GUID of the partition (if one exists).
If the partition has no instance GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>



#### Request {#Block.GetInstanceGuid_Request}

&lt;EMPTY&gt;


#### Response {#Block.GetInstanceGuid_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a>?</code>
            </td>
        </tr>
</table>

### GetMetadata {#Block.GetMetadata}

<p>Gets the metadata for the partition.</p>
<p>Fields may be absent if the partition doesn't have the given metadata.</p>



#### Request {#Block.GetMetadata_Request}

&lt;EMPTY&gt;


#### Response {#Block.GetMetadata_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Block_GetMetadata_Result'>Block_GetMetadata_Result</a></code>
            </td>
        </tr>
</table>

### GetName {#Block.GetName}

<p>Gets the name of the partition (if one exists).
If the partition has no name, ZX_ERR_NOT_SUPPORTED is returned.</p>



#### Request {#Block.GetName_Request}

&lt;EMPTY&gt;


#### Response {#Block.GetName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128?</code>
            </td>
        </tr>
</table>

### GetTypeGuid {#Block.GetTypeGuid}

<p>Gets the type GUID of the partition (if one exists).
If the partition has no type GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>



#### Request {#Block.GetTypeGuid_Request}

&lt;EMPTY&gt;


#### Response {#Block.GetTypeGuid_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a>?</code>
            </td>
        </tr>
</table>

### GetVolumeInfo {#Block.GetVolumeInfo}

<p>Returns the information about this volume and the volume manager it is embedded in.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device is not a volume.</p>



#### Request {#Block.GetVolumeInfo_Request}

&lt;EMPTY&gt;


#### Response {#Block.GetVolumeInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>manager</code></td>
            <td>
                <code><a class='link' href='#VolumeManagerInfo'>VolumeManagerInfo</a>?</code>
            </td>
        </tr>
        <tr>
            <td><code>volume</code></td>
            <td>
                <code><a class='link' href='#VolumeInfo'>VolumeInfo</a>?</code>
            </td>
        </tr>
</table>

### OpenSession {#Block.OpenSession}

<p>Opens a new FIFO-based session on the block device.</p>



#### Request {#Block.OpenSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>session</code></td>
            <td>
                <code>server_end:<a class='link' href='#Session'>Session</a></code>
            </td>
        </tr>
</table>


### OpenSessionWithOptions {#Block.OpenSessionWithOptions}

<p>Opens a new FIFO-based session on the block device, with additional options.</p>
<h1>Mappings</h1>
<p>The <code>mappings</code> argument is a list of logical -&gt; physical block mappings, which the server
will transparently apply to device offsets in block FIFO requests within this session.
The mappings are logically contiguous starting from logical offset 0.</p>
<p>This interface is intended to be used internally between nested Block implementations, in
order to provide passthrough I/O.  For example, a fixed partition map (e.g. GPT) will serve
a Block protocol for each partition, and will respond to OpenSession requests by calling
OpenSessionWithOptions on the underlying block device, providing mappings which translate
block offsets which are relative to (and bounded by) the partition to absolute offsets on
the device.</p>
<p>Mappings can only ever restrict the visible range of a device; servers will reject mappings
which exceed the range of the device.</p>
<p>If <code>mappings</code> is empty, the session channel will be closed with epitaph
<code>ZX_ERR_INVALID_ARGS</code>.</p>



#### Request {#Block.OpenSessionWithOptions_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>session</code></td>
            <td>
                <code>server_end:<a class='link' href='#Session'>Session</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mappings</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BlockOffsetMapping'>BlockOffsetMapping</a>&gt;:4</code>
            </td>
        </tr>
</table>


### QuerySlices {#Block.QuerySlices}

<p>Returns the number of contiguous allocated (or unallocated) vslices
starting from each vslice.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device is not a volume.</p>



#### Request {#Block.QuerySlices_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_slices</code></td>
            <td>
                <code>vector&lt;uint64&gt;:16</code>
            </td>
        </tr>
</table>


#### Response {#Block.QuerySlices_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>response</code></td>
            <td>
                <code>array&lt;<a class='link' href='#VsliceRange'>VsliceRange</a>,&nbsp;16&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>response_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

### Shrink {#Block.Shrink}

<p>Shrinks a virtual partition. Returns <code>ZX_OK</code> if ANY slices are
freed, even if part of the requested range contains unallocated slices.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if the device is not a volume.</p>



#### Request {#Block.Shrink_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_slice</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Block.Shrink_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

## Mapper {#Mapper}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=558)*
<p>Exposed by the block driver, routed via fshost to pkg-cache.</p>


### OpenSession {#Mapper.OpenSession}

<p>Bootstraps the driver mapper with the mapping VMO and verifier handles.</p>



#### Request {#Mapper.OpenSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>session</code></td>
            <td>
                <code>server_end:<a class='link' href='#MapperSession'>MapperSession</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mapping_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>port</code></td>
            <td>
                <code>handle&lt;port&gt;?</code>
            </td>
        </tr>
        <tr>
            <td><code>delivery_queue</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr>
</table>


#### Response {#Mapper.OpenSession_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Mapper_OpenSession_Result'>Mapper_OpenSession_Result</a></code>
            </td>
        </tr>
</table>

## MapperSession {#MapperSession}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=594)*
<p>Represents an active driver mapping session.</p>


### Close {#MapperSession.Close}

<p>Terminates the connection.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.</p>
<p>Servers, after sending the status response, should close the connection
regardless of status and without sending an epitaph.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without knowing when the close has completed or its
status.</p>



#### Request {#MapperSession.Close_Request}

&lt;EMPTY&gt;


#### Response {#MapperSession.Close_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Closeable_Close_Result'>Closeable_Close_Result</a></code>
            </td>
        </tr>
</table>

### CloseVmo {#MapperSession.CloseVmo}

<p>Closes or unregisters the VMO associated with <code>key</code> (created via <code>CreateVmo</code> or
registered via <code>RegisterVmo</code>).</p>



#### Request {#MapperSession.CloseVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


### CreateVmo {#MapperSession.CreateVmo}

<p>Creates a pager-backed VMO of <code>size</code> bytes and returns its assigned session <code>key</code>.
Page faults on this VMO are handled directly by the driver mapper.</p>



#### Request {#MapperSession.CreateVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#CreateVmoOptions'>CreateVmoOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#MapperSession.CreateVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#MapperSession_CreateVmo_Result'>MapperSession_CreateVmo_Result</a></code>
            </td>
        </tr>
</table>

### OpenChildSession {#MapperSession.OpenChildSession}

<p>Opens a child mapper session backed by mappings in this parent session.
When a parent session is closed, all child sessions opened from it are closed as well.
On error, <code>session</code> is closed with an epitaph.</p>



#### Request {#MapperSession.OpenChildSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>session</code></td>
            <td>
                <code>server_end:<a class='link' href='#MapperSession'>MapperSession</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mapping_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ChildSessionOptions'>ChildSessionOptions</a></code>
            </td>
        </tr>
</table>


### RecordProfile {#MapperSession.RecordProfile}

<p>Starts recording an access profile for this mapper session.</p>



#### Request {#MapperSession.RecordProfile_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>recording</code></td>
            <td>
                <code>server_end:<a class='link' href='#Recording'>Recording</a></code>
            </td>
        </tr>
</table>


#### Response {#MapperSession.RecordProfile_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#MapperSession_RecordProfile_Result'>MapperSession_RecordProfile_Result</a></code>
            </td>
        </tr>
</table>

### RegisterVmo {#MapperSession.RegisterVmo}

<p>Registers a read-only handle to an externally paged VMO for <code>key</code> on this session so
child sessions backed by <code>key</code> can read verified metadata (such as EROFS zmaps)
directly from <code>vmo</code>. Only supported on root sessions with an external pager (returns
<code>ZX_ERR_NOT_SUPPORTED</code> on direct-pager or child sessions).</p>
<p>Constraints on <code>vmo</code>:</p>
<ul>
<li>Must have <code>ZX_RIGHT_READ</code> (otherwise returns <code>ZX_ERR_ACCESS_DENIED</code>). Callers should
pass a read-only handle (e.g., <code>ZX_RIGHT_READ | ZX_RIGHT_BASIC</code>).</li>
<li>Must not be backed by a child session's pager (typically it is backed by this root
session's external pager), so reading evicted metadata pages from <code>vmo</code> on a child
pager thread cannot deadlock against itself.</li>
<li>When <code>vmo</code> is externally paged, the caller must detach it (<code>zx_pager_detach_vmo</code>)
before tearing down its pager or retiring the VMO so any in-flight reads fail
synchronously with <code>ZX_ERR_BAD_STATE</code> rather than blocking indefinitely.</li>
</ul>
<p>Calling <code>RegisterVmo</code> again for an existing <code>key</code> replaces the previously registered
handle. The handle is released automatically when <code>key</code> is closed (<code>CloseBlob</code>) or when
this session closes, or explicitly via <code>CloseVmo</code>.</p>



#### Request {#MapperSession.RegisterVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
</table>


#### Response {#MapperSession.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#MapperSession_RegisterVmo_Result'>MapperSession_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

## Recording {#Recording}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=653)*
<p>Represents an active profile recording on a <code>MapperSession</code>.</p>


### Stop {#Recording.Stop}

<p>Stops the profile recording and returns the recorded profile data in <code>vmo</code> (encoding the
session <code>key</code> and readahead-aligned logical byte offset of each read).</p>



#### Request {#Recording.Stop_Request}

&lt;EMPTY&gt;


#### Response {#Recording.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Recording_Stop_Result'>Recording_Stop_Result</a></code>
            </td>
        </tr>
</table>

## Session {#Session}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=146)*
<p>Represents a session with a block device.</p>
<p>This protocol encodes the underlying object's lifetime in both directions; the underlying object
is alive iff both ends of the protocol are open. That is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer exists.</li>
</ul>
<p>The object can be destroyed synchronously using <a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Closeable.Close'>Closeable.Close</a>.</p>


### AttachVmo {#Session.AttachVmo}

<p>Attaches a VMO to the session. Resizable VMOs are not supported and will return
<code>ZX_ERR_INVALID_ARGS</code>.</p>
<p>Returns an identifier that can be used to refer to the VMO.</p>



#### Request {#Session.AttachVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Session.AttachVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_AttachVmo_Result'>Session_AttachVmo_Result</a></code>
            </td>
        </tr>
</table>

### Close {#Session.Close}

<p>Terminates the connection.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.</p>
<p>Servers, after sending the status response, should close the connection
regardless of status and without sending an epitaph.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without knowing when the close has completed or its
status.</p>



#### Request {#Session.Close_Request}

&lt;EMPTY&gt;


#### Response {#Session.Close_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Closeable_Close_Result'>Closeable_Close_Result</a></code>
            </td>
        </tr>
</table>

### GetFifo {#Session.GetFifo}

<p>Returns a handle to the client end of the FIFO.</p>



#### Request {#Session.GetFifo_Request}

&lt;EMPTY&gt;


#### Response {#Session.GetFifo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_GetFifo_Result'>Session_GetFifo_Result</a></code>
            </td>
        </tr>
</table>

### RegisterKey {#Session.RegisterKey}

<p>Registers an inline encryption key handle (<code>key_token</code> returned by
<code>fuchsia.hardware.inlineencryption/Device.ProgramKey</code>) with this session.</p>
<p>Returns a session-scoped <code>slot</code> token that can be passed in
<code>BlockFifoRequest.slot</code> when <code>BlockIoFlag.INLINE_ENCRYPTION_ENABLED</code> is set.</p>
<ul>
<li>error <code>ZX_ERR_ACCESS_DENIED</code> if <code>key_token</code> is not a valid inline encryption key token
for this block device, or if the key has been evicted.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if the device does not support inline encryption.</li>
</ul>



#### Request {#Session.RegisterKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Session.RegisterKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_RegisterKey_Result'>Session_RegisterKey_Result</a></code>
            </td>
        </tr>
</table>

## VolumeManager {#VolumeManager}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=308)*
<p>VolumeManager controls a collection of Volumes.</p>


### Activate {#VolumeManager.Activate}

<p>Atomically marks a vpartition (by instance GUID) as inactive, while finding
another partition (by instance GUID) and marking it as active.</p>
<p>If the "old" partition does not exist, the GUID is ignored.
If the "old" partition is the same as the "new" partition, the "old"
GUID is ignored.
If the "new" partition does not exist, <code>ZX_ERR_NOT_FOUND</code> is returned.</p>
<p>This function does not destroy the "old" partition, it just marks it as
inactive -- to reclaim that space, the "old" partition must be explicitly
destroyed.  This destruction can also occur automatically when the FVM driver
is rebound (i.e., on reboot).</p>
<p>This function may be useful for A/B updates within the FVM,
since it will allow activating updated partitions.</p>



#### Request {#VolumeManager.Activate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>old_guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>new_guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
</table>


#### Response {#VolumeManager.Activate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### AllocatePartition {#VolumeManager.AllocatePartition}

<p>Allocates a virtual partition with the requested features.</p>
<p><code>slice_count</code> is the number of slices initially allocated to the partition, at
offset zero. The number of slices allocated to a new partition must be at least one.
<code>type</code> and <code>value</code> indicate type and instance GUIDs for the partition, respectively.
<code>name</code> indicates the name of the new partition.</p>



#### Request {#VolumeManager.AllocatePartition_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#VolumeManager.AllocatePartition_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### GetInfo {#VolumeManager.GetInfo}

<p>Gets the VolumeManagerInfo describing this instance of the <code>VolumeManager</code>.</p>
<p><strong>NOTE</strong>: GetInfo() is used to synchronize child partition device visibility with devfs.
Implementations must only respond once all child partitions of <code>VolumeManager</code> have been
added to devfs, to guarantee clients can safely enumerate them.</p>
<p>See https://fxbug.dev/42077585 for more information.</p>



#### Request {#VolumeManager.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#VolumeManager.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#VolumeManagerInfo'>VolumeManagerInfo</a>?</code>
            </td>
        </tr>
</table>

### GetPartitionLimit {#VolumeManager.GetPartitionLimit}

<p>Retrieves the allocation limit for the partition. A return value of 0 indicates that there
is no limit and the partition can be extended as long as there is available space on the
device.</p>
<p>The partition may be larger than this limit if a smaller limit was applied after the
partition had already grown to the current size.</p>
<p>Currently the partition limit is not persisted across reboots but this may change in the
future.</p>



#### Request {#VolumeManager.GetPartitionLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
</table>


#### Response {#VolumeManager.GetPartitionLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

### SetPartitionLimit {#VolumeManager.SetPartitionLimit}

<p>Sets the allocation limit for the partition. Partitions can not be extended beyond their
allocation limit. The partition limit will never shrink partitions so if this value is
less than the current partition size, it will keep the current size but prevent further
growth.</p>
<p>The allocation limits are on the VolumeManager API rather than on the partition because
they represent a higher capability level. These limits are designed to put guards on
users of the block device (and hence the Volume API).</p>
<p>Currently the partition limit is not persisted across reboots but this may change in the
future.</p>



#### Request {#VolumeManager.SetPartitionLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#VolumeManager.SetPartitionLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### SetPartitionName {#VolumeManager.SetPartitionName}

<p>Renames the specified partition. Any existing devices that include the name of the partition
in their topological path might <em>not</em> reflect the name change until the next time that the
device is instantiated.</p>



#### Request {#VolumeManager.SetPartitionName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
</table>


#### Response {#VolumeManager.SetPartitionName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#VolumeManager_SetPartitionName_Result'>VolumeManager_SetPartitionName_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### BlockInfo  {#BlockInfo data-text="BlockInfo"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=214)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BlockInfo.block_count">
            <td><code>block_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of blocks in this block device.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BlockInfo.block_size">
            <td><code>block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size of a single block.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BlockInfo.max_transfer_size">
            <td><code>max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum size, in bytes, of a transfer.
Set to MAX_TRANSFER_UNBOUNDED if no such maximum exists.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BlockInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#DeviceFlag'>DeviceFlag</a></code>
            </td>
            <td><p>Identifiers about the device.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### BlockOffsetMapping  {#BlockOffsetMapping data-text="BlockOffsetMapping"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=232)*
<p>Describes a re-mapping of a block range. The logical offset is implied by its position in the
list passed to <a class='link' href='#OpenSessionWithOptions'>OpenSessionWithOptions</a>, which is a logically contiguous list of mappings.
Note that all fields are in <em>blocks</em>, not bytes.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BlockOffsetMapping.target_block_offset">
            <td><code>target_block_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BlockOffsetMapping.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Block_ConnectMapper_Response  {#Block_ConnectMapper_Response data-text="Block_ConnectMapper_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=469)*

&lt;EMPTY&gt;

### Block_GetInfo_Response  {#Block_GetInfo_Response data-text="Block_GetInfo_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=423)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Block_GetInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BlockInfo'>BlockInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Guid  {#Guid data-text="Guid"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=242)*
<p>A Globally Unique IDentifier, which may be utilized to identify
a partition.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Guid.value">
            <td><code>value</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MapperSession_CreateVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MapperSession_CreateVmo_Response data-text="MapperSession_CreateVmo_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=602)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MapperSession_CreateVmo_Response.key">
            <td><code>key</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MapperSession_CreateVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MapperSession_RecordProfile_Response  {#MapperSession_RecordProfile_Response data-text="MapperSession_RecordProfile_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=649)*

&lt;EMPTY&gt;

### MapperSession_RegisterVmo_Response  {#MapperSession_RegisterVmo_Response data-text="MapperSession_RegisterVmo_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=628)*

&lt;EMPTY&gt;

### Mapper_OpenSession_Response  {#Mapper_OpenSession_Response data-text="Mapper_OpenSession_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=568)*

&lt;EMPTY&gt;

### Recording_Stop_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Recording_Stop_Response data-text="Recording_Stop_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=656)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Recording_Stop_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Session_AttachVmo_Response  {#Session_AttachVmo_Response data-text="Session_AttachVmo_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=160)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Session_AttachVmo_Response.vmoid">
            <td><code>vmoid</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Session_GetFifo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Session_GetFifo_Response data-text="Session_GetFifo_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=150)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Session_GetFifo_Response.fifo">
            <td><code>fifo</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Session_RegisterKey_Response  {#Session_RegisterKey_Response data-text="Session_RegisterKey_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=179)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Session_RegisterKey_Response.slot">
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VmoId  {#VmoId data-text="VmoId"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=163)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VmoId.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VolumeInfo  {#VolumeInfo data-text="VolumeInfo"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=287)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VolumeInfo.partition_slice_count">
            <td><code>partition_slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of slices allocated to the volume.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VolumeInfo.slice_limit">
            <td><code>slice_limit</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Limit on the maximum slices assigned to this partition, if there is one. If the size of the
partition is not limited, this value will be 0. Partitions can grow into free slices
available in the volume manager as long as their slices are less than or equal to this
value.</p>
<p>The partition may be larger than this limit if a smaller limit was applied after the
partition had already grown to the current size.</p>
<p>See <code>VolumeManager.GetPartitionLimit()</code></p>
</td>
            <td>No default</td>
        </tr>
</table>

### VolumeManagerInfo  {#VolumeManagerInfo data-text="VolumeManagerInfo"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=265)*
<p>VolumeManagerInfo describes the properties of the volume manager and not each individual volume.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VolumeManagerInfo.slice_size">
            <td><code>slice_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of a single slice, in bytes.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VolumeManagerInfo.slice_count">
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of slices the volume manager is able use right now. This counts the
allocated_slice_count plus the number of available slices.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VolumeManagerInfo.assigned_slice_count">
            <td><code>assigned_slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of slices currently assigned to partitions.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VolumeManagerInfo.maximum_slice_count">
            <td><code>maximum_slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The maximum capacity which the Volume Manager could grow to utilize if the partition
containing the Volume Manager itself expands (i.e., the Volume Manager is initialized on a
GPT partition that has extended beyond the originally allocated capacity). This value is
the number of entries reserved in the volume manager header and is not related to the size
of the physical device (which may be larger or smaller).</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VolumeManagerInfo.max_virtual_slice">
            <td><code>max_virtual_slice</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Largest value that can be used for a virtual slice number.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### VolumeManager_SetPartitionName_Response  {#VolumeManager_SetPartitionName_Response data-text="VolumeManager_SetPartitionName_Response"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=399)*

&lt;EMPTY&gt;

### VsliceRange  {#VsliceRange data-text="VsliceRange"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=410)*
<p>VsliceRange describes a range of virtual slices: start, length, and allocated status.</p>
<p>These ranges are returned in an ordered container, which implicitly describes the
starting offset, starting from the "index zero" slice.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VsliceRange.allocated">
            <td><code>allocated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the virtual slices are allocated, false otherwise.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="VsliceRange.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of contiguous virtual slices.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BlockOpcode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BlockOpcode data-text="BlockOpcode"}
Type: <code>uint8</code>

*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=85)*
<p>The opcode used in FIFO requests.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BlockOpcode.READ">
<td><h3 id="BlockOpcode.READ" class="add-link hide-from-toc">READ</h3></td>
            <td><code>1</code></td>
            <td><p>Performs a regular data read or write from the device. The operation may
be cached internally.</p>
</td>
        </tr>
        <tr id="BlockOpcode.WRITE">
<td><h3 id="BlockOpcode.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="BlockOpcode.FLUSH">
<td><h3 id="BlockOpcode.FLUSH" class="add-link hide-from-toc">FLUSH</h3></td>
            <td><code>3</code></td>
            <td><p>Write any controller or device cached data to nonvolatile storage.</p>
</td>
        </tr>
        <tr id="BlockOpcode.TRIM">
<td><h3 id="BlockOpcode.TRIM" class="add-link hide-from-toc">TRIM</h3></td>
            <td><code>4</code></td>
            <td><p>Instructs the device to invalidate a number of blocks, making them  usable
for storing something else. This is basically a "delete" optimization,
where the device is in charge of discarding the old content without
clients having to write a given pattern. The operation may be cached
internally.</p>
</td>
        </tr>
        <tr id="BlockOpcode.CLOSE_VMO">
<td><h3 id="BlockOpcode.CLOSE_VMO" class="add-link hide-from-toc">CLOSE_VMO</h3></td>
            <td><code>5</code></td>
            <td><p>Detaches the VMO from the block device.</p>
</td>
        </tr>
</table>


## **TABLES**

### ChildSessionOptions [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ChildSessionOptions data-text="ChildSessionOptions"}


*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=579)*
<p>Options for <code>MapperSession.OpenChildSession</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChildSessionOptions.parent_key">
<td><h3 id="ChildSessionOptions.parent_key" class="add-link hide-from-toc">1</h3></td>
            <td><code>parent_key</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Key in the parent session identifying a single parent mapping to route all reads through.</p>
<p>If omitted, the parent session must be verifier-backed, <code>port</code> must be provided,
<code>delivery_queue</code> must be omitted (sharing the parent's delivery queue), and each
<code>ChildMappings</code> command in <code>mapping_vmo</code> specifies its own <code>parent_key</code>.</p>
</td>
        </tr>
        <tr id="ChildSessionOptions.port">
<td><h3 id="ChildSessionOptions.port" class="add-link hide-from-toc">2</h3></td>
            <td><code>port</code></td>
            <td>
                <code>handle&lt;port&gt;</code>
            </td>
            <td><p>Page requests will be delivered on the port.</p>
</td>
        </tr>
        <tr id="ChildSessionOptions.delivery_queue">
<td><h3 id="ChildSessionOptions.delivery_queue" class="add-link hide-from-toc">3</h3></td>
            <td><code>delivery_queue</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Completed requests are delivered on this queue when opening a verifier-backed child session
with <code>parent_key</code> set. Must be omitted when <code>parent_key</code> is omitted.</p>
</td>
        </tr>
</table>

### PartitionInfo  {#PartitionInfo data-text="PartitionInfo"}


*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=247)*
<p>Metadata describing a partition.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PartitionInfo.name">
<td><h3 id="PartitionInfo.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td></td>
        </tr>
        <tr id="PartitionInfo.type_guid">
<td><h3 id="PartitionInfo.type_guid" class="add-link hide-from-toc">2</h3></td>
            <td><code>type_guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PartitionInfo.instance_guid">
<td><h3 id="PartitionInfo.instance_guid" class="add-link hide-from-toc">3</h3></td>
            <td><code>instance_guid</code></td>
            <td>
                <code><a class='link' href='#Guid'>Guid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PartitionInfo.start_block_offset">
<td><h3 id="PartitionInfo.start_block_offset" class="add-link hide-from-toc">4</h3></td>
            <td><code>start_block_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>start_block_offset will be absent if the partition is a composite of multiple physical
partitions.  See fuchsia.storage.partitions.OverlayPartition.</p>
</td>
        </tr>
        <tr id="PartitionInfo.num_blocks">
<td><h3 id="PartitionInfo.num_blocks" class="add-link hide-from-toc">5</h3></td>
            <td><code>num_blocks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>num_blocks will be absent if the partition is a volume, which is dynamically sized and can
grow via fuchsia.storage.block.Block/Extend.  To get the current size, use
fuchsia.storage.block.Block/GetVolumeInfo.</p>
</td>
        </tr>
        <tr id="PartitionInfo.flags">
<td><h3 id="PartitionInfo.flags" class="add-link hide-from-toc">6</h3></td>
            <td><code>flags</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The partition table entry flags (for example, in a GPT partition, the GPT partition table
entry flags).  Note that this is distinct from the device flags returned in BlockInfo.  This
field will be absent for composite partitions.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Block_ConnectMapper_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Block_ConnectMapper_Result data-text="Block_ConnectMapper_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=469)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Block_ConnectMapper_Result.response">
<td><h3 id="Block_ConnectMapper_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Block_ConnectMapper_Response'>Block_ConnectMapper_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Block_ConnectMapper_Result.err">
<td><h3 id="Block_ConnectMapper_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Block_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Block_GetInfo_Result data-text="Block_GetInfo_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=423)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Block_GetInfo_Result.response">
<td><h3 id="Block_GetInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Block_GetInfo_Response'>Block_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Block_GetInfo_Result.err">
<td><h3 id="Block_GetInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Block_GetMetadata_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Block_GetMetadata_Result data-text="Block_GetMetadata_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=497)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Block_GetMetadata_Result.response">
<td><h3 id="Block_GetMetadata_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PartitionInfo'>PartitionInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Block_GetMetadata_Result.err">
<td><h3 id="Block_GetMetadata_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### MapperSession_CreateVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MapperSession_CreateVmo_Result data-text="MapperSession_CreateVmo_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=602)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="MapperSession_CreateVmo_Result.response">
<td><h3 id="MapperSession_CreateVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MapperSession_CreateVmo_Response'>MapperSession_CreateVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MapperSession_CreateVmo_Result.err">
<td><h3 id="MapperSession_CreateVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MapperSession_CreateVmo_Result.framework_err">
<td><h3 id="MapperSession_CreateVmo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### MapperSession_RecordProfile_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#MapperSession_RecordProfile_Result data-text="MapperSession_RecordProfile_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=649)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="MapperSession_RecordProfile_Result.response">
<td><h3 id="MapperSession_RecordProfile_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MapperSession_RecordProfile_Response'>MapperSession_RecordProfile_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MapperSession_RecordProfile_Result.err">
<td><h3 id="MapperSession_RecordProfile_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MapperSession_RecordProfile_Result.framework_err">
<td><h3 id="MapperSession_RecordProfile_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### MapperSession_RegisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#MapperSession_RegisterVmo_Result data-text="MapperSession_RegisterVmo_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=628)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="MapperSession_RegisterVmo_Result.response">
<td><h3 id="MapperSession_RegisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MapperSession_RegisterVmo_Response'>MapperSession_RegisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MapperSession_RegisterVmo_Result.err">
<td><h3 id="MapperSession_RegisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MapperSession_RegisterVmo_Result.framework_err">
<td><h3 id="MapperSession_RegisterVmo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Mapper_OpenSession_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Mapper_OpenSession_Result data-text="Mapper_OpenSession_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=568)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Mapper_OpenSession_Result.response">
<td><h3 id="Mapper_OpenSession_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Mapper_OpenSession_Response'>Mapper_OpenSession_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Mapper_OpenSession_Result.err">
<td><h3 id="Mapper_OpenSession_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Mapper_OpenSession_Result.framework_err">
<td><h3 id="Mapper_OpenSession_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Recording_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Recording_Stop_Result data-text="Recording_Stop_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=656)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Recording_Stop_Result.response">
<td><h3 id="Recording_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Recording_Stop_Response'>Recording_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recording_Stop_Result.err">
<td><h3 id="Recording_Stop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recording_Stop_Result.framework_err">
<td><h3 id="Recording_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Session_AttachVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Session_AttachVmo_Result data-text="Session_AttachVmo_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=160)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_AttachVmo_Result.response">
<td><h3 id="Session_AttachVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Session_AttachVmo_Response'>Session_AttachVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_AttachVmo_Result.err">
<td><h3 id="Session_AttachVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Session_GetFifo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Session_GetFifo_Result data-text="Session_GetFifo_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=150)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_GetFifo_Result.response">
<td><h3 id="Session_GetFifo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Session_GetFifo_Response'>Session_GetFifo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_GetFifo_Result.err">
<td><h3 id="Session_GetFifo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Session_RegisterKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Session_RegisterKey_Result data-text="Session_RegisterKey_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=179)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_RegisterKey_Result.response">
<td><h3 id="Session_RegisterKey_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Session_RegisterKey_Response'>Session_RegisterKey_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_RegisterKey_Result.err">
<td><h3 id="Session_RegisterKey_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### VolumeManager_SetPartitionName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#VolumeManager_SetPartitionName_Result data-text="VolumeManager_SetPartitionName_Result"}
*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=399)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="VolumeManager_SetPartitionName_Result.response">
<td><h3 id="VolumeManager_SetPartitionName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VolumeManager_SetPartitionName_Response'>VolumeManager_SetPartitionName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="VolumeManager_SetPartitionName_Result.err">
<td><h3 id="VolumeManager_SetPartitionName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### BlockIoFlag [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BlockIoFlag data-text="BlockIoFlag"}
Type: <code>uint32</code>

*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=106)*
<p>Flags which may be attached to FIFO requests.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BlockIoFlag.GROUP_ITEM">
<td><h3 id="BlockIoFlag.GROUP_ITEM" class="add-link hide-from-toc">GROUP_ITEM</h3></td>
            <td>1</td>
            <td><p>Associate the following request with <code>group</code>.</p>
</td>
        </tr>
        <tr id="BlockIoFlag.GROUP_LAST">
<td><h3 id="BlockIoFlag.GROUP_LAST" class="add-link hide-from-toc">GROUP_LAST</h3></td>
            <td>2</td>
            <td><p>Only respond after this request (and all previous within group) have
completed. Only valid with <code>GROUP_ITEM</code>.</p>
</td>
        </tr>
        <tr id="BlockIoFlag.FORCE_ACCESS">
<td><h3 id="BlockIoFlag.FORCE_ACCESS" class="add-link hide-from-toc">FORCE_ACCESS</h3></td>
            <td>4</td>
            <td><p>Mark this operation as "Force Unit Access" (FUA), indicating that
it should not complete until the data is written to the non-volatile
medium (write), and that reads should bypass any on-device caches.</p>
</td>
        </tr>
        <tr id="BlockIoFlag.PRE_BARRIER">
<td><h3 id="BlockIoFlag.PRE_BARRIER" class="add-link hide-from-toc">PRE_BARRIER</h3></td>
            <td>8</td>
            <td><p>Attaches a pre-barrier to a request.  This will ensure that no request which was
executed before this request will be re-ordered to execute after this request.</p>
<p>NOTE: Barriers do NOT guarantee ordering of in-flight requests.  Any request which the
client has not yet received a response for is considered in-flight, and no guarantees
are made about relative ordering with this request.  This has important implications for
grouped requests:  A request in the middle of a group with PRE_BARRIER set will NOT have
ordering guarantees relative to the other requests in the same group.</p>
</td>
        </tr>
        <tr id="BlockIoFlag.DECOMPRESS_WITH_ZSTD">
<td><h3 id="BlockIoFlag.DECOMPRESS_WITH_ZSTD" class="add-link hide-from-toc">DECOMPRESS_WITH_ZSTD</h3></td>
            <td>16</td>
            <td><p>If set, the request is to be decompressed.</p>
</td>
        </tr>
        <tr id="BlockIoFlag.INLINE_ENCRYPTION_ENABLED">
<td><h3 id="BlockIoFlag.INLINE_ENCRYPTION_ENABLED" class="add-link hide-from-toc">INLINE_ENCRYPTION_ENABLED</h3></td>
            <td>32</td>
            <td><p>Use the <code>slot</code> and <code>dun</code> inline encryption (write) or decryption (read) parameters.
Can only be used if the underlying hardware supports inline encryption.</p>
</td>
        </tr>
</table>

### CreateVmoOptions [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CreateVmoOptions data-text="CreateVmoOptions"}
Type: <code>uint32</code>

*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=572)*
<p>Options for <code>MapperSession.CreateVmo</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CreateVmoOptions.SUPPLY_ZEROES_ON_ERROR">
<td><h3 id="CreateVmoOptions.SUPPLY_ZEROES_ON_ERROR" class="add-link hide-from-toc">SUPPLY_ZEROES_ON_ERROR</h3></td>
            <td>1</td>
            <td><p>If set, I/O errors during page faults supply zero-filled pages and assert
<code>ZX_USER_SIGNAL_0</code> on the VMO instead of failing the page request with <code>ZX_ERR_IO</code>.</p>
</td>
        </tr>
</table>

### DeviceFlag [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceFlag data-text="DeviceFlag"}
Type: <code>uint32</code>

*Defined in [fuchsia.storage.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=184)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceFlag.READONLY">
<td><h3 id="DeviceFlag.READONLY" class="add-link hide-from-toc">READONLY</h3></td>
            <td>1</td>
            <td><p>All writes to the block device will fail.</p>
</td>
        </tr>
        <tr id="DeviceFlag.REMOVABLE">
<td><h3 id="DeviceFlag.REMOVABLE" class="add-link hide-from-toc">REMOVABLE</h3></td>
            <td>2</td>
            <td><p>The block device may be removed from the device during operation.</p>
</td>
        </tr>
        <tr id="DeviceFlag.TRIM_SUPPORT">
<td><h3 id="DeviceFlag.TRIM_SUPPORT" class="add-link hide-from-toc">TRIM_SUPPORT</h3></td>
            <td>8</td>
            <td><p>The device provides trim support.</p>
</td>
        </tr>
        <tr id="DeviceFlag.FUA_SUPPORT">
<td><h3 id="DeviceFlag.FUA_SUPPORT" class="add-link hide-from-toc">FUA_SUPPORT</h3></td>
            <td>16</td>
            <td><p>The device provides Force Unit Access (FUA) support.</p>
<p>If this bit is unset, and a request is sent with the FORCE_ACCESS option set, the device
will simulate a FUA by executing a device flush after the request completes (but before
responding to the client).  Clients are strongly encouraged to probe for FUA support and
avoid usage of FORCE_ACCESS without device support, since this is expensive.</p>
</td>
        </tr>
        <tr id="DeviceFlag.ZSTD_DECOMPRESSION_SUPPORT">
<td><h3 id="DeviceFlag.ZSTD_DECOMPRESSION_SUPPORT" class="add-link hide-from-toc">ZSTD_DECOMPRESSION_SUPPORT</h3></td>
            <td>32</td>
            <td><p>The device provides zstd decompression support.</p>
</td>
        </tr>
        <tr id="DeviceFlag.BARRIER_SUPPORT">
<td><h3 id="DeviceFlag.BARRIER_SUPPORT" class="add-link hide-from-toc">BARRIER_SUPPORT</h3></td>
            <td>64</td>
            <td><p>The device provides Barrier support.</p>
<p>If this bit is unset, and a request is sent with the PRE_BARRIER option set, the device
will simulate a barrier by executing a device flush before the request is submitted.
Clients are strongly encouraged to probe for barrier support and avoid usage of
PRE_BARRIER without device support, since this is expensive.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="ALLOCATE_PARTITION_FLAG_INACTIVE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=305">ALLOCATE_PARTITION_FLAG_INACTIVE</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates that the partition should be created as inactive, implying that it
will be destroyed on reboot (unless activated by a call to "Activate").</p>
</td>
        </tr>
        <tr id="GUID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=237">GUID_LENGTH</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DECOMPRESSED_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=20">MAX_DECOMPRESSED_BYTES</a></td>
                <td>
                    <code>134217728</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum amount of data that can be decompressed in a single group of decompression
operations.</p>
</td>
        </tr>
        <tr id="MAX_MAPPINGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=24">MAX_MAPPINGS</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of block offset mappings that can be provided when opening a session.
This limit is arbitrary and can be increased if needed.</p>
</td>
        </tr>
        <tr id="MAX_SLICE_REQUESTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=404">MAX_SLICE_REQUESTS</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>An arbitrary cap on the number of slices which may be requested when querying
for allocation information from a volume.</p>
</td>
        </tr>
        <tr id="MAX_TRANSFER_UNBOUNDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=12">MAX_TRANSFER_UNBOUNDED</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum value for a transfer size, identifying that there
effectively exists no maximum for a single operation.</p>
</td>
        </tr>
        <tr id="MAX_TXN_GROUP_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=82">MAX_TXN_GROUP_COUNT</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Multiple block I/O operations may be sent at once before a response is
actually sent back. Block I/O ops may be sent concurrently to different
vmoids, and they also may be sent to different groups at any point in time.</p>
<p><code>MAX_TXN_GROUP_COUNT</code> "groups" are pre-allocated lanes separated on the
block server.  Using a group allows multiple message to be buffered at once
on a single communication channel before receiving a response.</p>
<p>Usage of groups is identified by the <code>GROUP_ITEM</code> flag, and is optional.</p>
<p>These groups may be referred to with a "groupid", in the range [0,
<code>MAX_TXN_GROUP_COUNT</code>).</p>
<p>The protocol to communicate with a single group is as follows:</p>
<ol>
<li>SEND [N - 1] messages with an allocated groupid for any value of 1 &lt;= N.
The <code>GROUP_ITEM</code> flag is set for these messages.</li>
<li>SEND a final Nth message with the same groupid. The <code>GROUP_ITEM | GROUP_LAST</code> flags are set for this message.</li>
<li>RECEIVE a single response from the Block I/O server after all N requests
have completed. This response is sent once all operations either complete
or a single operation fails. At this point, step (1) may begin again for
the same groupid.</li>
</ol>
<p>For <code>READ</code> and <code>WRITE</code>, N may be greater than 1. Otherwise,
N == 1 (skipping step (1) in the protocol above).</p>
<p>Notes:</p>
<ul>
<li>groupids may operate on any number of vmoids at once.</li>
<li>If additional requests are sent on the same groupid before step (3) has
completed, then the additional request will not be processed. If
<code>GROUP_LAST</code> is set, an error will be returned. Otherwise, the
request will be silently dropped.</li>
<li>Messages within a group are not guaranteed to be processed in any order
relative to each other.</li>
<li>All requests receive responses, except for ones with <code>GROUP_ITEM</code>
that do not have <code>GROUP_LAST</code> set.</li>
</ul>
<p>For example, the following is a valid sequence of transactions:</p>
<p>-&gt; (groupid = 1, vmoid = 1, OP = Write | GroupItem,             reqid = 1)
-&gt; (groupid = 1, vmoid = 2, OP = Write | GroupItem,             reqid = 2)
-&gt; (groupid = 2, vmoid = 3, OP = Write | GroupItem | GroupLast, reqid = 0)
&lt;- Response sent to groupid = 2, reqid = 0
-&gt; (groupid = 1, vmoid = 1, OP = Read | GroupItem | GroupLast,  reqid = 3)
&lt;- Response sent to groupid = 1, reqid = 3
-&gt; (groupid = 3, vmoid = 1, OP = Write | GroupItem,             reqid = 4)
-&gt; (groupid = don't care, vmoid = 1, OP = Read, reqid = 5)
&lt;- Response sent to reqid = 5
-&gt; (groupid = 3, vmoid = 1, OP = Read | GroupItem | GroupLast,  reqid = 6)
&lt;- Response sent to groupid = 3, reqid = 6</p>
<p>Each transaction reads or writes up to <code>length</code> blocks from the device,
starting at <code>dev_offset</code> blocks, into the VMO associated with <code>vmoid</code>,
starting at <code>vmo_offset</code> blocks.  If the transaction is out of range, for
example if <code>length</code> is too large or if <code>dev_offset</code> is beyond the end of the
device, <code>ZX_ERR_OUT_OF_RANGE</code> is returned.</p>
</td>
        </tr>
        <tr id="NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=238">NAME_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="VMOID_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.block/block.fidl;l=16">VMOID_INVALID</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Value reserved for "invalid" VmoId. Will never be allocated by the server,
and may be utilized as a local value for an unallocated ID.</p>
</td>
        </tr>
</table>
