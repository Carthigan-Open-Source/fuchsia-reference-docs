[TOC]

# fuchsia.hardware.nand


## **PROTOCOLS**

## RamNandCtl {#RamNandCtl}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#67)*


### CreateDevice {#CreateDevice}

<p>Creates a new ram-nand device. On success, returns the device's name (not the full
topological name, just the last component).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#RamNandInfo'>RamNandInfo</a></code>
            </td>
        </tr></table>


#### Response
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
                <code>string[32]</code>
            </td>
        </tr></table>

## RamNand {#RamNand}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#74)*


### Unlink {#Unlink}

<p>Removes the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Info {#Info}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/nand.fidl#18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>page_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>pages_per_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>num_blocks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ecc_bits</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>oob_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>nand_class</code></td>
            <td>
                <code><a class='link' href='#Class'>Class</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>partition_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Partition {#Partition}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>type_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>GUID specifying the format and use of data stored in the partition.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>unique_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>GUID unique to this partition.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>first_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>First and last block occupied by this partition.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>last_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>copy_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of data copies and offset between each data copy (if relevant).</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>copy_byte_offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>hidden</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Not a user-visible partition.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>bbt</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Contains a legacy bad block table.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PartitionMap {#PartitionMap}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>device_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>partition_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of partitions in the map.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>partitions</code></td>
            <td>
                <code>[10]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RamNandInfo {#RamNandInfo}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#46)*

<p>Defines how a newly created ram-nand volume should operate.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
            <td><p>VMO to use as backing store for nand device. Size should match size of <code>nand_info</code>.
If a vmo is not provided, the device will create its own buffer and initialize it to be
empty (all 1s).</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>nand_info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
            <td><p>The desired &quot;chip&quot; configuration.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>partition_map</code></td>
            <td>
                <code><a class='link' href='#PartitionMap'>PartitionMap</a></code>
            </td>
            <td><p>Partition map for the device. This can be left fully empty (as in default-initialized),
as long as no metadata has to be exported by the device. If any metadata is required,
it will be extracted from this map.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>export_nand_config</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, export &quot;extra&quot; partition configuration as metadata.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>export_partition_map</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>if true, export a boot partition map as metadata.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Class {#Class}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.nand/nand.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/nand.fidl#10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>PARTMAP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>FTL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>BBS</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>TEST</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GUID_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/nand.fidl#8">GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PARTITIONS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#9">MAX_PARTITIONS</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="NAME_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-nand/ram-nand.fidl#10">NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



