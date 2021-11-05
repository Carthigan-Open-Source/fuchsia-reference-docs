<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.block



## **PROTOCOLS**

## Block {#Block}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=270)*



### Query {#Block.Query}

<p>Obtains the parameters of the block device (<code>block_info_t</code>) and the
required size of <code>block_txn_t</code>. The <code>block_txn_t</code>s submitted via
<code>Queue()</code> must have <code>block_op_size_out - sizeof(block_op_t)</code> bytes
available at the end of the structure for the use of the driver.</p>


#### Request {#Block.Query_Request}
&lt;EMPTY&gt;


#### Response {#Block.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BlockInfo'>BlockInfo</a></code>
            </td>
        </tr><tr>
            <td><code>block_op_size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Queue {#Block.Queue}

<p>Submits an I/O request for processing. Ownership of <code>op</code> is transferred
to callee until <code>completion_cb</code> is invoked. Success or failure will be
reported via the <code>completion_cb</code>. This callback may be called before the
<code>Queue()</code> method returns.</p>


#### Request {#Block.Queue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#BlockOp'>BlockOp</a></code>
            </td>
        </tr></table>


#### Response {#Block.Queue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#BlockOp'>BlockOp</a></code>
            </td>
        </tr></table>

## Block {#Block}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=82)*

<p>Defines access to a device which is accessible in block-granularity chunks
for reading and writing.</p>


### AttachVmo {#Block.AttachVmo}

<p>Attaches a VMO to the currently running FIFO server.</p>


#### Request {#Block.AttachVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#Block.AttachVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmoid</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a>?</code>
            </td>
        </tr></table>

### CloseFifo {#Block.CloseFifo}

<p>Shuts down the fifo server, waiting for it to be ready to be started again.</p>
<p>When this method returns, a client may safely invoke GetFifo to acquire
a new connection to the block server, without being told that a server
is already serving requests on a different fifo.</p>
<p>If, instead of invoking &quot;CloseFifo&quot;, a client merely closes their fifo,
the server automatically cleans up all resources anyway. In this case,
however, the client will have no guarantee that the next invocation of
&quot;GetFifo&quot; will return a connection successfully.</p>


#### Request {#Block.CloseFifo_Request}
&lt;EMPTY&gt;


#### Response {#Block.CloseFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetFifo {#Block.GetFifo}

<p>Sets up a FIFO-based server on the block device; acquire the handle to it.</p>


#### Request {#Block.GetFifo_Request}
&lt;EMPTY&gt;


#### Response {#Block.GetFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>fifo</code></td>
            <td>
                <code>handle&lt;fifo&gt;?</code>
            </td>
        </tr></table>

### GetInfo {#Block.GetInfo}

<p>Get information about the underlying block device.</p>


#### Request {#Block.GetInfo_Request}
&lt;EMPTY&gt;


#### Response {#Block.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BlockInfo'>BlockInfo</a>?</code>
            </td>
        </tr></table>

### GetStats {#Block.GetStats}

<p>Returns stats about the block device on the provided buffer and optionally
clears the counters.</p>


#### Request {#Block.GetStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clear</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Block.GetStats_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='#BlockStats'>BlockStats</a>?</code>
            </td>
        </tr></table>

### RebindDevice {#Block.RebindDevice}

<p>Rebinds the block device (if supported).</p>
<p>WARNING: This is only added for parity with block device ioctls;
this is going to move into the device FIDL API.</p>


#### Request {#Block.RebindDevice_Request}
&lt;EMPTY&gt;


#### Response {#Block.RebindDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## BlockImpl {#BlockImpl}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=243)*



### Query {#BlockImpl.Query}

<p>Obtains the parameters of the block device (<code>block_info_t</code>) and the
required size of <code>block_txn_t</code>. The <code>block_txn_t</code>s submitted via
<code>Queue()</code> must have <code>block_op_size_out - sizeof(block_op_t)</code> bytes
available at the end of the structure for the use of the driver.</p>


#### Request {#BlockImpl.Query_Request}
&lt;EMPTY&gt;


#### Response {#BlockImpl.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BlockInfo'>BlockInfo</a></code>
            </td>
        </tr><tr>
            <td><code>block_op_size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Queue {#BlockImpl.Queue}

<p>Submits an I/O request for processing. Ownership of <code>op</code> is transferred
to callee until <code>completion_cb</code> is invoked. Success or failure will be
reported via the <code>completion_cb</code>. This callback may be called before the
<code>Queue()</code> method returns.</p>


#### Request {#BlockImpl.Queue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#BlockOp'>BlockOp</a></code>
            </td>
        </tr></table>


#### Response {#BlockImpl.Queue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#BlockOp'>BlockOp</a></code>
            </td>
        </tr></table>

## Ftl {#Ftl}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=17)*



### Format {#Ftl.Format}

<p>Discards previous contents and reinitializes the device.</p>


#### Request {#Ftl.Format_Request}
&lt;EMPTY&gt;


#### Response {#Ftl.Format_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetVmo {#Ftl.GetVmo}

<p>Requests the inspect vmo from the entity.</p>
<ul>
<li>|vmo| has |ZX_RIGHTS_DUPLICATE|, |ZX_RIGHTS_TRANSFER|, |ZX_RIGHTS_READ|</li>
</ul>


#### Request {#Ftl.GetVmo_Request}
&lt;EMPTY&gt;


#### Response {#Ftl.GetVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#InspectVmoProvider_GetVmo_Result'>InspectVmoProvider_GetVmo_Result</a></code>
            </td>
        </tr></table>

## InspectVmoProvider {#InspectVmoProvider}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=9)*

<p>It is treated as a separate protocol for extension if necessary.</p>


### GetVmo {#InspectVmoProvider.GetVmo}

<p>Requests the inspect vmo from the entity.</p>
<ul>
<li>|vmo| has |ZX_RIGHTS_DUPLICATE|, |ZX_RIGHTS_TRANSFER|, |ZX_RIGHTS_READ|</li>
</ul>


#### Request {#InspectVmoProvider.GetVmo_Request}
&lt;EMPTY&gt;


#### Response {#InspectVmoProvider.GetVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#InspectVmoProvider_GetVmo_Result'>InspectVmoProvider_GetVmo_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BlockFifoRequest  {#BlockFifoRequest data-text="BlockFifoRequest"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=121)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockFifoRequest.opcode">
            <td><code>opcode</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.reqid">
            <td><code>reqid</code></td>
            <td>
                <code><a class='link' href='#Reqid'>Reqid</a></code>
            </td>
            <td><p>Transmitted in the <code>block_fifo_response_t</code>.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.group">
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#Groupid'>Groupid</a></code>
            </td>
            <td><p>Only used if <code>opcode &amp; BLOCK_GROUP_ITEM</code>.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.vmoid">
            <td><code>vmoid</code></td>
            <td>
                <code><a class='link' href='#Vmoid'>Vmoid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.length">
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.vmo_offset">
            <td><code>vmo_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.dev_offset">
            <td><code>dev_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoRequest.trace_flow_id">
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BlockFifoResponse  {#BlockFifoResponse data-text="BlockFifoResponse"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=134)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockFifoResponse.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.reqid">
            <td><code>reqid</code></td>
            <td>
                <code><a class='link' href='#Reqid'>Reqid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.group">
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#Groupid'>Groupid</a></code>
            </td>
            <td><p>Only valid if transmitted in request.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.reserved0">
            <td><code>reserved0</code></td>
            <td>
                <code><a class='link' href='#Vmoid'>Vmoid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of messages in the transaction completed by the block server.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.reserved1">
            <td><code>reserved1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.reserved2">
            <td><code>reserved2</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockFifoResponse.reserved3">
            <td><code>reserved3</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BlockInfo  {#BlockInfo data-text="BlockInfo"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=22)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockInfo.block_count">
            <td><code>block_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of blocks in this block device.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.block_size">
            <td><code>block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size of a single block.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.max_transfer_size">
            <td><code>max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Max size in bytes per transfer. May be <code>BLOCK_MAX_TRANSFER_UNBOUNDED</code> if
there is no restriction.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BlockInfo  {#BlockInfo data-text="BlockInfo"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=26)*

<p>Describes metatadata about a block device.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockInfo.block_count">
            <td><code>block_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of blocks in this block device.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.block_size">
            <td><code>block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size of a single block.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.max_transfer_size">
            <td><code>max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum size, in bytes, of a transfer.
Set to MAX_TRANSFER_UNBOUNDED if no such maximum exists.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Identifiers about the device; refer to the &quot;FLAG_*&quot; documentation above.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockInfo.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BlockReadWrite [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BlockReadWrite data-text="BlockReadWrite"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=152)*

<p><code>BLOCK_OP_READ</code>, <code>BLOCK_OP_WRITE</code></p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockReadWrite.command">
            <td><code>command</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Command and flags.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockReadWrite.extra">
            <td><code>extra</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Available for temporary use.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockReadWrite.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>VMO of data to read or write.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockReadWrite.length">
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Transfer length in blocks (0 is invalid).</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockReadWrite.offset_dev">
            <td><code>offset_dev</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Device offset in blocks.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockReadWrite.offset_vmo">
            <td><code>offset_vmo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>VMO offset in blocks.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BlockStats  {#BlockStats data-text="BlockStats"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=37)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockStats.total_ops">
            <td><code>total_ops</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of block ops processed.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.total_blocks">
            <td><code>total_blocks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of blocks processed.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.total_reads">
            <td><code>total_reads</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockStats.total_blocks_read">
            <td><code>total_blocks_read</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockStats.total_writes">
            <td><code>total_writes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockStats.total_blocks_written">
            <td><code>total_blocks_written</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BlockStats  {#BlockStats data-text="BlockStats"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=47)*

<p>Describes statistics about the operations on the block device since boot.
storage_metrics.CallStat.bytes_transferred is number of bytes requested
to be transferred.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockStats.read">
            <td><code>read</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#CallStat'>CallStat</a></code>
            </td>
            <td><p>The stats about read from the device.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.write">
            <td><code>write</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#CallStat'>CallStat</a></code>
            </td>
            <td><p>The stats about write to the device.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.trim">
            <td><code>trim</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#CallStat'>CallStat</a></code>
            </td>
            <td><p>The stats about trim commands.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.flush">
            <td><code>flush</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#CallStat'>CallStat</a></code>
            </td>
            <td><p>The stats about flush commands.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.barrier_before">
            <td><code>barrier_before</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#CallStat'>CallStat</a></code>
            </td>
            <td><p>The stats about barrier before commands.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockStats.barrier_after">
            <td><code>barrier_after</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#CallStat'>CallStat</a></code>
            </td>
            <td><p>The stats about barrier after commands.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BlockTrim  {#BlockTrim data-text="BlockTrim"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=173)*

<p><code>BLOCK_OP_TRIM</code></p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockTrim.command">
            <td><code>command</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Command and flags.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockTrim.length">
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Transfer length in blocks (0 is invalid).</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockTrim.offset_dev">
            <td><code>offset_dev</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Device offset in blocks.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InspectVmoProvider_GetVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectVmoProvider_GetVmo_Response data-text="InspectVmoProvider_GetVmo_Response"}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=12)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InspectVmoProvider_GetVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### VmoId  {#VmoId data-text="VmoId"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=71)*

<p>A client-identifier to a VMO.
This value may be utilized by clients to refer to a VMO which is being held
by a block device server.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VmoId.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### BlockOp [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BlockOp data-text="BlockOp"}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=184)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BlockOp.command">
            <td>1</td>
            <td><code>command</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>All Commands</p>

</td>
        </tr><tr id="BlockOp.rw">
            <td>2</td>
            <td><code>rw</code></td>
            <td>
                <code><a class='link' href='#BlockReadWrite'>BlockReadWrite</a></code>
            </td>
            <td><p>Read and Write ops use rw for parameters.</p>

</td>
        </tr><tr id="BlockOp.trim">
            <td>3</td>
            <td><code>trim</code></td>
            <td>
                <code><a class='link' href='#BlockTrim'>BlockTrim</a></code>
            </td>
            <td>
</td>
        </tr></table>

### InspectVmoProvider_GetVmo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectVmoProvider_GetVmo_Result data-text="InspectVmoProvider_GetVmo_Result"}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=12)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="InspectVmoProvider_GetVmo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InspectVmoProvider_GetVmo_Response'>InspectVmoProvider_GetVmo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="InspectVmoProvider_GetVmo_Result.err">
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
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BLOCK_FLAG_BOOTPART">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=16">BLOCK_FLAG_BOOTPART</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Block device has bootdata partition map provided by device metadata.</p>

</td>
        </tr>
    <tr id="BLOCK_FLAG_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=239">BLOCK_FLAG_MASK</a></td>
            <td>
                    <code>65280</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_FLAG_READONLY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=13">BLOCK_FLAG_READONLY</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_FLAG_REMOVABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=14">BLOCK_FLAG_REMOVABLE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_FLAG_TRIM_SUPPORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=18">BLOCK_FLAG_TRIM_SUPPORT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Flag advertising trim support.</p>

</td>
        </tr>
    <tr id="BLOCK_FL_BARRIER_AFTER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=231">BLOCK_FL_BARRIER_AFTER</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Require that this operation complete before any subsequent operations are
started.</p>
<p>Prevents later operations from being reordered before this one.</p>

</td>
        </tr>
    <tr id="BLOCK_FL_BARRIER_BEFORE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=225">BLOCK_FL_BARRIER_BEFORE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Require that this operation will not begin until all previous operations
have completed.</p>
<p>Prevents earlier operations from being reordered after this one.</p>

</td>
        </tr>
    <tr id="BLOCK_FL_FORCE_ACCESS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=219">BLOCK_FL_FORCE_ACCESS</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Mark this operation as &quot;Force Unit Access&quot; (FUA), indicating that
it should not complete until the data is written to the non-volatile
medium (write), and that reads should bypass any on-device caches.</p>

</td>
        </tr>
    <tr id="BLOCK_GROUP_ITEM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=234">BLOCK_GROUP_ITEM</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Associate the following request with <code>group</code>.</p>

</td>
        </tr>
    <tr id="BLOCK_GROUP_LAST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=238">BLOCK_GROUP_LAST</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Only respond after this request (and all previous within group) have
completed. Only valid with <code>BLOCKIO_GROUP_ITEM</code>.</p>

</td>
        </tr>
    <tr id="BLOCK_GUID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=54">BLOCK_GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_MAX_TRANSFER_UNBOUNDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=20">BLOCK_MAX_TRANSFER_UNBOUNDED</a></td>
            <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_OP_CLOSE_VMO">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=212">BLOCK_OP_CLOSE_VMO</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Detaches the VMO from the block device.</p>

</td>
        </tr>
    <tr id="BLOCK_OP_FLUSH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=202">BLOCK_OP_FLUSH</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Write any controller or device cached data to nonvolatile storage. This
operation always implies <code>BLOCK_FL_BARRIER_BEFORE</code> and
<code>BLOCK_FL_BARRIER_AFTER</code>, meaning that previous operations will complete
before it starts and later operations will not start until it is done.</p>

</td>
        </tr>
    <tr id="BLOCK_OP_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=214">BLOCK_OP_MASK</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_OP_READ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=195">BLOCK_OP_READ</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Performs a regular data read or write from the device. The operation may
be cached internally.</p>

</td>
        </tr>
    <tr id="BLOCK_OP_TRIM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=209">BLOCK_OP_TRIM</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Instructs the device to invalidate a number of blocks, making them  usable
for storing something else. This is basically a &quot;delete&quot; optimization,
where the device is in charge of discarding the old content without
clients having to write a given pattern. The operation may be cached
internally.</p>

</td>
        </tr>
    <tr id="BLOCK_OP_WRITE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=196">BLOCK_OP_WRITE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BLOCK_VMOID_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=52">BLOCK_VMOID_INVALID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="FLAG_BOOTPART">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=15">FLAG_BOOTPART</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The device has a bootdata partition map.</p>

</td>
        </tr>
    <tr id="FLAG_READONLY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=9">FLAG_READONLY</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>All writes to the block device will fail.</p>

</td>
        </tr>
    <tr id="FLAG_REMOVABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=12">FLAG_REMOVABLE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The block device may be removed from the device during operation.</p>

</td>
        </tr>
    <tr id="FLAG_TRIM_SUPPORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=18">FLAG_TRIM_SUPPORT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The device provides trim support.</p>

</td>
        </tr>
    <tr id="MAX_TRANSFER_UNBOUNDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=22">MAX_TRANSFER_UNBOUNDED</a></td>
            <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum value for a transfer size, identifying that there
effectively exists no maximum for a single operation.</p>

</td>
        </tr>
    <tr id="MAX_TXN_GROUP_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=113">MAX_TXN_GROUP_COUNT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Multiple block I/O operations may be sent at once before a response is
actually sent back. Block I/O ops may be sent concurrently to different
vmoids, and they also may be sent to different groups at any point in time.</p>
<p><code>MAX_TXN_GROUP_COUNT</code> &quot;groups&quot; are pre-allocated lanes separated on the
block server.  Using a group allows multiple message to be buffered at once
on a single communication channel before receiving a response.</p>
<p>Usage of groups is identified by <code>BLOCKIO_GROUP_ITEM</code>, and is optional.</p>
<p>These groups may be referred to with a &quot;groupid&quot;, in the range [0,
<code>MAX_TXN_GROUP_COUNT</code>).</p>
<p>The protocol to communicate with a single group is as follows:</p>
<ol>
<li>SEND [N - 1] messages with an allocated groupid for any value of 1 &lt;= N.
The <code>BLOCKIO_GROUP_ITEM</code> flag is set for these messages.</li>
<li>SEND a final Nth message with the same groupid. The <code>BLOCKIO_GROUP_ITEM | BLOCKIO_GROUP_LAST</code> flags are set for this message.</li>
<li>RECEIVE a single response from the Block I/O server after all N requests
have completed. This response is sent once all operations either complete
or a single operation fails. At this point, step (1) may begin again for
the same groupid.</li>
</ol>
<p>For <code>BLOCKIO_READ</code> and <code>BLOCKIO_WRITE</code>, N may be greater than 1. Otherwise,
N == 1 (skipping step (1) in the protocol above).</p>
<p>Notes:</p>
<ul>
<li>groupids may operate on any number of vmoids at once.</li>
<li>If additional requests are sent on the same groupid before step (3) has
completed, then the additional request will not be processed. If
<code>BLOCKIO_GROUP_LAST</code> is set, an error will be returned. Otherwise, the
request will be silently dropped.</li>
<li>Messages within a group are not guaranteed to be processed in any order
relative to each other.</li>
<li>All requests receive responses, except for ones with <code>BLOCKIO_GROUP_ITEM</code>
that do not have <code>BLOCKIO_GROUP_LAST</code> set.</li>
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
    <tr id="VMOID_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block/block.fidl;l=77">VMOID_INVALID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Value reserved for &quot;invalid&quot; VmoId. Will never be allocated by the server,
and may be utilized as a local value for an unallocated ID.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Groupid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=119">Groupid</a></td>
            <td>
                <code>uint16</code></td>
            <td>
</td>
        </tr><tr id="Reqid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=118">Reqid</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>The Request ID allowing callers to correspond requests with responses. This
field is entirely for client-side bookkeeping; there is no obligation to
make request IDs unique.</p>

</td>
        </tr><tr id="Vmoid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block/block.fidl;l=48">Vmoid</a></td>
            <td>
                <code>uint16</code></td>
            <td>
</td>
        </tr></table>

