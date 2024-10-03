# StorageConfig

Platform configuration options for storage support.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="storage_host_enabled">
            <td><code>storage_host_enabled</code></td>
            <td><code>bool</code></td>
            <td>Enables storage-host.  See RFC (https://fxrev.dev/1077832) for details.</td>
            <td></td>
        </tr>
        <tr id="mutable_storage_garbage_collection">
            <td><code>mutable_storage_garbage_collection</code></td>
            <td><code>bool</code></td>
            <td>Enable the automatic garbage collection of mutable storage.</td>
            <td></td>
        </tr>
        <tr id="live_usb_enabled">
            <td><code>live_usb_enabled</code></td>
            <td><code>bool</code></td>
            <td>DEPRECATED.  To be removed.</td>
            <td></td>
        </tr>
        <tr id="filesystems">
            <td><code>filesystems</code></td>
            <td><code><a class='link' href="../ProductFilesystemConfig">ProductFilesystemConfig</code></td>
            <td></td>
            <td>\[object]</td>
        </tr>
        <tr id="factory_data">
            <td><code>factory_data</code></td>
            <td><code><a class='link' href="../FactoryDataConfig">FactoryDataConfig</code></td>
            <td></td>
            <td>\[object]</td>
        </tr>
        <tr id="disable_automount">
            <td><code>disable_automount</code></td>
            <td><code>\[bool]</code></td>
            <td>If unset, an internally defined system default is used.</td>
            <td></td>
        </tr>
        <tr id="component_id_index">
            <td><code>component_id_index</code></td>
            <td><code><a class='link' href="../ComponentIdIndexConfig">ComponentIdIndexConfig</code></td>
            <td></td>
            <td>\[object]</td>
        </tr>
</table>
