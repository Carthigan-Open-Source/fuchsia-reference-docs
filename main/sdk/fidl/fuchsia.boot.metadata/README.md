<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.boot.metadata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### PartitionMapEntry  {#PartitionMapEntry data-text="PartitionMapEntry"}
*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=21)*
<p>This is a direct copy of <a class='link' href='#zbi.PartitionMap'>zbi.PartitionMap</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PartitionMapEntry.block_count">
            <td><code>block_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total blocks used on the device.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PartitionMapEntry.block_size">
            <td><code>block_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of each block in bytes.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PartitionMapEntry.partition_count">
            <td><code>partition_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of partitions in the map.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PartitionMapEntry.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Reserved for future use.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PartitionMapEntry.guid">
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#PartitionGuid'>PartitionGuid</a></code>
            </td>
            <td><p>Device GUID.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### MacAddressMetadata  {#MacAddressMetadata data-text="MacAddressMetadata"}


*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=11)*
<p>Metadata containing the device's MAC address for Ethernet, Wifi, Bluetooth, etc.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MacAddressMetadata.mac_address">
<td><h3 id="MacAddressMetadata.mac_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>mac_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>The MAC address as described in the Zircon Boot Image.</p>
</td>
        </tr>
</table>

### PartitionMapMetadata  {#PartitionMapMetadata data-text="PartitionMapMetadata"}


*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=40)*
<p>Metadata containing the partition map for raw block device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PartitionMapMetadata.partition_map">
<td><h3 id="PartitionMapMetadata.partition_map" class="add-link hide-from-toc">1</h3></td>
            <td><code>partition_map</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PartitionMapEntry'>PartitionMapEntry</a>&gt;</code>
            </td>
            <td><p>The partition map as described in the Zircon Boot Image.</p>
</td>
        </tr>
</table>

### SerialNumberMetadata  {#SerialNumberMetadata data-text="SerialNumberMetadata"}


*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=50)*
<p>Metadata containing the device's serial number.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SerialNumberMetadata.serial_number">
<td><h3 id="SerialNumberMetadata.serial_number" class="add-link hide-from-toc">1</h3></td>
            <td><code>serial_number</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The serial number as described in the Zircon Boot Image.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="PARTITION_GUID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=16">PARTITION_GUID_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_NUMBER_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=46">SERIAL_NUMBER_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PartitionGuid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=18">PartitionGuid</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#PARTITION_GUID_LEN'>PARTITION_GUID_LEN</a></code>]</td>
            <td></td>
        </tr>
</table>
