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
        <tr id="starnix_volume">
            <td><code>starnix_volume</code></td>
            <td><code><a class='link' href="../StarnixVolumeConfig">StarnixVolumeConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="sdmmc_command_queueing_enabled">
            <td><code>sdmmc_command_queueing_enabled</code></td>
            <td><code>bool</code></td>
            <td>If set, enables SDMMC command queueing.  Requires the `fuchsia::sdmmc_cqe` board capability.</td>
            <td></td>
        </tr>
        <tr id="provision_fxfs">
            <td><code>provision_fxfs</code></td>
            <td><code>bool</code></td>
            <td>Enable provisioning of the fxfs partition.</td>
            <td></td>
        </tr>
        <tr id="mutable_storage_garbage_collection">
            <td><code>mutable_storage_garbage_collection</code></td>
            <td><code>bool</code></td>
            <td>Enable the automatic garbage collection of mutable storage.</td>
            <td></td>
        </tr>
        <tr id="keymint_enabled">
            <td><code>keymint_enabled</code></td>
            <td><code>bool</code></td>
            <td>If set, use keymint for encrypting data.  Requires the `fuchsia::keymint` board capability.</td>
            <td></td>
        </tr>
        <tr id="filesystems">
            <td><code>filesystems</code></td>
            <td><code><a class='link' href="../ProductFilesystemConfig">ProductFilesystemConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="factory_data">
            <td><code>factory_data</code></td>
            <td><code><a class='link' href="../FactoryDataConfig">FactoryDataConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="disable_automount">
            <td><code>disable_automount</code></td>
            <td><code>bool</code></td>
            <td>Prevents fshost from binding to detected block devices.</td>
            <td></td>
        </tr>
        <tr id="component_id_index">
            <td><code>component_id_index</code></td>
            <td><code><a class='link' href="../ComponentIdIndexConfig">ComponentIdIndexConfig</code></td>
            <td></td>
            <td></td>
        </tr>
</table>
