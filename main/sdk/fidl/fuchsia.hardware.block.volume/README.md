<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.block.volume

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>









## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=11)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="volume">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=12">volume</a></td>
            <td>
                <code>fuchsia.storage.block/Block</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="mapper">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=13">mapper</a></td>
            <td>
                <code>fuchsia.storage.block/Mapper</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="inline_encryption">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=14">inline_encryption</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/Device</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="token">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=15">token</a></td>
            <td>
                <code>fuchsia.driver.token/NodeToken</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
