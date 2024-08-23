# ProductFilesystemConfig

The product options for configuring the filesystem. The options include which filesystems to build and how, but do not contain constraints derived from the board or partition size.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="watch_for_nand">
            <td><code>watch_for_nand</code></td>
            <td><code>bool</code></td>
            <td>Make fshost watch for NAND devices.</td>
            <td></td>
        </tr>
        <tr id="volume">
            <td><code>volume</code></td>
            <td><code><a class='link' href="../VolumeConfig">VolumeConfig</code></td>
            <td>Which volume to build to hold the filesystems.</td>
            <td>fxfs</td>
        </tr>
        <tr id="no_zxcrypt">
            <td><code>no_zxcrypt</code></td>
            <td><code>bool</code></td>
            <td>Disable zxcrypt. This argument only applies when using minfs.</td>
            <td></td>
        </tr>
        <tr id="image_name">
            <td><code>image_name</code></td>
            <td><code><a class='link' href="../ImageName">ImageName</code></td>
            <td>The filename to use for the zbi and vbmeta.</td>
            <td>fuchsia</td>
        </tr>
        <tr id="image_mode">
            <td><code>image_mode</code></td>
            <td><code><a class='link' href="../FilesystemImageMode">FilesystemImageMode</code></td>
            <td>Whether the filesystem image should be placed in a separate partition, in a ramdisk, or nonexistent.</td>
            <td>partition</td>
        </tr>
        <tr id="format_data_on_corruption">
            <td><code>format_data_on_corruption</code></td>
            <td><code><a class='link' href="../FormatDataOnCorruption">FormatDataOnCorruption</code></td>
            <td>If format_data_on_corruption is true (the default), fshost formats minfs partition on finding it corrupted.  Set to false to keep the devices in a corrupted state which might be of help to debug issues.</td>
            <td>true</td>
        </tr>
        <tr id="blobfs_write_compression_algorithm">
            <td><code>blobfs_write_compression_algorithm</code></td>
            <td><code><a class='link' href="../BlobfsWriteCompressionAlgorithm">BlobfsWriteCompressionAlgorithm</code></td>
            <td>The compression algorithm that blobfs should use for writing blobs at runtime. If unset, an internally defined system default is used.</td>
            <td></td>
        </tr>
        <tr id="blobfs_cache_eviction_policy">
            <td><code>blobfs_cache_eviction_policy</code></td>
            <td><code><a class='link' href="../BlobfsCacheEvictionPolicy">BlobfsCacheEvictionPolicy</code></td>
            <td>Controls blobfs' eviction strategy for pager-backed blobs with no open handles or VMO clones. If unset, an internally defined system default is used.</td>
            <td></td>
        </tr>
</table>
