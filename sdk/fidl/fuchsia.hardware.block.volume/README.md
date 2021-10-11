<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.block.volume



## **PROTOCOLS**

## BlockVolume {#BlockVolume}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.volume/volume.fidl;l=38)*



### Destroy {#BlockVolume.Destroy}

<p>Destroys the current partition, removing it from the Volume Manager, and
freeing all underlying storage.</p>


#### Request {#BlockVolume.Destroy_Request}
&lt;EMPTY&gt;


#### Response {#BlockVolume.Destroy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Extend {#BlockVolume.Extend}

<p>Attempts to extend a virtual partition.</p>


#### Request {#BlockVolume.Extend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>extent</code></td>
            <td>
                <code><a class='link' href='#SliceExtent'>SliceExtent</a></code>
            </td>
        </tr></table>


#### Response {#BlockVolume.Extend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Query {#BlockVolume.Query}

<p>Acquire slice size information about the parent volume.</p>


#### Request {#BlockVolume.Query_Request}
&lt;EMPTY&gt;


#### Response {#BlockVolume.Query_Response}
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
                <code><a class='link' href='#ParentVolumeInfo'>ParentVolumeInfo</a></code>
            </td>
        </tr></table>

### QuerySlices {#BlockVolume.QuerySlices}

<p>Returns the number of contiguous slices from a collection
of start offsets.</p>


#### Request {#BlockVolume.QuerySlices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start</code></td>
            <td>
                <code>vector&lt;uint64&gt;[16]</code>
            </td>
        </tr></table>


#### Response {#BlockVolume.QuerySlices_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>responses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SliceRegion'>SliceRegion</a>&gt;[16]</code>
            </td>
        </tr></table>

### Shrink {#BlockVolume.Shrink}

<p>Shrinks a virtual Partition.</p>


#### Request {#BlockVolume.Shrink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>extent</code></td>
            <td>
                <code><a class='link' href='#SliceExtent'>SliceExtent</a></code>
            </td>
        </tr></table>


#### Response {#BlockVolume.Shrink_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Volume {#Volume}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=158)*

<p>Volume is a partition which may access virtually-mapped blocks within a device.</p>


### AttachVmo {#Volume.AttachVmo}

<p>Attaches a VMO to the currently running FIFO server.</p>


#### Request {#Volume.AttachVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#Volume.AttachVmo_Response}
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
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#VmoId'>VmoId</a>?</code>
            </td>
        </tr></table>

### CloseFifo {#Volume.CloseFifo}

<p>Shuts down the fifo server, waiting for it to be ready to be started again.</p>
<p>When this method returns, a client may safely invoke GetFifo to acquire
a new connection to the block server, without being told that a server
is already serving requests on a different fifo.</p>
<p>If, instead of invoking &quot;CloseFifo&quot;, a client merely closes their fifo,
the server automatically cleans up all resources anyway. In this case,
however, the client will have no guarantee that the next invocation of
&quot;GetFifo&quot; will return a connection successfully.</p>


#### Request {#Volume.CloseFifo_Request}
&lt;EMPTY&gt;


#### Response {#Volume.CloseFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Destroy {#Volume.Destroy}

<p>Destroys the current partition, removing it from the VolumeManager, and
freeing all underlying storage. The connection to the volume is also closed.</p>


#### Request {#Volume.Destroy_Request}
&lt;EMPTY&gt;


#### Response {#Volume.Destroy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Extend {#Volume.Extend}

<p>Extends the mapping of this partition.</p>
<p>The ability to extend the partition is dependent on having sufficient free space on the
underlying device, having sufficient free slots for tracking the bytes in the volume
manager header, and the partition limit (see VolumeManager.SetPartitionLimit).</p>


#### Request {#Volume.Extend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_slice</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Volume.Extend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetFifo {#Volume.GetFifo}

<p>Sets up a FIFO-based server on the block device; acquire the handle to it.</p>


#### Request {#Volume.GetFifo_Request}
&lt;EMPTY&gt;


#### Response {#Volume.GetFifo_Response}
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

### GetInfo {#Volume.GetInfo}

<p>Get information about the underlying block device.</p>


#### Request {#Volume.GetInfo_Request}
&lt;EMPTY&gt;


#### Response {#Volume.GetInfo_Response}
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
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#BlockInfo'>BlockInfo</a>?</code>
            </td>
        </tr></table>

### GetInstanceGuid {#Volume.GetInstanceGuid}

<p>Gets the instance GUID of the partition (if one exists).
If the partition has no instance GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#Volume.GetInstanceGuid_Request}
&lt;EMPTY&gt;


#### Response {#Volume.GetInstanceGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a>?</code>
            </td>
        </tr></table>

### GetName {#Volume.GetName}

<p>Gets the name of the partition (if one exists).
If the partition has no name, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#Volume.GetName_Request}
&lt;EMPTY&gt;


#### Response {#Volume.GetName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[128]?</code>
            </td>
        </tr></table>

### GetStats {#Volume.GetStats}

<p>Returns stats about the block device on the provided buffer and optionally
clears the counters.</p>


#### Request {#Volume.GetStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clear</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Volume.GetStats_Response}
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
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#BlockStats'>BlockStats</a>?</code>
            </td>
        </tr></table>

### GetTypeGuid {#Volume.GetTypeGuid}

<p>Gets the type GUID of the partition (if one exists).
If the partition has no type GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#Volume.GetTypeGuid_Request}
&lt;EMPTY&gt;


#### Response {#Volume.GetTypeGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a>?</code>
            </td>
        </tr></table>

### Query {#Volume.Query}

<p>Gets slice size information about the parent volume.</p>


#### Request {#Volume.Query_Request}
&lt;EMPTY&gt;


#### Response {#Volume.Query_Response}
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
                <code><a class='link' href='#VolumeInfo'>VolumeInfo</a>?</code>
            </td>
        </tr></table>

### QuerySlices {#Volume.QuerySlices}

<p>Returns the number of contiguous allocated (or unallocated) vslices
starting from each vslice.</p>


#### Request {#Volume.QuerySlices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_slices</code></td>
            <td>
                <code>vector&lt;uint64&gt;[16]</code>
            </td>
        </tr></table>


#### Response {#Volume.QuerySlices_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>response</code></td>
            <td>
                <code>[16]</code>
            </td>
        </tr><tr>
            <td><code>response_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### RebindDevice {#Volume.RebindDevice}

<p>Rebinds the block device (if supported).</p>
<p>WARNING: This is only added for parity with block device ioctls;
this is going to move into the device FIDL API.</p>


#### Request {#Volume.RebindDevice_Request}
&lt;EMPTY&gt;


#### Response {#Volume.RebindDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Shrink {#Volume.Shrink}

<p>Shrinks a virtual partition. Returns <code>ZX_OK</code> if ANY slices are
freed, even if part of the requested range contains unallocated slices.</p>


#### Request {#Volume.Shrink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_slice</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Volume.Shrink_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## VolumeManager {#VolumeManager}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=50)*

<p>VolumeManager controls a collection of Volumes.</p>


### Activate {#VolumeManager.Activate}

<p>Atomically marks a vpartition (by instance GUID) as inactive, while finding
another partition (by instance GUID) and marking it as active.</p>
<p>If the &quot;old&quot; partition does not exist, the GUID is ignored.
If the &quot;old&quot; partition is the same as the &quot;new&quot; partition, the &quot;old&quot;
GUID is ignored.
If the &quot;new&quot; partition does not exist, <code>ZX_ERR_NOT_FOUND</code> is returned.</p>
<p>This function does not destroy the &quot;old&quot; partition, it just marks it as
inactive -- to reclaim that space, the &quot;old&quot; partition must be explicitly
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
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr><tr>
            <td><code>new_guid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr></table>


#### Response {#VolumeManager.Activate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr><tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#VolumeManager.AllocatePartition_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInfo {#VolumeManager.GetInfo}

<p>Gets the VolumeManagerInfo describing this instance of the <code>VolumeManager</code>.</p>


#### Request {#VolumeManager.GetInfo_Request}
&lt;EMPTY&gt;


#### Response {#VolumeManager.GetInfo_Response}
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
                <code><a class='link' href='#VolumeManagerInfo'>VolumeManagerInfo</a>?</code>
            </td>
        </tr></table>

### GetPartitionLimit {#VolumeManager.GetPartitionLimit}

<p>Retrieves the allocation limit for the partition. A return value of 0 indicates that there
is no limit and the partition can be extended as long as there is available space on the
device.</p>
<p>Currently the partition limit is not persisted across reboots but this may change in the
future.</p>


#### Request {#VolumeManager.GetPartitionLimit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr></table>


#### Response {#VolumeManager.GetPartitionLimit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>byte_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Query {#VolumeManager.Query}

<p>Gets slice size information about all volumes.</p>


#### Request {#VolumeManager.Query_Request}
&lt;EMPTY&gt;


#### Response {#VolumeManager.Query_Response}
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
                <code><a class='link' href='#VolumeInfo'>VolumeInfo</a>?</code>
            </td>
        </tr></table>

### SetPartitionLimit {#VolumeManager.SetPartitionLimit}

<p>Sets the allocation limit for the partition. Partitions can not be extended beyond their
allocation limit.</p>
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
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr><tr>
            <td><code>byte_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#VolumeManager.SetPartitionLimit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr></table>


#### Response {#VolumeManager.SetPartitionName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#VolumeManager_SetPartitionName_Result'>VolumeManager_SetPartitionName_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ParentVolumeInfo  {#ParentVolumeInfo data-text="ParentVolumeInfo"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.volume/volume.fidl;l=9)*

<p>Information about the parent device of the current volume.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ParentVolumeInfo.slice_size">
            <td><code>slice_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The size of a single slice, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="ParentVolumeInfo.virtual_slice_count">
            <td><code>virtual_slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of addressable slices within a volume.</p>

</td>
            <td>No default</td>
        </tr><tr id="ParentVolumeInfo.physical_slice_count_total">
            <td><code>physical_slice_count_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total number of slices which are allocatable.</p>

</td>
            <td>No default</td>
        </tr><tr id="ParentVolumeInfo.physical_slice_count_used">
            <td><code>physical_slice_count_used</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total number of slices which are allocated.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SliceExtent  {#SliceExtent data-text="SliceExtent"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.volume/volume.fidl;l=21)*

<p>Describes an region within a Volume. Both units are in &quot;slices&quot;.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SliceExtent.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SliceExtent.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SliceRegion  {#SliceRegion data-text="SliceRegion"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.volume/volume.fidl;l=29)*

<p>Information about an extent of virtual slices.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SliceRegion.allocated">
            <td><code>allocated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the virtual slices are allocated, false otherwise.</p>

</td>
            <td>No default</td>
        </tr><tr id="SliceRegion.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of contiguous virtual slices.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### VolumeInfo  {#VolumeInfo data-text="VolumeInfo"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=11)*

<p>VolumeInfo describes characteristics of either a single Volume, or all
Volumes combined.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VolumeInfo.slice_size">
            <td><code>slice_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of a single slice, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="VolumeInfo.vslice_count">
            <td><code>vslice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of addressable slices.</p>

</td>
            <td>No default</td>
        </tr><tr id="VolumeInfo.pslice_total_count">
            <td><code>pslice_total_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of allocatable slices.</p>

</td>
            <td>No default</td>
        </tr><tr id="VolumeInfo.pslice_allocated_count">
            <td><code>pslice_allocated_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of currently allocated slices.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### VolumeManagerInfo  {#VolumeManagerInfo data-text="VolumeManagerInfo"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=29)*

<p>VolumeManagerInfo describes the properties of the existing volume manager.
This properties are specific for the VolumeManager and are not specific
to each Volume.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VolumeManagerInfo.slice_size">
            <td><code>slice_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of a single slice, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="VolumeManagerInfo.current_slice_count">
            <td><code>current_slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size in bytes of the partition the VolumeManager is able to address with respect to the available space.</p>

</td>
            <td>No default</td>
        </tr><tr id="VolumeManagerInfo.maximum_slice_count">
            <td><code>maximum_slice_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The maximum capacity which the Volume Manager could grow to utilize, if the
partition containing the Volume Manager itself expands (i.e., the Volume Manager
is initialized on a GPT partition that has extended beyond the originally allocated
capacity).
This resize occurs automatically on initialization of the Volume Manager,
and adjusts the result of <code>current_slice_count</code> to reflect the currently usable size.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### VolumeManager_SetPartitionName_Response  {#VolumeManager_SetPartitionName_Response data-text="VolumeManager_SetPartitionName_Response"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=136)*




&lt;EMPTY&gt;

### VsliceRange  {#VsliceRange data-text="VsliceRange"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=148)*

<p>VsliceRange describes a range of virtual slices: start, length, and allocated status.</p>
<p>These ranges are returned in an ordered container, which implicitly describes the
starting offset, starting from the &quot;index zero&quot; slice.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VsliceRange.allocated">
            <td><code>allocated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the virtual slices are allocated, false otherwise.</p>

</td>
            <td>No default</td>
        </tr><tr id="VsliceRange.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of contiguous virtual slices.</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### VolumeManager_SetPartitionName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#VolumeManager_SetPartitionName_Result data-text="VolumeManager_SetPartitionName_Result"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=136)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="VolumeManager_SetPartitionName_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VolumeManager_SetPartitionName_Response'>VolumeManager_SetPartitionName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="VolumeManager_SetPartitionName_Result.err">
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
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ALLOCATE_PARTITION_FLAG_INACTIVE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=47">ALLOCATE_PARTITION_FLAG_INACTIVE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates that the partition should be created as inactive, implying that it
will be destroyed on reboot (unless activated by a call to &quot;Activate&quot;).</p>

</td>
        </tr>
    <tr id="MAX_SLICE_QUERY_REQUESTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.volume/volume.fidl;l=26">MAX_SLICE_QUERY_REQUESTS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SLICE_REQUESTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=141">MAX_SLICE_REQUESTS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>An arbitrary cap on the number of slices which may be requested when querying
for allocation information from a volume.</p>

</td>
        </tr>
    
</table>



