# DataFvmVolumeConfig

Configuration options for a data filesystem.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="use_disk_based_minfs_migration">
            <td><code>use_disk_based_minfs_migration</code></td>
            <td><code>bool</code></td>
            <td>If true, will enable content-detection for partition format, supporting both minfs and fxfs filesystems. A special &quot;fs_switch&quot; file can be written to the root directory containing the string &quot;minfs&quot;, &quot;fxfs&quot; or &quot;toggle&quot; to trigger a migration from the current format to the specified format. (The &quot;toggle&quot; option will migrate back and forth at each boot.)</td>
            <td></td>
        </tr>
        <tr id="data_filesystem_format">
            <td><code>data_filesystem_format</code></td>
            <td><code><a class='link' href="../DataFilesystemFormat">DataFilesystemFormat</code></td>
            <td>Set to one of &quot;minfs&quot;, &quot;fxfs&quot;, &quot;f2fs&quot; (unstable). If set to anything other than &quot;minfs&quot;, any existing minfs partition will be migrated in-place to the specified format when fshost mounts it. Set by products</td>
            <td>fxfs</td>
        </tr>
</table>
