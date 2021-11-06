<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.paver



## **PROTOCOLS**

## BootManager {#BootManager}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=262)*

<p>Protocol for managing boot configurations.</p>
<p>All functions will first check the A/B/R metadata and reset it to
the default state if it's invalid.
The new configuration is not guaranteed to persist to storage before Flush() is called.</p>


### Flush {#BootManager.Flush}

<p>Flush all previously buffered writes to persistent storage.</p>


#### Request {#BootManager.Flush_Request}
&lt;EMPTY&gt;


#### Response {#BootManager.Flush_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### QueryActiveConfiguration {#BootManager.QueryActiveConfiguration}

<p>Queries the configuration which will be used as the default boot choice on a normal cold
boot, which may differ from the currently running configuration. <code>Configuration::RECOVERY</code>
should never be active.</p>
<p>Returns <code>ZX_ERR_NOT_SUPPORTED</code> if <code>Configuration.RECOVERY</code> is active.</p>


#### Request {#BootManager.QueryActiveConfiguration_Request}
&lt;EMPTY&gt;


#### Response {#BootManager.QueryActiveConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryActiveConfiguration_Result'>BootManager_QueryActiveConfiguration_Result</a></code>
            </td>
        </tr></table>

### QueryConfigurationLastSetActive {#BootManager.QueryConfigurationLastSetActive}

<p>Queries the configuration that was last explicitly marked as active by
SetConfigurationActive(). The result is not affected by the current status of the slot.</p>
<p>A newly updated slot is typically marked as active immediately. Therefore this interface
can be used as a way to identify the newest slot.</p>
<p>Returns <code>ZX_ERR_IO</code> if fail to load abr metadata. Returns <code>ZX_ERR_INTERNAL</code> if invalid
slot index is returned by libabr routine.</p>


#### Request {#BootManager.QueryConfigurationLastSetActive_Request}
&lt;EMPTY&gt;


#### Response {#BootManager.QueryConfigurationLastSetActive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryConfigurationLastSetActive_Result'>BootManager_QueryConfigurationLastSetActive_Result</a></code>
            </td>
        </tr></table>

### QueryConfigurationStatus {#BootManager.QueryConfigurationStatus}

<p>Queries status of <code>configuration</code>.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>Configuration.RECOVERY</code> is passed in via <code>configuration</code>.</p>


#### Request {#BootManager.QueryConfigurationStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr></table>


#### Response {#BootManager.QueryConfigurationStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryConfigurationStatus_Result'>BootManager_QueryConfigurationStatus_Result</a></code>
            </td>
        </tr></table>

### QueryCurrentConfiguration {#BootManager.QueryCurrentConfiguration}

<p>Queries the configuration the system is currently running.</p>
<p>Returns <code>ZX_ERR_NOT_SUPPORTED</code> if the <code>zvb.current_slot</code> boot argument cannot be read
or is an unexpected value.</p>


#### Request {#BootManager.QueryCurrentConfiguration_Request}
&lt;EMPTY&gt;


#### Response {#BootManager.QueryCurrentConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryCurrentConfiguration_Result'>BootManager_QueryCurrentConfiguration_Result</a></code>
            </td>
        </tr></table>

### SetConfigurationActive {#BootManager.SetConfigurationActive}

<p>Updates persistent metadata identifying which configuration should be selected as 'primary'
for booting purposes. Should only be called after <code>KERNEL</code> as well as optional
<code>VERIFIED_BOOT_METADATA</code> assets for specified <code>configuration</code> were written successfully.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>Configuration.RECOVERY</code> is passed in via <code>configuration</code>.</p>


#### Request {#BootManager.SetConfigurationActive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr></table>


#### Response {#BootManager.SetConfigurationActive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetConfigurationHealthy {#BootManager.SetConfigurationHealthy}

<p>Updates persistent metadata to mark a <a class='link' href='../fuchsia.paver/'>fuchsia.paver</a>/<a class='link' href='../fuchsia.paver/#Configuration'>Configuration</a>
as successful.</p>
<p>This function is typically used by the OS update system after having
confirmed that the configuration works as intended and the &quot;rollback to
previous slot&quot; logic is not needed anymore.</p>
<p>Compatibility between the newly successful configuration and the other
configuration is unknown. Even if the other configuration was
successful at one point, it may no longer be. This function adds a
success mark to the given configuration but also removes any success
mark on the other.</p>
<p>If <code>configuration</code> is unbootable or is
<a class='link' href='../fuchsia.paver/'>fuchsia.paver</a>/<a class='link' href='../fuchsia.paver/#Configuration.RECOVERY'>Configuration.RECOVERY</a>, <code>response</code> will be
<code>ZX_ERR_INVALID_ARGS</code>.</p>
<ul>
<li>request <code>configuration</code> the <code>Configuration</code> to mark as healthy. Must
not be <code>RECOVERY</code>.</li>
</ul>
<ul>
<li>response <code>status</code> a zx_status value indicating success or failure.</li>
</ul>


#### Request {#BootManager.SetConfigurationHealthy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr></table>


#### Response {#BootManager.SetConfigurationHealthy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetConfigurationUnbootable {#BootManager.SetConfigurationUnbootable}

<p>Updates persistent metadata identifying whether <code>configuration</code> is bootable.
Should only be called in the following situations:</p>
<ul>
<li>Before <code>KERNEL</code> as well as optional <code>VERIFIED_BOOT_METADATA</code> assets for specified
<code>configuration</code> are written.</li>
<li>After successfully booting from a new configuration and marking it healthy. This method
would be then called on the old configuration.</li>
<li>After &quot;successfully&quot; booting from a new configuration, but encountering an unrecoverable
error during health check. This method would be then called on the new configuration.</li>
</ul>
<p>If the configuration is unbootable, no action is taken.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>Configuration.RECOVERY</code> is passed in via <code>configuration</code>.</p>


#### Request {#BootManager.SetConfigurationUnbootable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr></table>


#### Response {#BootManager.SetConfigurationUnbootable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DataSink {#DataSink}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=139)*

<p>Protocol for reading and writing boot partitions.</p>
<p>A note on DataSink.Flush() (and BootManager.Flush() coming after):</p>
<p>Some platforms may implement the Flush() fidl interface of DataSink/BootManager. For these
platforms, the update of some system images and A/B configuration is not persisted to storage
immediately and only buffered internally when the write fidl interfaces return. The data is
guaranteed to be persisted only after the Flush() interfaces are called.</p>
<p>If not implemented, Flush() is no-op and system images and A/B configuration will be persisted
to storage immediately after the write fidl interfaces return.</p>
<p>For all platforms, it is guaranteed that if DataSink.Flush() is implemented, BootManager.Flush()
is implemented as well. Therefore, in the context of system update, both of the following update
sequences are safe in the sense that, new A/B configuration will not be persisted to storage
before new system images.
DataSink.Write<a href="">...</a> --&gt; DataSink.Flush() --&gt; BootManager.Set<a href="">...</a> --&gt; BootManager.Flush()
DataSink.Write<a href="">...</a> --&gt; BootManager.Set<a href="">...</a> --&gt; DataSink.Flush() --&gt; BootManager.Flush()</p>


### Flush {#DataSink.Flush}

<p>Flush all previously buffered writes to persistent storage.</p>


#### Request {#DataSink.Flush_Request}
&lt;EMPTY&gt;


#### Response {#DataSink.Flush_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ReadAsset {#DataSink.ReadAsset}

<p>Reads partition corresponding to <code>configuration</code> and <code>asset</code> into a
vmo and returns it.</p>


#### Request {#DataSink.ReadAsset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr><tr>
            <td><code>asset</code></td>
            <td>
                <code><a class='link' href='#Asset'>Asset</a></code>
            </td>
        </tr></table>


#### Response {#DataSink.ReadAsset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DataSink_ReadAsset_Result'>DataSink_ReadAsset_Result</a></code>
            </td>
        </tr></table>

### WipeVolume {#DataSink.WipeVolume}

<p>Wipes the FVM partition from the device. Should not be confused with factory reset, which
is less intrusive. The result is that the default FVM volumes are re-created, but empty.</p>
<p>Notable use cases include recovering from corrupted FVM as well as setting device to a
&quot;clean&quot; state for automation.</p>
<p>If <code>block_device</code> is not provided, the paver will perform a search for the the FVM.
If multiple block devices have valid GPT, <code>block_device</code> can be provided to specify
which one to target. It assumed that channel backing <code>block_device</code> also implements
<code>fuchsia.io.Node</code> for now.</p>
<p>On success, returns a channel to the initialized FVM volume.</p>


#### Request {#DataSink.WipeVolume_Request}
&lt;EMPTY&gt;


#### Response {#DataSink.WipeVolume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DataSink_WipeVolume_Result'>DataSink_WipeVolume_Result</a></code>
            </td>
        </tr></table>

### WriteAsset {#DataSink.WriteAsset}

<p>Writes partition corresponding to <code>configuration</code> and <code>asset</code> with data from <code>payload</code>.
<code>payload</code> may need to be resized to the partition size, so the provided vmo must have
been created with <code>ZX_VMO_RESIZABLE</code> or must be a child VMO that was created with
<code>ZX_VMO_CHILD_RESIZABLE</code>. Will zero out rest of the partition if <code>payload</code> is smaller
than the size of the partition being written.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>configuration</code> specifies active configuration.</p>


#### Request {#DataSink.WriteAsset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr><tr>
            <td><code>asset</code></td>
            <td>
                <code><a class='link' href='#Asset'>Asset</a></code>
            </td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DataSink.WriteAsset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteBootloader {#DataSink.WriteBootloader}

<p>Writes bootloader partition with data from <code>payload</code>.</p>
<p><code>payload</code> may need to be resized to the partition size, so the provided vmo must have
been created with <code>ZX_VMO_RESIZABLE</code> or must be a child VMO that was created with
<code>ZX_VMO_CHILD_RESIZABLE</code>.</p>
<p><b>DEPRECATED </b></p>

#### Request {#DataSink.WriteBootloader_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DataSink.WriteBootloader_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteDataFile {#DataSink.WriteDataFile}

<p>Writes /data/<code>filename</code> with data from <code>payload</code>. Overwrites file if it already exists.</p>


#### Request {#DataSink.WriteDataFile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filename</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DataSink.WriteDataFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteFirmware {#DataSink.WriteFirmware}

<p>Writes firmware data from <code>payload</code>.</p>
<p><code>configuration</code> represents the A/B/R configuration. For platforms that do not support
firmware A/B/R, the parameter will be ignored by the underlying device-specific logic .</p>
<p><code>type</code> is a device-specific string identifying the payload contents,
used to select the proper paving logic. For example, a device with
multiple bootloader stages might send them as separate calls to
<code>WriteFirmware()</code>, differentiated by <code>type</code>. An empty string
indicates the default type.</p>
<p><code>payload</code> may need to be resized to the partition size, so the provided
vmo must have been created with <code>ZX_VMO_RESIZABLE</code> or must be a child
VMO that was created with <code>ZX_VMO_CHILD_RESIZABLE</code>.</p>


#### Request {#DataSink.WriteFirmware_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DataSink.WriteFirmware_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WriteFirmwareResult'>WriteFirmwareResult</a></code>
            </td>
        </tr></table>

### WriteVolumes {#DataSink.WriteVolumes}

<p>Writes FVM with data from streamed via <code>payload</code>. This potentially affects all
configurations.</p>


#### Request {#DataSink.WriteVolumes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PayloadStream'>PayloadStream</a></code>
            </td>
        </tr></table>


#### Response {#DataSink.WriteVolumes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DynamicDataSink {#DynamicDataSink}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=239)*

<p>Specialized DataSink with dynamic partition tables.</p>


### Flush {#DynamicDataSink.Flush}

<p>Flush all previously buffered writes to persistent storage.</p>


#### Request {#DynamicDataSink.Flush_Request}
&lt;EMPTY&gt;


#### Response {#DynamicDataSink.Flush_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### InitializePartitionTables {#DynamicDataSink.InitializePartitionTables}

<p>Initializes partitions on given block device.</p>


#### Request {#DynamicDataSink.InitializePartitionTables_Request}
&lt;EMPTY&gt;


#### Response {#DynamicDataSink.InitializePartitionTables_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ReadAsset {#DynamicDataSink.ReadAsset}

<p>Reads partition corresponding to <code>configuration</code> and <code>asset</code> into a
vmo and returns it.</p>


#### Request {#DynamicDataSink.ReadAsset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr><tr>
            <td><code>asset</code></td>
            <td>
                <code><a class='link' href='#Asset'>Asset</a></code>
            </td>
        </tr></table>


#### Response {#DynamicDataSink.ReadAsset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DataSink_ReadAsset_Result'>DataSink_ReadAsset_Result</a></code>
            </td>
        </tr></table>

### WipePartitionTables {#DynamicDataSink.WipePartitionTables}

<p>Wipes all entries from the partition table of the specified block device.
Currently only supported on devices with a GPT.</p>
<p><em>WARNING</em>: This API may destructively remove non-fuchsia maintained partitions from
the block device.</p>


#### Request {#DynamicDataSink.WipePartitionTables_Request}
&lt;EMPTY&gt;


#### Response {#DynamicDataSink.WipePartitionTables_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WipeVolume {#DynamicDataSink.WipeVolume}

<p>Wipes the FVM partition from the device. Should not be confused with factory reset, which
is less intrusive. The result is that the default FVM volumes are re-created, but empty.</p>
<p>Notable use cases include recovering from corrupted FVM as well as setting device to a
&quot;clean&quot; state for automation.</p>
<p>If <code>block_device</code> is not provided, the paver will perform a search for the the FVM.
If multiple block devices have valid GPT, <code>block_device</code> can be provided to specify
which one to target. It assumed that channel backing <code>block_device</code> also implements
<code>fuchsia.io.Node</code> for now.</p>
<p>On success, returns a channel to the initialized FVM volume.</p>


#### Request {#DynamicDataSink.WipeVolume_Request}
&lt;EMPTY&gt;


#### Response {#DynamicDataSink.WipeVolume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DataSink_WipeVolume_Result'>DataSink_WipeVolume_Result</a></code>
            </td>
        </tr></table>

### WriteAsset {#DynamicDataSink.WriteAsset}

<p>Writes partition corresponding to <code>configuration</code> and <code>asset</code> with data from <code>payload</code>.
<code>payload</code> may need to be resized to the partition size, so the provided vmo must have
been created with <code>ZX_VMO_RESIZABLE</code> or must be a child VMO that was created with
<code>ZX_VMO_CHILD_RESIZABLE</code>. Will zero out rest of the partition if <code>payload</code> is smaller
than the size of the partition being written.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>configuration</code> specifies active configuration.</p>


#### Request {#DynamicDataSink.WriteAsset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr><tr>
            <td><code>asset</code></td>
            <td>
                <code><a class='link' href='#Asset'>Asset</a></code>
            </td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DynamicDataSink.WriteAsset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteBootloader {#DynamicDataSink.WriteBootloader}

<p>Writes bootloader partition with data from <code>payload</code>.</p>
<p><code>payload</code> may need to be resized to the partition size, so the provided vmo must have
been created with <code>ZX_VMO_RESIZABLE</code> or must be a child VMO that was created with
<code>ZX_VMO_CHILD_RESIZABLE</code>.</p>
<p><b>DEPRECATED </b></p>

#### Request {#DynamicDataSink.WriteBootloader_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DynamicDataSink.WriteBootloader_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteDataFile {#DynamicDataSink.WriteDataFile}

<p>Writes /data/<code>filename</code> with data from <code>payload</code>. Overwrites file if it already exists.</p>


#### Request {#DynamicDataSink.WriteDataFile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filename</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DynamicDataSink.WriteDataFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteFirmware {#DynamicDataSink.WriteFirmware}

<p>Writes firmware data from <code>payload</code>.</p>
<p><code>configuration</code> represents the A/B/R configuration. For platforms that do not support
firmware A/B/R, the parameter will be ignored by the underlying device-specific logic .</p>
<p><code>type</code> is a device-specific string identifying the payload contents,
used to select the proper paving logic. For example, a device with
multiple bootloader stages might send them as separate calls to
<code>WriteFirmware()</code>, differentiated by <code>type</code>. An empty string
indicates the default type.</p>
<p><code>payload</code> may need to be resized to the partition size, so the provided
vmo must have been created with <code>ZX_VMO_RESIZABLE</code> or must be a child
VMO that was created with <code>ZX_VMO_CHILD_RESIZABLE</code>.</p>


#### Request {#DynamicDataSink.WriteFirmware_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DynamicDataSink.WriteFirmware_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WriteFirmwareResult'>WriteFirmwareResult</a></code>
            </td>
        </tr></table>

### WriteVolumes {#DynamicDataSink.WriteVolumes}

<p>Writes FVM with data from streamed via <code>payload</code>. This potentially affects all
configurations.</p>


#### Request {#DynamicDataSink.WriteVolumes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PayloadStream'>PayloadStream</a></code>
            </td>
        </tr></table>


#### Response {#DynamicDataSink.WriteVolumes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Paver {#Paver}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=86)*



### FindBootManager {#Paver.FindBootManager}

<p>Attempts to auto-discover the boot manager.</p>
<p><code>boot_manager</code> will be closed on error, with an epitaph provided on failure reason.
ZX_ERR_NOT_SUPPORTED indicates lack of support and configuration A is always booted from.</p>


#### Request {#Paver.FindBootManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>boot_manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BootManager'>BootManager</a>&gt;</code>
            </td>
        </tr></table>



### FindDataSink {#Paver.FindDataSink}

<p>Attempts to auto-discover the data sink where assets and volumes will get paved to.
On devices with GPT, the partition must have a valid FVM partition in order for
auto-discovery to find it. If multiple devices are found suitable, error is returned.</p>
<p><code>data_sink</code> will be closed on error, with an epitaph provided on failure reason.</p>


#### Request {#Paver.FindDataSink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_sink</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DataSink'>DataSink</a>&gt;</code>
            </td>
        </tr></table>



### FindSysconfig {#Paver.FindSysconfig}

<p>Find Sysconfig service.</p>


#### Request {#Paver.FindSysconfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sysconfig</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Sysconfig'>Sysconfig</a>&gt;</code>
            </td>
        </tr></table>



### UseBlockDevice {#Paver.UseBlockDevice}

<p>Provide a block device to use as a data sink. Assets and volumes will be paved to
partitions within this block device.</p>
<p>It assumes that channel backing <code>block_device</code> also implements <code>fuchsia.io.Node</code> for now.</p>
<p><code>data_sink</code> will be closed on error, with an epitaph provided on failure reason.</p>


#### Request {#Paver.UseBlockDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>block_device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#Block'>Block</a></code>
            </td>
        </tr><tr>
            <td><code>data_sink</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DynamicDataSink'>DynamicDataSink</a>&gt;</code>
            </td>
        </tr></table>



## PayloadStream {#PayloadStream}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=68)*

<p>Protocol for streaming the FVM payload.</p>


### ReadData {#PayloadStream.ReadData}

<p>Reads data into the pre-registered vmo.</p>


#### Request {#PayloadStream.ReadData_Request}
&lt;EMPTY&gt;


#### Response {#PayloadStream.ReadData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ReadResult'>ReadResult</a></code>
            </td>
        </tr></table>

### RegisterVmo {#PayloadStream.RegisterVmo}

<p>Registers a VMO to stream into.</p>
<p>This can be called once per PayloadStream.
Any subsequent calls will return ZX_ERR_ALREADY_BOUND.</p>


#### Request {#PayloadStream.RegisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#PayloadStream.RegisterVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Sysconfig {#Sysconfig}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=365)*

<p>Protocol that provides access to sysconfig-data sub-partition in sysconfig partition.
The main user of the protocol are pkg-solver and system update-checker, which need to
read/write sysconfig-data channel.</p>


### Flush {#Sysconfig.Flush}

<p>Flush all previously buffered data to persistent storage.</p>


#### Request {#Sysconfig.Flush_Request}
&lt;EMPTY&gt;


#### Response {#Sysconfig.Flush_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetPartitionSize {#Sysconfig.GetPartitionSize}

<p>Get sub-partition size.</p>


#### Request {#Sysconfig.GetPartitionSize_Request}
&lt;EMPTY&gt;


#### Response {#Sysconfig.GetPartitionSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Sysconfig_GetPartitionSize_Result'>Sysconfig_GetPartitionSize_Result</a></code>
            </td>
        </tr></table>

### Read {#Sysconfig.Read}

<p>Read from the sub-partition</p>


#### Request {#Sysconfig.Read_Request}
&lt;EMPTY&gt;


#### Response {#Sysconfig.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Sysconfig_Read_Result'>Sysconfig_Read_Result</a></code>
            </td>
        </tr></table>

### Wipe {#Sysconfig.Wipe}

<p>Wipe all data in the sub-partition (write 0 to all bytes).</p>


#### Request {#Sysconfig.Wipe_Request}
&lt;EMPTY&gt;


#### Response {#Sysconfig.Wipe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Write {#Sysconfig.Write}

<p>Writes to the sub-partition</p>


#### Request {#Sysconfig.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#Sysconfig.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BootManager_QueryActiveConfiguration_Response  {#BootManager_QueryActiveConfiguration_Response data-text="BootManager_QueryActiveConfiguration_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=276)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BootManager_QueryActiveConfiguration_Response.configuration">
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BootManager_QueryConfigurationLastSetActive_Response  {#BootManager_QueryConfigurationLastSetActive_Response data-text="BootManager_QueryConfigurationLastSetActive_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=288)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BootManager_QueryConfigurationLastSetActive_Response.configuration">
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BootManager_QueryConfigurationStatus_Response  {#BootManager_QueryConfigurationStatus_Response data-text="BootManager_QueryConfigurationStatus_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=297)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BootManager_QueryConfigurationStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#ConfigurationStatus'>ConfigurationStatus</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BootManager_QueryCurrentConfiguration_Response  {#BootManager_QueryCurrentConfiguration_Response data-text="BootManager_QueryCurrentConfiguration_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=267)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BootManager_QueryCurrentConfiguration_Response.configuration">
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DataSink_ReadAsset_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataSink_ReadAsset_Response data-text="DataSink_ReadAsset_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=145)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DataSink_ReadAsset_Response.asset">
            <td><code>asset</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DataSink_WipeVolume_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataSink_WipeVolume_Response data-text="DataSink_WipeVolume_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=228)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DataSink_WipeVolume_Response.volume">
            <td><code>volume</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.volume/'>fuchsia.hardware.block.volume</a>/<a class='link' href='../fuchsia.hardware.block.volume/#VolumeManager'>VolumeManager</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ReadInfo  {#ReadInfo data-text="ReadInfo"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=38)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReadInfo.offset">
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
            <td><p>Offset into VMO where read data starts.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReadInfo.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of read data.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Sysconfig_GetPartitionSize_Response  {#Sysconfig_GetPartitionSize_Response data-text="Sysconfig_GetPartitionSize_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=379)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Sysconfig_GetPartitionSize_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Sysconfig_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Sysconfig_Read_Response data-text="Sysconfig_Read_Response"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=367)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Sysconfig_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Asset [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Asset}
Type: <code>uint32</code>

*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=21)*

<p>Describes assets which may be updated. Each asset has 3 versions, each tied to a particular
configuration.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Asset.KERNEL">
            <td><code>KERNEL</code></td>
            <td><code>1</code></td>
            <td><p>Zircon Boot Image (ZBI) containing the kernel image as well as bootfs.</p>

</td>
        </tr><tr id="Asset.VERIFIED_BOOT_METADATA">
            <td><code>VERIFIED_BOOT_METADATA</code></td>
            <td><code>2</code></td>
            <td><p>Metadata used for verified boot purposes.</p>

</td>
        </tr></table>

### Configuration [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Configuration}
Type: <code>uint32</code>

*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=13)*

<p>Describes the version of an asset.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Configuration.A">
            <td><code>A</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Configuration.B">
            <td><code>B</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Configuration.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### ConfigurationStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ConfigurationStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=29)*

<p>Set of states configuration may be in.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConfigurationStatus.HEALTHY">
            <td><code>HEALTHY</code></td>
            <td><code>1</code></td>
            <td><p>Bootable and health checked.</p>

</td>
        </tr><tr id="ConfigurationStatus.PENDING">
            <td><code>PENDING</code></td>
            <td><code>2</code></td>
            <td><p>Bootable but not yet marked healthy.</p>

</td>
        </tr><tr id="ConfigurationStatus.UNBOOTABLE">
            <td><code>UNBOOTABLE</code></td>
            <td><code>3</code></td>
            <td><p>Unbootable.</p>

</td>
        </tr></table>





## **UNIONS**

### BootManager_QueryActiveConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BootManager_QueryActiveConfiguration_Result data-text="BootManager_QueryActiveConfiguration_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=276)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BootManager_QueryActiveConfiguration_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryActiveConfiguration_Response'>BootManager_QueryActiveConfiguration_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BootManager_QueryActiveConfiguration_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BootManager_QueryConfigurationLastSetActive_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BootManager_QueryConfigurationLastSetActive_Result data-text="BootManager_QueryConfigurationLastSetActive_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=288)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BootManager_QueryConfigurationLastSetActive_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryConfigurationLastSetActive_Response'>BootManager_QueryConfigurationLastSetActive_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BootManager_QueryConfigurationLastSetActive_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BootManager_QueryConfigurationStatus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BootManager_QueryConfigurationStatus_Result data-text="BootManager_QueryConfigurationStatus_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=297)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BootManager_QueryConfigurationStatus_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryConfigurationStatus_Response'>BootManager_QueryConfigurationStatus_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BootManager_QueryConfigurationStatus_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BootManager_QueryCurrentConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BootManager_QueryCurrentConfiguration_Result data-text="BootManager_QueryCurrentConfiguration_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=267)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BootManager_QueryCurrentConfiguration_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BootManager_QueryCurrentConfiguration_Response'>BootManager_QueryCurrentConfiguration_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BootManager_QueryCurrentConfiguration_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DataSink_ReadAsset_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataSink_ReadAsset_Result data-text="DataSink_ReadAsset_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=145)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DataSink_ReadAsset_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataSink_ReadAsset_Response'>DataSink_ReadAsset_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DataSink_ReadAsset_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DataSink_WipeVolume_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataSink_WipeVolume_Result data-text="DataSink_WipeVolume_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=228)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DataSink_WipeVolume_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataSink_WipeVolume_Response'>DataSink_WipeVolume_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DataSink_WipeVolume_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ReadResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ReadResult data-text="ReadResult"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=45)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ReadResult.err">
            <td>1</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Error encountered while reading data.</p>

</td>
        </tr><tr id="ReadResult.eof">
            <td>2</td>
            <td><code>eof</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>End of file reached.</p>

</td>
        </tr><tr id="ReadResult.info">
            <td>3</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ReadInfo'>ReadInfo</a></code>
            </td>
            <td><p>Information about location of successfully read data within pre-registered VMO.</p>

</td>
        </tr></table>

### Sysconfig_GetPartitionSize_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Sysconfig_GetPartitionSize_Result data-text="Sysconfig_GetPartitionSize_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=379)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Sysconfig_GetPartitionSize_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sysconfig_GetPartitionSize_Response'>Sysconfig_GetPartitionSize_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Sysconfig_GetPartitionSize_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Sysconfig_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Sysconfig_Read_Result data-text="Sysconfig_Read_Result"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=367)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Sysconfig_Read_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sysconfig_Read_Response'>Sysconfig_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Sysconfig_Read_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### WriteFirmwareResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WriteFirmwareResult data-text="WriteFirmwareResult"}
*Defined in [fuchsia.paver/paver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.paver/paver.fidl;l=54)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="WriteFirmwareResult.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>The result status if a write was attempted.</p>

</td>
        </tr><tr id="WriteFirmwareResult.unsupported">
            <td>2</td>
            <td><code>unsupported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if a write was not attempted due to unsupported firmware. This could
be either unsupported content type or unsupported A/B configuration.</p>
<p>Callers must not treat this as a fatal error, but instead ignore it and
continue to update the device. This is important to be able to add new
items to an update package without breaking updates on older devices.</p>

</td>
        </tr></table>







