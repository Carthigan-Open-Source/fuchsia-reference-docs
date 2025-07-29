<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.boot.metadata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### Partition  {#Partition data-text="Partition"}
*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=20)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Partition.type_guid">
            <td><code>type_guid</code></td>
            <td>
                <code><a class='link' href='#PartitionGuid'>PartitionGuid</a></code>
            </td>
            <td><p>GUID specifying the format and use of data stored in the partition.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Partition.unique_guid">
            <td><code>unique_guid</code></td>
            <td>
                <code><a class='link' href='#PartitionGuid'>PartitionGuid</a></code>
            </td>
            <td><p>GUID unique to this partition.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Partition.first_block">
            <td><code>first_block</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>First block occupied by this partition.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Partition.last_block">
            <td><code>last_block</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Last block occupied by this partition.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Partition.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Reserved for future use. Set to 0.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Partition.name">
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td></td>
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

### PartitionMap  {#PartitionMap data-text="PartitionMap"}


*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=41)*
<p>The partition map as described in the Zircon Boot Image.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PartitionMap.block_count">
<td><h3 id="PartitionMap.block_count" class="add-link hide-from-toc">1</h3></td>
            <td><code>block_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total blocks used on the device.</p>
</td>
        </tr>
        <tr id="PartitionMap.block_size">
<td><h3 id="PartitionMap.block_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>block_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of each block in bytes.</p>
</td>
        </tr>
        <tr id="PartitionMap.reserved">
<td><h3 id="PartitionMap.reserved" class="add-link hide-from-toc">4</h3></td>
            <td><code>reserved</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Reserved for future use.</p>
</td>
        </tr>
        <tr id="PartitionMap.guid">
<td><h3 id="PartitionMap.guid" class="add-link hide-from-toc">5</h3></td>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#PartitionGuid'>PartitionGuid</a></code>
            </td>
            <td><p>Device GUID.</p>
</td>
        </tr>
        <tr id="PartitionMap.partitions">
<td><h3 id="PartitionMap.partitions" class="add-link hide-from-toc">6</h3></td>
            <td><code>partitions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Partition'>Partition</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### SerialNumberMetadata  {#SerialNumberMetadata data-text="SerialNumberMetadata"}


*Defined in [fuchsia.boot.metadata/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=61)*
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
                    <code>16</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_NUMBER_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot.metadata/metadata.fidl;l=57">SERIAL_NUMBER_LEN</a></td>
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
