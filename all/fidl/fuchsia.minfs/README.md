<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.minfs



## **PROTOCOLS**

## Minfs {#Minfs}
*Defined in [fuchsia.minfs/minfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.minfs/minfs.fidl;l=63)*



### GetAllocatedRegions {#Minfs.GetAllocatedRegions}

<p>Retrieve information about allocated regions on the filesystem.</p>


#### Request {#Minfs.GetAllocatedRegions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Minfs.GetAllocatedRegions_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>regions</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetMetrics {#Minfs.GetMetrics}

<p>Acquires metrics about the currently running filesystem.</p>


#### Request {#Minfs.GetMetrics_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Minfs.GetMetrics_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>metrics</code></td>
            <td>
                <code><a class='link' href='#Metrics'>Metrics</a>?</code>
            </td>
        </tr></table>

### GetMountState {#Minfs.GetMountState}

<p>Get mount state.</p>


#### Request {#Minfs.GetMountState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Minfs.GetMountState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>mount_state</code></td>
            <td>
                <code><a class='link' href='#MountState'>MountState</a>?</code>
            </td>
        </tr></table>

### ToggleMetrics {#Minfs.ToggleMetrics}

<p>Toggle the metrics collection system on or off.</p>


#### Request {#Minfs.ToggleMetrics_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Minfs.ToggleMetrics_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BlockRegion  {#BlockRegion data-text="BlockRegion"}
*Defined in [fuchsia.minfs/minfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.minfs/minfs.fidl;l=57)*

<p>Describes a contiguous run of allocated blocks.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockRegion.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockRegion.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Metrics  {#Metrics data-text="Metrics"}
*Defined in [fuchsia.minfs/minfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.minfs/minfs.fidl;l=11)*

<p>Describes metrics about the running Minfs instance.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Metrics.fs_metrics">
            <td><code>fs_metrics</code></td>
            <td>
                <code><a class='link' href='../fuchsia.storage.metrics/'>fuchsia.storage.metrics</a>/<a class='link' href='../fuchsia.storage.metrics/#FsMetrics'>FsMetrics</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Metrics.initialized_vmos">
            <td><code>initialized_vmos</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Minfs initializes entire VMOs at once.
The following fields track this information.</p>

</td>
            <td>No default</td>
        </tr><tr id="Metrics.init_dnum_count">
            <td><code>init_dnum_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Top-level direct blocks only</p>

</td>
            <td>No default</td>
        </tr><tr id="Metrics.init_inum_count">
            <td><code>init_inum_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Top-level indirect blocks only</p>

</td>
            <td>No default</td>
        </tr><tr id="Metrics.init_dinum_count">
            <td><code>init_dinum_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Metrics.init_user_data_size">
            <td><code>init_user_data_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Metrics.init_user_data_ticks">
            <td><code>init_user_data_ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Metrics.vnodes_opened_cache_hit">
            <td><code>vnodes_opened_cache_hit</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Minfs looks up Vnodes by ino internally (using &quot;VnodeGet&quot;).
The following fields track this information.</p>

</td>
            <td>No default</td>
        </tr><tr id="Metrics.dirty_bytes">
            <td><code>dirty_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of bytes in dirty cache for which we have not issued writes yet.
The number is filesystem block aligned.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### MountState  {#MountState data-text="MountState"}
*Defined in [fuchsia.minfs/minfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.minfs/minfs.fidl;l=34)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MountState.readonly_after_initialization">
            <td><code>readonly_after_initialization</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the fileystem is operational in readonly state. There may have been
writes during mount or during replaying journal.</p>

</td>
            <td>No default</td>
        </tr><tr id="MountState.collect_metrics">
            <td><code>collect_metrics</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the mounted filesystem is collecting metrics.</p>

</td>
            <td>No default</td>
        </tr><tr id="MountState.verbose">
            <td><code>verbose</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the mounted filesystem is in verbose mode.</p>

</td>
            <td>No default</td>
        </tr><tr id="MountState.repair_filesystem">
            <td><code>repair_filesystem</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the journalled writes were allowed during mount.</p>

</td>
            <td>No default</td>
        </tr><tr id="MountState.use_journal">
            <td><code>use_journal</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the journaling is enabled.</p>

</td>
            <td>No default</td>
        </tr><tr id="MountState.dirty_cache_enabled">
            <td><code>dirty_cache_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True is dirty cache is enabled for minfs.</p>

</td>
            <td>No default</td>
        </tr>
</table>













