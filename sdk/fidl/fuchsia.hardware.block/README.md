[TOC]

# fuchsia.hardware.block


## **PROTOCOLS**

## Block {#Block}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=83)*

<p>Defines access to a device which is accessible in block-granularity chunks
for reading and writing.</p>

### AttachVmo {#fuchsia.hardware.block/Block.AttachVmo}

<p>Attaches a VMO to the currently running FIFO server.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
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

### CloseFifo {#fuchsia.hardware.block/Block.CloseFifo}

<p>Shuts down the fifo server, waiting for it to be ready to be started again.</p>
<p>When this method returns, a client may safely invoke GetFifo to acquire
a new connection to the block server, without being told that a server
is already serving requests on a different fifo.</p>
<p>If, instead of invoking &quot;CloseFifo&quot;, a client merely closes their fifo,
the server automatically cleans up all resources anyway. In this case,
however, the client will have no guarantee that the next invocation of
&quot;GetFifo&quot; will return a connection successfully.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetFifo {#fuchsia.hardware.block/Block.GetFifo}

<p>Sets up a FIFO-based server on the block device; acquire the handle to it.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetInfo {#fuchsia.hardware.block/Block.GetInfo}

<p>Get information about the underlying block device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetStats {#fuchsia.hardware.block/Block.GetStats}

<p>Returns stats about the block device on the provided buffer and optionally
clears the counters.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clear</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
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

### RebindDevice {#fuchsia.hardware.block/Block.RebindDevice}

<p>Rebinds the block device (if supported).</p>
<p>WARNING: This is only added for parity with block device ioctls;
this is going to move into the device FIDL API.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Ftl {#Ftl}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=16)*


### Format {#fuchsia.hardware.block/Ftl.Format}

<p>Discards previous contents and reinitializes the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetVmo {#fuchsia.hardware.block/Ftl.GetVmo}

<p>Requests the inspect vmo from the entity.</p>
<ul>
<li>|vmo| has |ZX_RIGHTS_DUPLICATE|, |ZX_RIGHTS_TRANSFER|, |ZX_RIGHTS_READ|</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#InspectVmoProvider_GetVmo_Result'>InspectVmoProvider_GetVmo_Result</a></code>
            </td>
        </tr></table>

## InspectVmoProvider {#InspectVmoProvider}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=10)*

<p>It is treated as a separate protocol for extension if necessary.</p>

### GetVmo {#fuchsia.hardware.block/InspectVmoProvider.GetVmo}

<p>Requests the inspect vmo from the entity.</p>
<ul>
<li>|vmo| has |ZX_RIGHTS_DUPLICATE|, |ZX_RIGHTS_TRANSFER|, |ZX_RIGHTS_READ|</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#InspectVmoProvider_GetVmo_Result'>InspectVmoProvider_GetVmo_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BlockInfo {#BlockInfo}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=27)*

<p>Describes metatadata about a block device.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockInfo.block_count">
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
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BlockStats {#BlockStats}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=48)*

<p>Describes statistics about the operations on the block device since boot.
storage_metrics.CallStat.bytes_transferred is number of bytes requested
to be transferred.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockStats.read">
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

### InspectVmoProvider_GetVmo_Response {#InspectVmoProvider_GetVmo_Response}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InspectVmoProvider_GetVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VmoId {#VmoId}
*Defined in [fuchsia.hardware.block/block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=72)*

<p>A client-identifier to a VMO.
This value may be utilized by clients to refer to a VMO which is being held
by a block device server.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VmoId.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### InspectVmoProvider_GetVmo_Result {#InspectVmoProvider_GetVmo_Result}
*Defined in [fuchsia.hardware.block/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/ftl.fidl;l=13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="InspectVmoProvider_GetVmo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InspectVmoProvider_GetVmo_Response'>InspectVmoProvider_GetVmo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="InspectVmoProvider_GetVmo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="FLAG_BOOTPART">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=16">FLAG_BOOTPART</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The device has a bootdata partition map.</p>
</td>
        </tr>
    <tr id="FLAG_READONLY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=10">FLAG_READONLY</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>All writes to the block device will fail.</p>
</td>
        </tr>
    <tr id="FLAG_REMOVABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=13">FLAG_REMOVABLE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The block device may be removed from the device during operation.</p>
</td>
        </tr>
    <tr id="FLAG_TRIM_SUPPORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=19">FLAG_TRIM_SUPPORT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The device provides trim support.</p>
</td>
        </tr>
    <tr id="MAX_TRANSFER_UNBOUNDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=23">MAX_TRANSFER_UNBOUNDED</a></td>
            <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum value for a transfer size, identifying that there
effectively exists no maximum for a single operation.</p>
</td>
        </tr>
    <tr id="VMOID_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.block/block.fidl;l=78">VMOID_INVALID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Dummy value reserved for &quot;invalid&quot; VmoId. Will never be allocated by the server,
and may be utilized as a local value for an unallocated ID.</p>
</td>
        </tr>
    
</table>



